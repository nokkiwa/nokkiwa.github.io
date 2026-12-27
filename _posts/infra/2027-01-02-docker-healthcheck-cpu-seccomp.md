---
comments: true
layout: post
title: MySQL 컨테이너 CPU의 74%는 헬스체크였다 — 5초마다 도는 docker exec의 비용은 대부분 seccomp
date: 2027-01-02 09:00:00 +0900
category: infra
---

[스왑을 살펴보던 글](/infra/2026/12/29/swap-full-but-memory-available.html)에서 이상한 숫자를 하나 봤다. 손님이 거의 없는 MySQL 컨테이너가 CPU를 평균 6.5% 쓰고 있었다. 쿼리가 거의 없는데 무엇을 하는지 따라가 봤다.

## MySQL 서버가 쓴 건 4분의 1

컨테이너가 켜진 뒤로 쓴 CPU 시간은 cgroup에 쌓인다. 여기에는 컨테이너 안에서 잠깐 떴다가 끝난 프로세스의 시간도 들어간다. 한편 `mysqld` 프로세스 하나가 쓴 시간은 `/proc/(PID)/stat`에 따로 있다. 둘을 빼 보면 "이미 끝난 프로세스들"이 쓴 시간이 나온다.

```bash
C=(컨테이너)
CG=/sys/fs/cgroup/system.slice/docker-$(docker inspect -f '{% raw %}{{.Id}}{% endraw %}' $C).scope
awk '/usage_usec/{print $2/1e6 "초 (컨테이너 전체)"}' $CG/cpu.stat
for p in $(cat $CG/cgroup.procs); do awk -v t=$(getconf CLK_TCK) '{print ($14+$15)/t}' /proc/$p/stat; done \
  | awk '{s+=$1} END{print s "초 (지금 떠 있는 프로세스)"}'
```

헬스체크가 걸린 컨테이너 세 개를 모두 쟀다.

| 컨테이너 | 검사 간격 | 가동 | 전체 CPU | 서비스 프로세스 | 끝난 프로세스 |
|---|---|---|---|---|---|
| MySQL 8.4 | 5초 | 20.9일 | 118,018초 | 31,135초 | 86,883초 (**74%**) |
| Node 앱 A | 30초 | 20.9일 | 31,952초 | 1,039초 | 30,914초 (**97%**) |
| Node 앱 B | 30초 | 4.1일 | 6,687초 | 418초 | 6,268초 (**94%**) |

세 컨테이너 안에서 반복해서 떴다가 끝나는 것은 헬스체크다. MySQL은 `mysqladmin ping`을, Node 앱은 `node -e "fetch(...)"`를 실행한다. 검사가 끝나고 5초 뒤에 다음 검사가 시작되므로 실제 주기는 약 5.3초, 하루 1만 6천 번쯤이다. 86,883초를 검사 횟수로 나누면 한 번에 약 0.25초다.

서버가 살아 있는지 묻는 일이 서버 일보다 세 배 가까이 CPU를 쓰고 있었다.

## 격리해서 다시 재기

추정이 맞는지 같은 `mysql:8.4` 이미지로 시험용 컨테이너 다섯 개를 띄웠다. 네트워크는 끊고 헬스체크만 다르게 했다. 1분쯤 기다린 뒤 7분 동안 CPU를 쟀다.

| 헬스체크 | 평균 CPU (코어 하나 기준) |
|---|---|
| 없음 | 1.10% |
| `mysqladmin ping`, 60초 간격 | 1.53% |
| `mysqladmin ping`, 30초 간격 | 2.00% |
| `bash`로 포트만 열어 보기, 5초 간격 | 4.89% |
| `mysqladmin ping`, 5초 간격 | **6.19%** |

아무 일도 안 하는 MySQL은 1.1%다. 5초 간격 헬스체크를 붙이면 6.2%가 된다. 운영 쪽 6.5%와 비슷하다.

눈에 띄는 건 네 번째 줄이다. `mysqladmin`이 무거운가 싶어 훨씬 가벼운 명령으로 바꿨는데 별로 줄지 않았다.

## `true`를 실행해도 0.19초

헬스체크는 `docker exec`와 같은 길로 컨테이너 안에 들어간다. 그래서 명령을 바꿔 가며 `docker exec`를 40번씩 돌리고 한 번의 비용을 냈다. CPU는 Intel N100, Docker 29.10.0, runc 1.5.3, libseccomp 2.5.3이다.

| 명령 | 컨테이너 CPU |
|---|---|
| `true` | 193ms |
| `bash`로 포트 열기 | 195ms |
| `mysqladmin ping` (소켓) | 217ms |
| `mysqladmin ping` (TCP, 기본값인 TLS 연결) | 272ms |

아무것도 안 하는 `true`가 193ms다. `mysqladmin`이 더 쓰는 건 80ms 정도다. 비용 대부분은 명령이 아니라 **컨테이너 안으로 들어가는 과정**에 있었다. 이 표에 없는 `dockerd`와 `containerd`의 몫도 한 번에 약 90ms가 더 있다.

들어가는 과정에서 무엇이 비싼지 보안 옵션을 하나씩 빼 봤다.

| `docker run` 옵션 | `docker exec ... true` 한 번의 컨테이너 CPU |
|---|---|
| 기본값 | 188ms |
| AppArmor 끔 | 187~190ms |
| **seccomp 끔** | **24ms** |
| 둘 다 끔 | 24ms |

seccomp였다. seccomp는 컨테이너 안 프로세스가 부를 수 있는 시스템 콜을 제한하는 커널 기능이다. `runc`는 컨테이너에 새 프로세스를 넣을 때마다 허용 목록을 읽어 필터를 새로 만든다. `perf`로 보면 그 순간의 `runc` 프로세스는 시간 대부분을 `libseccomp.so` 안에서 보낸다.

Red Hat 개발자가 다른 런타임인 `crun`을 분석한 [글](https://www.redhat.com/en/blog/speed-oci-containers)에도 사용자 영역 시간 대부분이 libseccomp의 필터 컴파일이었다는 같은 결과가 있다.

**그렇다고 seccomp를 끄면 안 된다.** 컨테이너가 뚫렸을 때 커널을 건드리지 못하게 막는 층이다. 위 표는 원인을 찾으려고 네트워크를 끊은 빈 컨테이너에서 잰 것이다. 줄일 것은 필터가 아니라 횟수다.

## 간격만 늘리면 시작이 느려진다

간격을 5초에서 60초로 늘리면 될 것 같지만 함정이 있다. 첫 검사는 컨테이너가 뜨고 나서 간격만큼 지난 뒤에 돈다. 다른 컨테이너가 `depends_on: service_healthy`로 DB를 기다리고 있으면 그만큼 늦게 뜬다. 아마 5초로 잡아 둔 이유도 그것일 것이다.

Docker 25부터는 시작할 때만 자주 검사하는 `start_interval`이 있다. 빈 볼륨으로 MySQL을 띄워 `healthy`가 될 때까지를 두 번씩 쟀다.

| 설정 | `healthy`까지 | 평소 CPU |
|---|---|---|
| 5초 간격 | 27.0초 | 6.19% |
| 60초 간격 | 61.1초 | (아래와 같음) |
| 60초 간격 + `start_interval` 2초 | **23.4초** | 1.53% |

시작은 오히려 빨라지고 평소 CPU는 헬스체크가 없을 때와 0.4%포인트 차이다. compose로 쓰면 이렇다.

```yaml
services:
  db:
    image: mysql:8.4
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "--silent"]
      interval: 60s
      start_period: 120s
      start_interval: 2s
      retries: 3
```

이 설정에 `service_healthy`로 기다리는 컨테이너를 하나 더 붙여 돌려 봤다. 검사는 2초 간격으로 실패하다가 처음 성공한 뒤로는 60초 간격으로 바뀌었다. `start_interval`은 `start_period` 안에서만 쓰이므로 둘을 같이 적어야 한다. [Dockerfile 문서](https://docs.docker.com/reference/dockerfile/#healthcheck)에 따르면 `start_period` 기본값은 0초다.

위 `test`에는 비밀번호가 없다. `mysqladmin ping`은 서버가 대답만 하면 로그인이 거부돼도 0을 돌려준다.

```
$ docker exec (컨테이너) mysqladmin ping -h 127.0.0.1; echo $?
mysqladmin: connect to server at '127.0.0.1' failed
error: 'Access denied for user 'root'@'127.0.0.1' (using password: NO)'
0
```

뒤집어 말하면 비밀번호를 넣어도 로그인이 되는지는 확인하지 못한다. 틀린 비밀번호로도 0이 나왔다. 로그인까지 확인하려면 `mysql -e "select 1"`처럼 실제 쿼리를 보내야 한다. 비용은 276ms로 `mysqladmin ping`과 거의 같다.

## 늘려도 되는지 정하는 법

간격을 늘리면 고장을 늦게 안다. 그래서 `healthy` 상태를 누가 쓰는지부터 봐야 한다.

- **컨테이너를 띄울 때 기다리는 데만 쓴다면** 늘려도 잃을 게 거의 없다. Docker는 `unhealthy`가 됐다고 컨테이너를 다시 켜 주지 않는다.
- **앞단 프록시나 Swarm이 상태를 보고 트래픽을 옮긴다면** 간격이 곧 장애 시간이다. 짧은 간격에 값을 치를 이유가 있다.

`retries`도 같이 본다. 이 서버의 MySQL은 5초 간격에 `retries: 30`이라 어차피 고장 뒤 2분 40초쯤 지나야 `unhealthy`가 된다. 60초에 3번이면 3분이다. 검사 횟수는 10분의 1 아래로 줄지만 알아채는 시간은 비슷하다.

## 이 서버에서는

아직 바꾸지 않았다. 급한 문제는 아니다. 21일 동안 86,883초면 코어 하나를 24시간 돌린 양이지만, 코어가 네 개라 전체로 보면 1%를 조금 넘는다. 느려진 것을 느낀 적도 없다. 이 서버에서 `healthy`는 컨테이너를 띄울 때 기다리는 용도로만 쓰이니(`depends_on`과 배포 때의 `docker compose up --wait`) 다음에 배포 설정을 고칠 때 위 값으로 바꿀 생각이다.

다만 컨테이너가 수십 개면 이야기가 달라진다. 이 서버라면 5초 간격일 때 명령이 무엇이든 `dockerd` 몫까지 컨테이너 하나당 코어의 5%쯤을 쓴다. 스무 개면 코어 하나가 헬스체크에 들어간다. CPU마다 값은 다르니 직접 재 봐야 한다.

## 확인 순서

1. `docker inspect -f '{% raw %}{{json .Config.Healthcheck}}{% endraw %}' (컨테이너)`로 간격을 본다. 시간은 나노초라 `5000000000`이 5초다.
2. cgroup의 `usage_usec`과 떠 있는 프로세스의 CPU 시간을 비교한다. 차이가 크면 헬스체크나 `docker exec`를 부르는 스크립트를 의심한다.
3. `docker events --filter event=exec_create`를 1분 켜 두면 누가 얼마나 자주 들어가는지 보인다.
4. 명령을 가볍게 바꾸기 전에 간격부터 늘린다. `true`도 0.19초다.
5. `start_period`와 `start_interval`을 같이 적어 시작 속도를 지킨다. Docker 25 이상이어야 한다.
