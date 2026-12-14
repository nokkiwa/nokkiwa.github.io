---
comments: true
layout: post
title: docker system df가 "회수 가능 2.1GB"라던 볼륨에 MySQL 데이터베이스가 들어 있었다 — prune 전에 볼 것
date: 2026-12-19 09:00:00 +0900
category: infra
---

서버 디스크를 정리하려고 Docker가 얼마나 쓰고 있는지부터 봤다.

```
$ docker system df
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          35        14        10.06GB   3.193GB (31%)
Containers      14        8         1.315GB   1.315GB (99%)
Local Volumes   12        3         2.379GB   2.146GB (90%)
Build Cache     272       0         6.227GB   4.071GB
```

볼륨 12개 중 9개, 2.1GB가 "회수 가능(RECLAIMABLE)"이다. 이름만 보면 지워도 되는 찌꺼기 같다. `docker volume prune` 한 줄이면 2.1GB가 생긴다. 지우기 전에 안을 열어 봤다.

## 9개 안에 든 것

`docker system df -v`의 볼륨 목록에서 `LINKS`가 0인 것이 회수 가능으로 잡힌 볼륨이다. 어떤 컨테이너도 붙어 있지 않다는 뜻이다. 9개 모두 이름이 64자리 16진수였다. 사람이 이름을 붙인 적이 없는 **익명 볼륨**이다.

이름으로는 아무것도 알 수 없으니 만든 날짜와 안에 든 폴더를 봤다.

```bash
for v in $(docker volume ls -qf dangling=true); do
  d=$(docker volume inspect -f '{% raw %}{{.Mountpoint}}{% endraw %}' "$v")
  echo "${v:0:12} $(docker volume inspect -f '{% raw %}{{.CreatedAt}}{% endraw %}' "$v" | cut -c1-10) \
$(sudo du -sh "$d" | cut -f1) $(sudo ls "$d" | head -5 | tr '\n' ' ')"
done
```

| 안에 든 것 | 개수 | 크기 | 만든 날 |
|---|---|---|---|
| `docker/registry/v2/...` (이미지 레지스트리 저장소) | 6 | 각 227~254MB | 10월 21일 ~ 11월 3일 |
| `#innodb_redo`, `mysql`, `(DB 이름)` … (MySQL 데이터 디렉터리) | 3 | 각 212~220MB | 10월 21일, 10월 27일 |

레지스트리 6개는 로컬에 띄웠던 이미지 레지스트리가 받아 둔 이미지들이다. 다시 푸시하면 되니 사라져도 큰일은 아니다.

MySQL 3개는 다르다. 그중 2개에는 테이블 12개짜리 데이터베이스가 들어 있었다. 시험용으로 띄웠던 DB였지만 아직 누가 쓸지 모르는 데이터다. `docker volume prune`을 쳤다면 확인 질문 한 번에 이 세 개가 같이 지워졌을 것이다.

## 익명 볼륨은 어디서 생기나

이미지가 `VOLUME`을 선언해 두면, 컨테이너를 만들 때마다 그 경로에 익명 볼륨이 하나씩 새로 생긴다. 이 서버에 있는 이미지들을 확인했다.

```
$ docker image inspect -f '{% raw %}{{json .Config.Volumes}}{% endraw %}' mysql:8.4 registry:2 redis:7.4 nginx:1.30.7-alpine
{"/var/lib/mysql":{}}
{"/var/lib/registry":{}}
{"/data":{}}
null
```

MySQL, 레지스트리, Redis 이미지는 데이터 경로를 `VOLUME`으로 선언해 둔다. `-v`를 따로 주지 않아도 데이터는 컨테이너 안이 아니라 익명 볼륨에 쌓인다. 그다음이 문제다. 컨테이너를 어떻게 지우느냐에 따라 볼륨이 남기도 하고 같이 사라지기도 한다.

운영 서버에서 prune을 시험해 볼 수는 없어서, 지난번 [재시작 정책 시험](/infra/2026/12/03/docker-restart-policy-after-reboot.html) 때처럼 `docker:29.10.0-dind` 컨테이너 안에 격리된 Docker를 띄워 시험했다. 서버와 같은 29.10.0이다.

| 지우는 방법 | 익명 볼륨 |
|---|---|
| `docker run ...` 후 `docker rm` | **남는다** |
| `docker run --rm ...` | 같이 지워진다 |
| `docker run ...` 후 `docker rm -v` | 같이 지워진다 |

`docker rm`만 쓰면 볼륨은 주인 없이 남는다. 이렇게 남은 것이 `system df`에서 회수 가능으로 잡힌다.

### compose는 더 헷갈린다

compose 파일에 이름 없이 `volumes: ["/data"]`라고만 적으면(또는 이미지가 `VOLUME`을 선언하면) 역시 익명 볼륨이다. 컨테이너가 시작할 때마다 `/data/rows`에 한 줄씩 더하게 해 두고 compose 명령을 차례로 실행했다.

| 명령 | `/data/rows` 줄 수 | 볼륨 상태 |
|---|---|---|
| `docker compose up -d` | 1 | 1개 |
| `docker compose up -d --force-recreate` | 2 | 1개 (같은 볼륨을 이어 씀) |
| `docker compose down` | | 1개, 주인 없음 |
| `docker compose up -d` | **1** | 2개 (새 빈 볼륨 + 옛 볼륨) |
| `docker compose down -v` | | 1개 (지금 것만 지워지고 옛 볼륨은 남음) |

`--force-recreate`처럼 compose가 컨테이너를 다시 만들 때는 옛 익명 볼륨을 새 컨테이너에 이어 붙여 준다. 하지만 `down` 뒤에 `up`을 하면 새 빈 볼륨으로 시작한다. DB라면 **앱 입장에서는 데이터가 몽땅 사라진 것처럼 보인다.** 실제 데이터는 주인 없는 익명 볼륨 안에 그대로 남아 있다. 이 상태에서 "회수 가능하다"며 prune을 하면 그때 정말로 사라진다.

같은 시험을 이름 있는 볼륨으로 바꿔서 해 봤다.

```yaml
services:
  db:
    image: busybox:1.37.0
    command: sh -c 'date +%s >> /data/rows; sleep 1d'
    volumes: ["db-data:/data"]
volumes:
  db-data:
```

이번에는 `down` 뒤 `up`을 해도 줄 수가 2로 이어졌다. `docker volume prune`에도 남았다. 데이터가 들어가는 경로에는 이름을 붙여 두는 게 맞다.

## prune은 무엇을 지우나

같은 격리 환경에서 세 가지를 준비했다. 주인 없는 익명 볼륨, 안 쓰는 이름 있는 볼륨(`keepme`), 그리고 멈춘 컨테이너가 붙들고 있는 익명 볼륨이다.

| 명령 | 지운 것 | 남긴 것 |
|---|---|---|
| `docker volume prune` | 주인 없는 익명 볼륨 | 이름 있는 볼륨, 멈춘 컨테이너의 볼륨 |
| `docker volume prune -a` | 주인 없는 볼륨 전부 (이름 있는 것 포함) | 컨테이너가 붙든 볼륨 |
| `docker system prune` | 멈춘 컨테이너 (볼륨은 안 지움) | 볼륨. 단 그 컨테이너의 익명 볼륨은 이제 주인 없음 |
| `docker system prune --volumes` | 멈춘 컨테이너 **와 그 익명 볼륨까지 한 번에** | 이름 있는 볼륨 |

마지막 줄을 조심해야 한다. `system df`에서 회수 가능으로 안 잡혀 있던 볼륨도, 그 볼륨을 붙든 컨테이너가 멈춰 있기만 하면 `system prune --volumes` 한 번에 컨테이너와 같이 지워진다. 이 서버에도 멈춘 Redis 컨테이너가 익명 볼륨 하나를 붙들고 있다.

현재 Docker 문서도 `docker volume prune`은 기본적으로 익명 볼륨만 지우고, `-a`를 줘야 이름 있는 볼륨까지 지운다고 설명한다. 오래된 글에서는 다르게 설명하는 경우도 있으니, 쓰는 버전에서 `docker volume prune --help`로 한 번 보는 게 안전하다.

## 지우기 전에 보는 법

`docker volume prune`이 지울 목록은 이렇게 미리 볼 수 있다. 시험 환경에서 이 목록에 나온 개수와 `docker volume prune`이 실제로 지운 개수가 같았다.

```bash
docker volume ls -f dangling=true -f label=com.docker.volume.anonymous
```

Docker가 익명 볼륨에 `com.docker.volume.anonymous` 라벨을 붙여 두기 때문에 이렇게 거를 수 있다. 목록이 나오면 위의 반복문으로 각 볼륨의 날짜와 내용을 본다. 남길지 애매한 것은 지우기 전에 묶어 둔다.

```bash
docker run --rm -v (볼륨 이름):/v:ro -v "$PWD":/out busybox:1.37.0 \
  tar czf /out/volume-backup.tgz -C /v .
```

볼륨을 읽기 전용(`:ro`)으로 붙여서 통째로 압축한다. 시험 환경에서 이렇게 뜬 백업에 `rows` 파일이 그대로 들어 있는 것을 확인했다. MySQL처럼 돌아가는 DB라면 컨테이너를 멈춘 뒤에 떠야 깨지지 않은 사본이 된다.

## 시험하다가 나도 하나 남겼다

시험이 끝나고 격리 환경 컨테이너를 `docker rm -f`로 지웠다. 그리고 서버의 주인 없는 볼륨을 다시 세어 보니 9개가 10개가 돼 있었다.

```
$ docker image inspect -f '{% raw %}{{json .Config.Volumes}}{% endraw %}' docker:29.10.0-dind
{"/var/lib/docker":{}}
```

`docker:dind` 이미지도 `/var/lib/docker`를 `VOLUME`으로 선언한다. `-v` 없이 지웠으니 그 안의 Docker 데이터 7MB가 익명 볼륨으로 남은 것이다. 만든 시각이 시험 시작 시각과 같고, 안에 시험용 볼륨 이름이 들어 있는 것까지 확인한 뒤 그 하나만 `docker volume rm`으로 지웠다. 시험 컨테이너는 `docker rm -f -v`로 지웠어야 했다.

## 이 서버에서는

볼륨 9개는 아직 지우지 않았다. 레지스트리 6개는 지워도 될 가능성이 크지만, MySQL 3개는 시험을 돌린 쪽에서 필요 없는지 확인한 뒤 지울 생각이다. 지금 당장 안전하게 공간을 만들 수 있는 쪽은 빌드 캐시다. 6.2GB가 쌓여 있는데 `docker builder prune`은 캐시만 지우므로, 다음 빌드가 조금 느려질 뿐 데이터가 사라지지는 않는다.

## 확인 순서

1. `docker system df`로 볼륨의 회수 가능 크기를 본다. 이 숫자는 "아무 컨테이너도 안 붙어 있다"는 뜻일 뿐 "필요 없다"는 뜻이 아니다.
2. `docker volume ls -f dangling=true -f label=com.docker.volume.anonymous`로 prune 대상을 뽑는다.
3. 각 볼륨의 만든 날짜와 맨 위 폴더를 본다. `mysql`, `#innodb_redo`, `PG_VERSION` 같은 DB 흔적이 있으면 멈춘다.
4. 남길지 애매하면 `tar`로 묶어 두고 지운다.
5. `docker system prune --volumes`는 멈춘 컨테이너의 볼륨까지 지운다. 쓰기 전에 `docker ps -a -f status=exited`부터 본다.
6. 앞으로는 DB 경로에 이름 있는 볼륨을 쓰고, 시험 컨테이너는 `--rm`이나 `docker rm -v`로 지운다.

"회수 가능"은 Docker가 보기에 쓰는 컨테이너가 없다는 뜻이다. 그 안에 지울 수 없는 데이터가 들었는지는 Docker도 모른다. 그건 직접 열어 봐야 안다.
