---
comments: true
layout: post
title: docker logs가 10월 29일에서 멈춰 있었다 — 로그 파일 속 0바이트 793개가 6주 치 로그를 가렸다
date: 2026-12-17 09:00:00 +0900
category: infra
---

웹 컨테이너 하나의 접속 기록을 보려고 `docker logs`를 쳤다. 마지막 줄이 10월 29일 밤 10시 32분이었다. 이 컨테이너는 그 뒤로도 계속 떠 있었고, 지금도 요청을 받고 있다. 날짜를 지정해서 다시 물어봤다.

```
$ docker logs --since 2026-10-30T00:00:00 (컨테이너) | wc -l
0
$ echo $?
0
```

0줄이다. 오류 메시지도 없고 종료 코드도 0이다. 아무 문제가 없는 것처럼 끝났다.

## 파일에는 다 있었다

json-file 드라이버(기본값)는 컨테이너 출력을 한 줄에 JSON 하나씩 파일에 쌓는다. 파일 위치는 `docker inspect`가 알려 준다. 파일 줄 수와 `docker logs`가 내놓는 줄 수를 비교했다.

```bash
f=$(docker inspect -f '{% raw %}{{.LogPath}}{% endraw %}' (컨테이너))
sudo wc -l < "$f"
docker logs (컨테이너) 2>&1 | wc -l
```

| | 줄 수 | 범위 |
|---|---|---|
| 로그 파일 | 105,465 | 작년 2월 ~ 12월 13일 |
| `docker logs` | 90,507 | 작년 2월 ~ 10월 29일 22:32 |

뒤쪽 14,958줄이 안 나온다. 10월 30일부터 확인한 날(12월 13일)까지 6주 치다.

## 범인은 90,508번째 줄

파일을 한 줄씩 JSON으로 읽어 보면 어디서 깨졌는지 바로 나온다.

```bash
sudo python3 -c '
import json, sys
for i, l in enumerate(open(sys.argv[1], "rb"), 1):
    try: json.loads(l)
    except ValueError: print(i, len(l), l[:20])' "$f"
```

```
90508 960 b'\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00'
```

깨진 줄은 딱 하나였다. 0바이트(`\x00`) 793개 뒤에 정상 JSON이 붙어 있다. 0바이트를 떼어 내고 보면 이 JSON은 nginx 이미지가 시작할 때 찍는 첫 메시지다.

```
{"log":"/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration\n","stream":"stdout",...}
```

바로 앞 줄(90,507번째)의 시각은 `2026-10-29T13:32:47Z`, 한국 시각으로 22시 32분 47초다. 그러니까 순서는 이렇다. 22시 32분까지 정상 기록이 있고, 그다음 0바이트 793개가 있고, 그 뒤가 컨테이너가 새로 시작한 기록이다.

`docker logs`는 이 줄을 해석하지 못하고 거기서 멈춘다. 그 사실은 화면이 아니라 Docker 데몬의 기록에만 남는다. `docker logs`를 한 번 부를 때마다 아래 경고가 한 줄씩 쌓였다.

```
$ journalctl -u docker -o cat | grep 'Error decoding' | tail -1
time="2026-12-13T18:28:11..." level=warning msg="Error decoding log file" error="invalid character '\\x00' looking for beginning of value"
```

예전 Docker 포럼 글들을 보면 같은 상황에서 `Error grabbing logs: invalid character '\x00' ...`가 화면에 떴다고 한다. 이 서버의 Docker 29.10.0에서는 화면에 아무것도 안 뜨고, 종료 코드도 0이었다. 그래서 더 알아채기 어렵다.

## 0바이트는 어디서 왔나

10월 29일 밤 서버에 무슨 일이 있었는지 재부팅 기록부터 봤다.

```
$ last -x reboot shutdown | head -4
reboot   system boot  6.8.0-149-generi Sat Nov 21 00:31   still running
shutdown system down  6.8.0-138-generi Sat Nov 21 00:30 - 00:31  (00:00)
reboot   system boot  6.8.0-138-generi Thu Oct 29 22:35 - 00:30 (22+01:55)
reboot   system boot  6.8.0-138-generi Fri Oct  2 22:34 - 00:30 (49+01:56)
```

11월 21일 재부팅 바로 앞에는 `shutdown` 줄이 있다. 정상적으로 끄고 켠 것이다. 10월 29일 22시 35분 재부팅 앞에는 `shutdown` 줄이 없다. 정상 종료 없이 다시 켜졌다는 뜻이다. 이날 밤은 [HDMI 연결 신호 글](/infra/2026/11/09/hdmi-hotplug-oom-linux.html)에 적은 "재부팅 직전 1시간 안쪽의 연결 신호 폭주"가 22시 24분과 30분에 찍힌 날이기도 하다.

갑자기 꺼질 때는 이런 일이 생길 수 있다. 파일 길이가 늘어났다는 정보는 디스크에 기록됐는데, 그 자리에 들어갈 내용은 아직 디스크에 쓰지 못한 채 전원이 끊기는 경우다. 다시 켜서 읽으면 그 빈자리는 0으로 채워져 나온다. 비정상 종료 뒤 로그 파일 중간에 0바이트 덩어리가 생기는 건 Docker만이 아니라 일반 로그 파일에서도 흔히 보고되는 현상이다. 이번 경우에 정확히 어떤 순서로 쓰기가 끊겼는지까지는 확인할 수 없었다. 793바이트는 이 컨테이너의 접속 기록 한두 줄 크기다. 마지막 몇 초 치가 0으로 바뀐 것으로 보인다.

컨테이너는 재시작 정책이 `always`라서 재부팅 뒤 다시 떴다. 새 기록은 0바이트 덩어리 바로 뒤에 이어 붙었다. 그 뒤로 6주 동안 쌓인 기록은 전부 `docker logs`가 읽지 못하는 자리에 있게 됐다.

## 직접 재현해 봤다

운영 중인 컨테이너를 건드리지 않고, 시험용 컨테이너로 같은 상황을 만들었다.

```bash
N=logtest
docker run --name $N nginx:alpine sh -c 'seq 1 30'          # 30줄 남기고 종료
LP=$(docker inspect -f '{% raw %}{{.LogPath}}{% endraw %}' $N)
sudo sh -c "head -c 800 /dev/zero >> $LP"                    # 비정상 종료 흉내
T=$(date -u +%FT%TZ)
docker start -a $N                                          # 다시 시작 → 30줄 더
docker logs $N | wc -l
docker logs --since $T $N | wc -l
docker logs -n 10 $N | wc -l
docker logs -n 40 $N | wc -l
```

| 확인 | 결과 |
|---|---|
| 파일 줄 수 | 60 |
| `docker logs` | 30 (0바이트 앞까지만) |
| `docker logs --since (0바이트 넣은 뒤 시각)` | 0 |
| `docker logs -n 10` | 10 (정상) |
| `docker logs -n 40` | **10** (0바이트 앞 10줄만) |
| 종료 코드 | 0 |

마지막 두 줄이 헷갈리는 부분이다. 끝에서 10줄을 달라고 하면 잘 나온다. 40줄을 달라고 하면 오히려 10줄만 나오고, 그 10줄은 최근 기록이 아니라 0바이트 앞의 옛 기록이다. `-n`으로 정한 시작점이 깨진 줄보다 앞에 있으면 깨진 줄에서 멈춘다.

실제 서버 컨테이너도 똑같이 움직였다. 깨진 줄 뒤에 14,958줄이 있는 상태에서 숫자만 바꿔 봤다.

| 명령 | 나온 줄 수 | 범위 |
|---|---|---|
| `docker logs -n 14000` | 14,000 | 11월 1일 ~ 12월 13일 |
| `docker logs -n 15000` | 42 | 10월 29일 하루 |
| `docker logs -n 20000` | 5,042 | 10월 16일 ~ 10월 29일 |

`-n 100`으로 최근 기록만 보는 평소 습관으로는 문제가 안 보인다. 조금 넉넉히 달라고 하는 순간 최근 기록이 통째로 사라진다.

## 다른 컨테이너도 이런지 찾기

0바이트가 있는지만 세면 된다. 회전된 옛 파일(`-json.log.1` 등)도 같이 본다.

```bash
for c in $(docker ps -aq); do
  f=$(docker inspect -f '{% raw %}{{.LogPath}}{% endraw %}' "$c")
  z=$(sudo sh -c "cat '$f'*" 2>/dev/null | tr -cd '\000' | wc -c)
  [ "$z" -gt 0 ] && echo "$(docker inspect -f '{% raw %}{{.Name}}{% endraw %}' "$c") 0바이트 $z개"
done
```

이 서버에서는 컨테이너 14개 중 1개에서 793개가 나왔다. 데몬 기록에 `Error decoding log file` 경고가 있는지 보는 것도 방법이다. 다만 이 경고는 누군가 `docker logs`를 불러야 생긴다.

## 읽기만 할 때와 고칠 때

**당장 읽기만 하려면** 파일을 직접 읽으면 된다. 0바이트를 지우고 `log` 값만 꺼낸다.

```bash
sudo tr -d '\000' < "$f" | jq -j .log | tail -20
```

`jq -r` 대신 `-j`를 쓴 이유는 `log` 값 끝에 이미 줄바꿈이 들어 있어서다. `-r`로 뽑으면 줄이 두 배가 된다.

**파일을 고치려면** 컨테이너를 잠깐 멈추고 0바이트만 지운다. 백업을 먼저 떠 둔다.

```bash
docker stop (컨테이너)
sudo cp "$f" /var/tmp/broken-json.log
sudo sh -c "tr -d '\000' < /var/tmp/broken-json.log > '$f'"
docker start (컨테이너)
docker logs (컨테이너) 2>&1 | wc -l     # 파일 줄 수와 같으면 끝
```

`>`로 같은 파일에 다시 쓰면 파일 자체(inode)는 그대로라서 Docker가 계속 그 파일에 이어 쓴다. 시험용 컨테이너에서는 이렇게 고친 뒤 60줄이 모두 나왔다. 0바이트가 줄 중간을 잘라 먹은 경우에는 0바이트를 지워도 반쪽짜리 JSON이 남는다. 그때는 위의 파이썬 검사로 남은 깨진 줄을 찾아 그 줄만 지운다.

컨테이너를 멈출 수 없으면 그냥 두고 위의 직접 읽기로 버티는 수밖에 없다. 깨진 파일은 회전 설정이 없는 한 영원히 그대로다.

## 근본 대책: 로그 회전

json-file 드라이버는 기본값으로는 로그를 회전하지 않는다. 파일 하나가 컨테이너가 사라질 때까지 계속 커진다. 이번 컨테이너도 작년 2월부터 파일 하나에 105,465줄, 29MB가 쌓여 있었다.

이 서버 컨테이너 14개의 로그 설정을 세어 봤다.

```bash
docker inspect -f '{% raw %}{{.Name}} {{json .HostConfig.LogConfig.Config}}{% endraw %}' $(docker ps -aq)
```

| 로그 설정 | 개수 | 가장 큰 파일 |
|---|---|---|
| `{"max-file":"3","max-size":"10m"}` | 5 | 1MB 미만 |
| `{}` (제한 없음) | 9 | 150MB |

`max-size`가 있는 5개는 compose 파일에 `logging:`을 적어 만든 것이다. 나머지 9개는 `docker run`으로 옵션 없이 만든 것이라 제한이 없다. 멈춰 있는(exited) 컨테이너의 로그도 `docker rm` 전까지는 디스크에 그대로 남는다.

가장 큰 150MB짜리는 정적 파일을 내주는 nginx 컨테이너였다. 53만 줄 가운데 42%가 "없는 파일을 찾았다"는 `open() ... failed (2: No such file or directory)` 오류였다. 자주 찾은 주소는 이랬다.

| 요청한 주소 | 횟수 |
|---|---|
| `/index.php` | 3,912 |
| `/.env` | 2,718 |
| `/.git/config` | 2,185 |
| `/vendor/phpunit/.../eval-stdin.php` 변형들 | 각 900회 안팎 |
| `/containers/json` | 881 |

전부 외부 자동 스캐너가 흔한 취약점을 두드려 본 흔적이다. `/containers/json`은 Docker API가 인터넷에 열려 있는지 떠보는 요청이다. 로그 대부분이 이런 소음이라 회전으로 잘라도 아쉬울 게 별로 없다.

### 회전이 0바이트 문제도 줄여 줄까

이것도 시험용 컨테이너로 확인했다. `max-size=10k`, `max-file=3`으로 만들고 같은 방법으로 0바이트를 넣었다.

| 단계 | 파일 속 실제 줄 | `docker logs` |
|---|---|---|
| 0바이트가 현재 파일 안에 있을 때 | 40 | 20 |
| 회전이 두 번 일어나 깨진 파일이 `.2`가 됐을 때 | 280 | 172 |
| 몇 번 더 회전해 깨진 파일이 지워진 뒤 | 413 | 413 |

회전을 걸어도 깨진 파일 안에서 0바이트 뒤에 있는 줄은 여전히 안 보인다. 대신 그다음 파일부터는 정상으로 읽힌다. 깨진 파일이 회전에서 밀려 지워지면 완전히 정상으로 돌아온다. 피해가 파일 하나 크기로 묶이고 시간이 지나면 사라진다. 회전이 없으면 비정상 종료 한 번에 그 뒤 기록이 컨테이너를 다시 만들 때까지 계속 가려진다.

### 설정하는 법

모든 새 컨테이너에 기본값으로 걸려면 `/etc/docker/daemon.json`에 적는다. 숫자도 문자열로 적어야 한다.

```json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
```

주의할 점이 두 가지 있다.

1. **이미 있는 컨테이너에는 적용되지 않는다.** Docker 문서에 따르면 이 설정은 바뀐 뒤 새로 만든 컨테이너에만 들어간다. 기존 컨테이너는 다시 만들어야(`docker rm` 후 `docker run`) 바뀐다.
2. **적용하려면 데몬을 재시작해야 하는데, 이때 컨테이너가 모두 멈췄다 다시 켜진다.** (`live-restore`를 켜 두지 않은 기본 상태 기준이다.) 재시작 정책이 `no`인 컨테이너는 다시 켜지지 않는다. 이 서버는 14개 중 5개가 `no`다. 정책별 동작은 [재시작 정책 글](/infra/2026/12/03/docker-restart-policy-after-reboot.html)에 정리해 두었다.

데몬 재시작이 부담스러우면 컨테이너를 새로 만들 때 `--log-opt max-size=10m --log-opt max-file=3`을 붙이거나 compose 파일에 적는 쪽이 낫다.

```yaml
services:
  web:
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

Docker 문서는 `local` 드라이버도 권한다. 기본값으로 컨테이너당 100MB를 넘지 않게 회전하고 압축한다. 다만 `local` 드라이버가 비정상 종료 뒤 0바이트를 만났을 때 어떻게 동작하는지는 이번에 시험하지 않았다.

## 확인 순서

1. `docker logs (컨테이너) | wc -l`과 로그 파일의 `wc -l`을 비교한다. 다르면 깨진 줄이 있다.
2. 위의 반복문으로 모든 컨테이너 로그에서 0바이트를 센다.
3. `last -x reboot shutdown`으로 `shutdown` 줄 없는 재부팅이 있었는지 본다. 그런 날이 있었으면 1번을 꼭 해 본다.
4. 깨진 파일은 컨테이너를 멈추고 0바이트를 지운다. 멈출 수 없으면 `tr -d '\000' | jq -j .log`로 직접 읽는다.
5. `docker inspect`로 로그 설정이 `{}`인 컨테이너를 찾아, 다음에 다시 만들 때 `max-size`를 붙인다.

`docker logs`가 조용히 끝났다고 해서 기록이 거기서 끝난 건 아니다. 서버가 한 번이라도 갑자기 꺼진 적이 있다면, 기록이 생각보다 일찍 끊겨 보이는지 의심해 볼 만하다.
