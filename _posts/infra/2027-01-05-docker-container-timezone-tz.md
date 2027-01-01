---
comments: true
layout: post
title: 도커 컨테이너 시간 설정 — TZ=Asia/Seoul을 줘도 UTC로 남는 이미지와, date와 앱 시각이 다른 경우
date: 2027-01-05 09:00:00 +0900
category: infra
---

서버에 떠 있는 컨테이너들의 시각을 한 번에 찍어 봤다. 호스트는 저녁 6시 23분이었다.

```bash
for c in $(docker ps -q); do
  echo "$(docker inspect -f '{% raw %}{{.Config.Image}}{% endraw %}' $c): $(docker exec $c date 2>&1 | head -1)"
done
```

| 컨테이너 | `date` 결과 |
|---|---|
| nginx, MySQL, 메시지 큐, 앱 2개 | `09:23 UTC` |
| 다른 앱 2개 | `18:23 KST` |
| 셸이 없는 컨테이너 2개 | `date` 명령이 없음 (로그는 UTC) |

한 서버인데 컨테이너에 따라 9시간이 차이 난다. 한국 시간으로 나온 두 개에만 `TZ=Asia/Seoul` 환경 변수가 있었다. 나머지에도 같은 변수를 넣으면 될 것 같지만, 시험해 보니 **변수를 넣어도 UTC로 남는 이미지**가 있었다. 오류도 나지 않는다.

## TZ가 듣지 않는 이미지

일회용 컨테이너에 설정을 하나씩 주고 `date`를 실행했다. 실제 시각은 18시 24~30분이다.

| 이미지 | 시간대 파일 | 설정 없음 | `TZ=Asia/Seoul` |
|---|---|---|---|
| `debian:13-slim` | 있음 | 09시 UTC | 18시 KST |
| `nginx:1.30.9-alpine` | 있음 | 09시 UTC | 18시 KST |
| `node:24.24.0-bookworm-slim` | 있음 | 09시 UTC | 18시 KST |
| `python:3.14-slim` | 있음 | 09시 UTC | 18시 KST |
| `eclipse-temurin:21-jre-alpine` | 있음 | 09시 UTC | 18시 KST |
| `alpine:3.23` | **없음** | 09시 UTC | **09시 UTC** |
| `node:24-alpine` | **없음** | 09시 UTC | **09시 UTC** |
| `amazoncorretto:21-alpine` | **없음** | 09시 UTC | **09시 UTC** |
| `ubuntu:24.04` | **없음** | 09시 UTC | **09시 Asia** |
| `busybox:1.37.0` | **없음** | 09시 UTC | **09시 Asia** |

`Asia/Seoul`은 이름일 뿐이다. 실제로 몇 시간을 더할지는 `/usr/share/zoneinfo/Asia/Seoul` 파일에 들어 있다. 용량을 줄인 이미지에는 이 파일이 없는 경우가 있고, 그러면 9시간을 더하지 못하고 UTC로 계산한다.

Ubuntu와 busybox의 `Asia`라는 표시가 헷갈린다. 시간대가 적용된 것처럼 보이지만 시각은 UTC다. 파일을 못 찾으니 `Asia/Seoul`의 앞부분을 시간대 이름으로 읽고 시차는 0으로 둔 것이다. 이름을 `Asia/Seuol`로 잘못 적어도 똑같이 나온다. **`date` 끝에 `Asia`가 보이면 설정이 안 먹은 것이다.**

## 고치는 법

파일이 없으면 이미지를 만들 때 넣는다. Alpine에서 확인했다.

```dockerfile
FROM alpine:3.23
RUN apk add --no-cache tzdata
ENV TZ=Asia/Seoul
```

이러면 `18:30 KST`가 나온다. 이미지는 8.43MB에서 8.92MB로 늘었다. `ubuntu:24.04`에서는 `apt-get update && apt-get install -y tzdata`로 넣으면 똑같이 된다.

이미지를 다시 만들기 어려우면 `TZ=KST-9`도 된다. 파일 없이 시차를 직접 적는 방식이라 위의 이미지에서 모두 한국 시간이 나왔다. 부호는 생각과 반대다.

| 값 | 결과 (실제 18시 24분) |
|---|---|
| `TZ=KST-9` | 18:24 KST |
| `TZ=KST+9` | **00:24 KST** |

이 표기는 "현지 시각에 몇 시간을 더해야 UTC가 되는가"를 적는다. 한국은 9시간을 빼야 UTC이므로 `-9`다. `+9`로 적으면 KST라고 표시되면서 18시간이 틀린다.

## date가 맞아도 앱은 틀릴 수 있다

`date`로 확인하고 끝내면 안 되는 이유가 있다. 같은 설정을 주고 `date`와 앱이 보는 시각을 비교했다.

| 이미지 | 설정 | `date` | 앱 |
|---|---|---|---|
| `node:24-alpine` | `TZ=Asia/Seoul` | UTC | **KST** |
| `amazoncorretto:21-alpine` | `TZ=Asia/Seoul` | UTC | **KST** |
| `node:24.24.0-bookworm-slim` | `/etc/localtime` 마운트 | KST | **UTC** |
| `amazoncorretto:21-alpine` | `/etc/localtime` 마운트 | KST | **UTC** |

위의 두 줄은 Node와 Java가 시간대 자료를 직접 들고 다니기 때문이다. 이미지에 파일이 없어도 `TZ` 이름만 있으면 계산한다. 대신 같은 컨테이너에서 도는 셸 스크립트는 UTC로 남는다. Python은 이미지의 파일을 쓰는데, 공식 이미지는 `python:3.14-alpine`에도 파일이 들어 있어서 `TZ`만으로 됐다.

아래 두 줄이 더 문제다. 호스트의 `/etc/localtime`을 읽기 전용으로 붙이는 방법은 널리 쓰인다. `date`는 모든 이미지에서 한국 시간으로 바뀌었다. 그런데 Node(Debian 계열)와 Corretto는 UTC 그대로였다.

Node 이미지 안을 보니 이유가 나왔다.

```
$ docker run --rm -v /etc/localtime:/etc/localtime:ro node:24.24.0-bookworm-slim sh -c '
    readlink /etc/localtime
    grep zoneinfo /proc/self/mounts | cut -d" " -f2
    TZ=UTC date'
/usr/share/zoneinfo/Etc/UTC
/usr/share/zoneinfo/Etc/UTC
Fri Jan  1 18:30:39 KST 2027
```

이 이미지의 `/etc/localtime`은 `Etc/UTC` 파일을 가리키는 링크다. Docker는 링크를 따라가서 **`Etc/UTC` 파일 자리에 서울 시간대 파일을 덮어 붙였다.** `date`는 파일 내용을 읽으니 한국 시간을 낸다. 링크 이름은 여전히 `Etc/UTC`이고, Node가 낸 시간대도 그 이름과 같은 UTC였다.

부작용도 있다. 이 컨테이너 안에서는 `TZ=UTC`라고 분명히 적어도 한국 시간이 나온다. UTC 파일 자체가 바뀌었기 때문이다.

마운트에 `TZ=Asia/Seoul`을 같이 주면 `date`와 Node가 모두 한국 시간이 됐다. 그럴 바에는 마운트 없이 `TZ`와 시간대 파일만 쓰는 쪽이 단순하다.

확인은 앱이 쓰는 언어로 직접 한다.

```bash
docker exec (컨테이너) node -p 'new Date().toString()'
docker exec (컨테이너) python -c 'import datetime; print(datetime.datetime.now())'
```

## MySQL은 바꾸기 전에 생각할 것

데이터베이스는 시각을 저장하고 있어서 나중에 바꾸면 흔적이 남는다. `mysql:8.4`를 UTC로 띄워 한 줄을 넣고, 같은 볼륨에 `TZ=Asia/Seoul`을 준 컨테이너로 바꿔 한 줄을 더 넣었다. 두 열 모두 기본값이 현재 시각이다.

| 넣은 때 | `DATETIME` 열 | `TIMESTAMP` 열 |
|---|---|---|
| UTC일 때 (실제 18:28:04) | **09:28:04** | 18:28:04 |
| KST로 바꾼 뒤 (실제 18:28:12) | 18:28:12 | 18:28:12 |

8초 차이로 넣은 두 줄이 `DATETIME` 열에서는 9시간 떨어져 보인다. MySQL 문서대로 `TIMESTAMP`는 UTC로 바꿔 저장했다가 읽을 때 현재 시간대로 돌려준다. `DATETIME`은 적힌 숫자를 그대로 둔다. 그래서 시간대를 바꾸면 **바꾸기 전의 `DATETIME`만 9시간 어긋난 채 섞인다.** 어느 줄이 옛것인지 표시도 없다.

데이터가 이미 쌓인 DB라면 먼저 `DATETIME` 열이 있는지 본다. 있다면 DB는 UTC로 두고 화면에 보여 줄 때 앱에서 바꾸는 편이 안전하다.

## 설정을 바꿨는데 그대로라면

compose 파일에 `TZ`를 추가하고 두 명령을 차례로 실행했다.

| 명령 | 컨테이너 시각 |
|---|---|
| `docker compose restart` | 09:28 UTC (그대로) |
| `docker compose up -d` | 18:28 KST |

환경 변수는 컨테이너를 만들 때 정해진다. `restart`는 있던 컨테이너를 껐다 켤 뿐이라 바뀐 파일을 반영하지 않는다.

시간대와 상관없이 늘 UTC인 것도 있다. `docker logs -t`가 줄 앞에 붙이는 시각은 `TZ`를 준 컨테이너에서도 `Z`로 끝나는 UTC였다. MySQL 서버 로그도 `log_timestamps` 기본값이 UTC라서 그대로다. 로그끼리 맞춰 볼 때는 끝의 `Z`, `+0000`, `+0900`부터 본다.

## 이 서버에서는

UTC인 컨테이너들은 그대로 두었다. MySQL에는 이미 데이터가 있고, nginx 로그에는 `+0000`이 붙어 있어 시각을 잘못 읽을 일은 적다. 새로 만드는 앱은 처음부터 이미지에 시간대 파일을 넣고 `TZ`를 정해 둘 생각이다.

## 확인 순서

1. 컨테이너에서 `date`를 실행한다. 끝이 `UTC`나 `Asia`면 한국 시간이 아니다.
2. `TZ`를 줬는데 그대로면 `ls /usr/share/zoneinfo/Asia/Seoul`로 파일이 있는지 본다. 없으면 `tzdata`를 설치한다.
3. compose에서 바꿨다면 `restart`가 아니라 `up -d`로 다시 만든다.
4. `date`가 맞아도 앱이 쓰는 언어로 한 번 더 확인한다. `/etc/localtime` 마운트만 쓴 경우에 특히 그렇다.
5. DB는 `DATETIME` 열이 있는지 본 뒤에 바꾼다.

시간대 설정이 틀려도 컨테이너는 오류 없이 잘 돈다. 9시간 어긋난 기록이 쌓인 뒤에야 보이니, 컨테이너를 처음 띄운 날 한 번 찍어 보는 게 가장 싸다.
