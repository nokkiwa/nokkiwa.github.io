---
comments: true
layout: post
title: 멈춘 컨테이너 1.28GB 안에 JDK 17이 있었다 — docker system df의 Containers·Build Cache 줄 읽는 법
date: 2026-12-22 09:00:00 +0900
category: infra
---

[지난 글](/infra/2026/12/19/docker-volume-prune-anonymous-mysql.html)에서는 `docker system df`의 볼륨 줄을 열어 봤다. "회수 가능"이라던 볼륨 안에 MySQL 데이터가 들어 있었다. 이번에는 나머지 두 줄을 본다.

```
$ docker system df
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          35        14        10.06GB   3.193GB (31%)
Containers      14        8         1.315GB   1.315GB (99%)
Local Volumes   12        3         2.379GB   2.146GB (90%)
Build Cache     272       0         6.227GB   4.071GB
```

컨테이너 1.3GB는 99%가 회수 가능이고, 빌드 캐시는 6.2GB 중 4.1GB가 회수 가능이다. 둘 다 숫자만 보고 지우면 생각과 다른 일이 생긴다.

## Containers 줄: 1.315GB 중 1.28GB가 컨테이너 하나

Containers 줄의 크기는 컨테이너마다 이미지 위에 덧붙은 **쓰기 레이어**를 더한 값이다. 컨테이너 안에서 새로 만들거나 고친 파일이 여기 쌓인다. 회수 가능은 멈춘 컨테이너의 쓰기 레이어다. `docker container prune`이나 `docker rm`을 하면 사라진다.

```
$ docker ps -a --size --format '{% raw %}{{.Size}}  {{.Status}}{% endraw %}'
1.28GB (virtual 2.39GB)   Exited (255) 8 months ago
38.7MB (virtual 2.81GB)   Exited (143) 20 months ago
780kB (virtual 316MB)     Up 11 days (healthy)
...
```

앞의 숫자가 쓰기 레이어, 괄호 안 `virtual`은 이미지까지 더한 크기다. 1.315GB 중 1.28GB가 8개월 전에 멈춘 CI 서버 컨테이너 하나였다. 멈춘 시각은 3월 31일 19시 40분으로 기록돼 있는데, 서버가 정상 종료 없이 다시 켜진 직후다. 종료 코드 255도 Docker 데몬이 갑자기 내려갔을 때 흔히 보이는 값이다. 재시작 정책이 `no`라서 그 뒤로 다시 켜지지 않았다.

### 무엇이 쌓였나

`docker diff`는 이미지와 비교해 바뀐 파일을 보여 준다. `A`는 추가, `C`는 변경이다.

```
$ docker diff (컨테이너) | awk '{print $1}' | sort | uniq -c
  18409 A
    317 C
```

파일 수만으로는 크기를 알 수 없다. overlay2 드라이버에서는 쓰기 레이어가 실제 폴더(`UpperDir`)로 있으니 그 안을 `du`로 재면 된다.

```bash
U=$(docker inspect -f '{% raw %}{{.GraphDriver.Data.UpperDir}}{% endraw %}' (컨테이너))
sudo du -x --max-depth=3 -m "$U" | sort -rn | head
```

| 경로 | 크기 | 정체 |
|---|---|---|
| `~/.gradle/wrapper` (root 홈) | 367MB | Gradle 7.4.1, 8.1.1 배포본 |
| `~/.gradle/caches` | 316MB | 의존성 jar 캐시 |
| `/usr/lib/jvm` | 259MB | **OpenJDK 17** |
| `/usr` 나머지 | 약 290MB | JDK가 끌고 온 라이브러리 등 |
| `/tmp` | 17MB | |

캐시야 지워도 다시 받으면 된다. 문제는 `/usr/lib/jvm`이다. 이 컨테이너의 이미지는 JDK 11 기반이다. 쓰기 레이어에 JDK 17이 있다는 건 누군가 컨테이너가 떠 있는 상태에서 JDK 17을 따로 설치했다는 뜻이다. 쓰기 레이어 안의 apt 기록에 그대로 남아 있었다.

```
$ sudo grep -A1 '^Start-Date' "$U/var/log/apt/history.log" | tail -2
Start-Date: 2024-06-16  13:11:58
Commandline: apt-get install openjdk-17-jdk -y
```

그 설치는 이미지에 없고, 이 컨테이너의 쓰기 레이어에만 있다.

`docker container prune`을 하면 1.28GB가 비지만 JDK 17도 같이 사라진다. 나중에 같은 이미지로 컨테이너를 다시 만들면 JDK 11만 있다. JDK 17이 필요한 빌드는 그때 실패한다. 무엇이 빠졌는지는 이 쓰기 레이어를 지운 뒤에는 알 길이 없다.

설정 폴더는 호스트 폴더에 연결(bind mount)해 두었는데도 이렇게 됐다. 빌드가 root로 돌았기 때문에 Gradle 캐시는 연결해 둔 폴더가 아니라 root 사용자 홈의 `~/.gradle`에 쌓였다. 연결한 폴더 밖에 쓴 것은 전부 쓰기 레이어로 간다.

### 지우기 전에

1. `docker ps -a --size`로 쓰기 레이어가 큰 멈춘 컨테이너를 찾는다.
2. `docker diff (컨테이너) | grep -E '^A /(usr|opt|etc)'`로 이미지 밖에서 설치되거나 바뀐 것을 본다. 이번 경우 `/usr/lib/jvm` 아래로만 400개가 나왔다.
3. 필요한 것은 Dockerfile로 옮긴다(`RUN apt-get install -y openjdk-17-jdk`). 캐시처럼 남기고 싶은 건 `GRADLE_USER_HOME` 같은 환경 변수로 볼륨 안에 두게 한다.
4. 당장 옮길 시간이 없으면 `docker commit (컨테이너) (이미지 이름):backup`으로 쓰기 레이어째 이미지로 떠 두고 지운다. 임시방편일 뿐이지만, 무엇이 있었는지는 남는다.

## Build Cache 줄: 6.2GB 중 실제로 비는 건 4.1GB

빌드 캐시는 숫자부터 서로 안 맞는다. `docker system df`는 회수 가능을 4.071GB라고 하는데, `docker buildx du`는 6.227GB 전부가 회수 가능이라고 한다.

```
$ docker buildx du | tail -4
Shared:		2.156GB
Private:	4.071GB
Reclaimable:	6.227GB
Total:		6.227GB
```

`Private` 4.071GB가 `system df`의 회수 가능과 정확히 같다. 남은 2.156GB는 `Shared`다. 캐시 항목 272개 중 139개가 Shared였다. 이게 무슨 뜻인지 격리된 Docker(`docker:29.10.0-dind`, 서버와 같은 overlay2 드라이버)에서 시험했다. 50MB를 쓰는 2단계 Dockerfile을 빌드하고 단계마다 디스크 사용량을 쟀다.

| 단계 | 실제 디스크 | `buildx du` |
|---|---|---|
| 빌드 직후 (이미지 있음) | +48MB | Shared 50MB, Private 100B |
| `docker builder prune` | **그대로** (100B만 지움) | Shared 50MB |
| 같은 Dockerfile 다시 빌드 | 그대로 | 두 단계 모두 `CACHED` |
| 이미지만 `docker rmi` | **그대로** | 회수 가능 50MB |
| 다시 `docker builder prune` | −47MB | 0 |

Shared는 **이미지와 레이어를 같이 쓰는 캐시**다. 이미지가 그 레이어를 쓰고 있는 동안에는 캐시를 지워도 디스크가 비지 않는다. 시험에서는 prune이 Shared 항목을 아예 건드리지 않았고, 다시 빌드해도 캐시가 그대로 맞았다. 반대로 이미지만 지워도 캐시가 레이어를 붙들고 있어서 디스크는 그대로다. 둘 다 지워야 빈다.

그래서 `system df`의 Images 10.06GB와 Build Cache 6.227GB를 더하면 실제보다 크다. 2.156GB는 두 줄에 모두 들어 있다. 시험 환경에서도 이미지 54MB, 빌드 캐시 90MB로 나왔는데, 그중 50MB는 같은 레이어였다.

### 얼마나 오래된 캐시인가

`docker buildx du --verbose`는 항목마다 마지막 사용 시점을 보여 준다. 묶어 보면 이렇다.

| 마지막 사용 | 항목 | 크기 |
|---|---|---|
| 며칠 전 | 80 | 2.81GB |
| 몇 주 전 | 139 | 2.77GB |
| 몇 달 전 | 15 | 거의 0 |
| 2년 전 | 38 | 0.64GB |

2년 전 항목은 그 무렵 만든 이미지들의 캐시였다. 앞의 CI 이미지와 그때 쓰던 JDK·Node·nginx 기반 이미지들이다. 반대로 며칠 전에 쓴 80개, 2.8GB는 지금도 돌아가는 빌드가 쓰는 캐시다. `docker builder prune`으로 다 지우면 다음 빌드가 처음부터 다시 받고 다시 컴파일한다.

`/etc/docker/daemon.json`이 없으니 빌드 캐시 자동 정리(GC)는 기본값으로 돌고 있다. 2년 된 항목이 남아 있는 걸 보면 이 크기에서는 자동 정리가 손을 대지 않았다. Docker 문서에 `daemon.json`의 `builder.gc`로 정리 기준을 정하는 방법이 있다. 다만 버전마다 쓸 수 있는 키가 다르고, 지원하지 않는 키는 오류 없이 무시된다는 보고도 있다. 적용한 뒤에는 실제로 줄어드는지 꼭 확인해야 한다.

### 최근 것은 남기고 지우기

`docker builder prune`에는 남길 크기를 정하는 옵션이 있다. 이것도 시험했다. A(50MB)를 먼저, B(40MB)를 나중에 빌드하고 이미지는 지운 상태에서 실행했다.

```
$ docker builder prune -f --max-used-space 45MB
Total:	50MB
```

먼저 쓴 A 50MB가 지워지고 나중에 쓴 B 40MB가 남았다. 오래 안 쓴 것부터 지워서 45MB 안으로 맞춘다. 이 서버라면 `--max-used-space 3GB` 정도로 최근 며칠 치를 남기는 쪽이 전부 지우는 것보다 낫다.

## 이 서버에서는

아무것도 지우지 않았다. CI 컨테이너는 다시 쓸지 정한 뒤에, 쓸 거라면 JDK 17 설치를 Dockerfile로 옮기고 나서 지울 생각이다. 빌드 캐시는 최근 빌드가 쓰고 있어서 전부 지우는 대신 크기 상한을 두는 쪽이 맞다.

## 확인 순서

1. `docker system df`의 Images와 Build Cache는 겹친다. `docker buildx du`의 Shared만큼 빼고 본다.
2. Containers 줄이 크면 `docker ps -a --size`로 쓰기 레이어가 큰 멈춘 컨테이너를 찾는다.
3. `docker diff`와 `UpperDir`의 `du`로 무엇이 쌓였는지 본다. `/usr`, `/opt`, `/etc` 아래 추가가 있으면 이미지 밖에서 설치한 것이다.
4. 필요한 설치는 Dockerfile로 옮기고, 캐시 폴더는 볼륨으로 뺀다. 급하면 `docker commit`으로 떠 둔다.
5. 빌드 캐시는 `docker buildx du --verbose`로 마지막 사용 시점을 보고, `--max-used-space`로 최근 것은 남긴다.

"회수 가능"이라는 말은 세 줄 모두 같은 뜻이다. Docker가 보기에 지금 쓰는 데가 없다는 것뿐이다. 그 안에 무엇이 있는지, 지우면 무엇이 안 되는지는 직접 열어 봐야 안다.
