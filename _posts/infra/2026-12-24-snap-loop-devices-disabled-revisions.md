---
comments: true
layout: post
title: lsblk에 loop 장치가 32개 — snap 6.3GB 중 2GB는 아무도 안 쓰는 GNOME 런타임이었다
date: 2026-12-24 09:00:00 +0900
category: infra
---

지난 두 글([볼륨](/infra/2026/12/19/docker-volume-prune-anonymous-mysql.html), [컨테이너·빌드 캐시](/infra/2026/12/22/docker-container-layer-build-cache.html))에서 Docker가 쓰는 디스크를 열어 봤다. 디스크 정리 김에 `lsblk`도 쳐 봤는데, 실제 디스크는 하나인데 목록이 화면을 넘어갔다.

```
$ lsblk -d -o NAME,SIZE,TYPE
NAME     SIZE TYPE
loop0      4K loop
loop1   66.8M loop
loop2   68.9M loop
...
loop32 298.6M loop
sda    476.9G disk
```

`loop` 장치가 32개다. loop 장치는 파일 하나를 디스크처럼 붙이는 장치다. 무엇이 붙어 있는지는 `/sys`에서 볼 수 있다.

```bash
for l in /sys/block/loop*/loop/backing_file; do cat "$l"; done | sort
```

32개 전부 `/var/lib/snapd/snaps/` 아래 `.snap` 파일이었다. snap 패키지는 압축된 읽기 전용 파일시스템(squashfs) 이미지 하나로 배포되고, 설치하면 그 파일이 `/snap/(이름)/(리비전)`에 그대로 마운트된다. 패키지 하나마다 loop 장치 하나다. 그냥 `df`를 치면 이 장치들이 전부 사용률 100%로 나오는 것도 같은 이유다(`df -x squashfs`로 뺄 수 있다).

```
$ du -sh /var/lib/snapd/snaps
6.3G	/var/lib/snapd/snaps
```

## 무엇이 깔려 있나

이 머신은 우분투 데스크톱으로 설치한 뒤 서버로 쓰고 있다. 그래서 Firefox와 소프트웨어 센터(snap-store)가 snap으로 들어 있고, [certbot 글](/infra/2026/12/15/certbot-two-timers-renewal.html)에서 본 snap판 certbot도 있다. snap은 17개인데 파일은 31개다.

```
$ snap list --all
이름               버전       개정   추적            발행인         노트
certbot            5.12.1     6014   latest/stable   certbot-eff**  classic
certbot            5.12.0     6005   latest/stable   certbot-eff**  사용 불가,classic
core20             20261023   3015   latest/stable   canonical**    base
core20             20260901   2922   latest/stable   canonical**    base,사용 불가
...
```

거의 모든 snap이 두 줄씩이다. `사용 불가`(영어로는 `disabled`)라고 붙은 줄이 직전 리비전이다.

## 리비전이 두 개씩인 이유

snap은 업데이트할 때 옛 리비전을 지우지 않고 남겨 둔다. 새 버전에 문제가 있으면 `snap revert`로 바로 되돌리기 위해서다. 몇 개를 남길지는 `refresh.retain` 설정이 정한다.

```
$ snap get system refresh.retain
오류: snap "core" has no "refresh.retain" configuration option
```

따로 정한 적이 없다는 뜻이다. snapd 문서에 따르면 기본값은 일반 우분투에서 2(지금 것 + 직전 것), Ubuntu Core에서 3이고, 설정할 수 있는 최솟값이 2다. 디스크를 아끼려면 `snap set system refresh.retain=2`를 하라는 글이 많은데, 일반 우분투에서는 이미 2라서 아무것도 바뀌지 않는다. 옛 블로그 글 중에는 기본값을 3으로 설명하는 것도 있다.

직전 리비전은 14개, 합쳐서 2.98GB였다. 지우는 명령은 이렇다.

```bash
sudo snap remove (이름) --revision=(리비전)
```

그런데 이건 한 번 비우고 끝나는 공간이 아니다. snap은 하루 네 번 스스로 업데이트를 확인한다.

```
$ snap refresh --time
timer: 00:00~24:00/4
last: today at 13:31 KST
next: today at 20:00 KST
```

certbot이 좋은 예다. certbot 글을 쓸 때 5.10.0이던 것이 글을 쓰는 사이에 5.11.0이 됐고, 그 뒤 12월 16일 08:26에 5.12.0, 18일 10:56에 5.12.1로 올라갔다. 2주도 안 돼 세 번이다. 업데이트할 때마다 지금 것이 직전 리비전이 되고, 그 전 것은 snapd가 알아서 지운다. 직전 리비전을 지워도 다음 업데이트 때 하나가 다시 생긴다. 결국 snap 하나당 두 벌로 돌아온다.

### 인터넷에서 도는 정리 스크립트

직전 리비전을 한 번에 지우는 스크립트가 흔히 돈다.

```bash
snap list --all | awk '/disabled/{print $1, $3}' |
  while read name rev; do sudo snap remove "$name" --revision="$rev"; done
```

이 서버에서 앞부분만 돌려 보니 아무것도 나오지 않았다.

```
$ snap list --all | awk '/disabled/' | wc -l
0
$ LANG=C snap list --all | awk '/disabled/' | wc -l
14
```

한국어 환경에서는 `disabled`가 `사용 불가`로 번역돼 나오기 때문이다. 오류도 없이 "지울 게 없다"로 끝난다. 이런 스크립트는 `LANG=C`를 붙여서 돌려야 한다.

## 연결된 곳이 없는 런타임 두 개

직전 리비전보다 오래 남는 공간이 따로 있었다. snap 목록에 `gnome-3-38-2004`, `gnome-42-2204` 같은 이름이 있다. 앱이 아니라 GNOME 라이브러리를 묶어 둔 **런타임 snap**이다. 앱 snap이 content 인터페이스로 여기에 연결해서 라이브러리를 빌려 쓴다.

누가 무엇에 연결돼 있는지는 `snap connections`로 볼 수 있다.

```
$ snap connections --all | grep content
content                -                                        gnome-3-38-2004:gnome-3-38-2004   -
content                -                                        gnome-42-2204:gnome-42-2204       -
content                -                                        gtk-common-themes:gtk-2-themes    -
content[gnome-core26]  firefox:gnome-core26                     gnome-core26:gnome-core26         -
content[gnome-46-2404] snap-store:gnome-46-2404                 gnome-46-2404:gnome-46-2404       -
content[gnome-46-2404] snapd-desktop-integration:gnome-46-2404  gnome-46-2404:gnome-46-2404       -
...
```

두 번째 칸(Plug)이 `-`이면 그 슬롯에 연결된 앱이 없다는 뜻이다. 다만 슬롯 하나가 비었다고 snap 전체가 안 쓰이는 건 아니다. `gtk-common-themes`는 `gtk-2-themes` 슬롯이 비어 있지만 `gtk-3-themes`, `icon-themes` 슬롯은 Firefox 등이 쓰고 있다. 런타임 두 개는 가진 슬롯이 하나뿐이고 그게 비어 있었다. 각 snap의 base(`/snap/(이름)/current/meta/snap.yaml`의 `base:`)까지 같이 정리하면 이렇다.

| snap | base | 쓰는 앱 |
|---|---|---|
| firefox | core26 | (앱) |
| snap-store, snapd-desktop-integration, certbot | core24 | (앱) |
| gnome-core26, mesa-2604 | core26 | firefox |
| gnome-46-2404, mesa-2404 | core24 | snap-store, snapd-desktop-integration |
| gtk-common-themes | bare | firefox, snap-store, snapd-desktop-integration |
| **gnome-42-2204** | core22 | **없음** |
| **gnome-3-38-2004** | core20 | **없음** |
| **core22, core20** | | **위 두 런타임뿐** |

앱들이 새 런타임(core24, core26 기반)으로 옮겨 가면서 옛 런타임 두 개와 그 base 두 개가 통째로 남았다. 직전 리비전까지 합쳐 **1.99GB**다. `gnome-3-38-2004`는 하나는 설치할 때인 2023년 3월 파일, 다른 하나는 2024년 6월 파일이었다. 2년 넘게 아무도 안 쓰는 런타임이 loop 장치 두 개를 차지하고 있었다.

이건 snapd에 이미 보고된 동작이다. Launchpad의 "Unused content snaps not autoremoved"(2017926) 버그가 2023년에 올라와 여러 사람이 같은 증상을 확인했다. 의존성으로 딸려 들어온 런타임은, 쓰던 앱이 다른 런타임으로 옮겨 가도 snapd가 지우지 않는다. apt의 `autoremove` 같은 명령도 snap에는 없다.

### 지우기 전에 볼 것

반대로, 쓰고 있는 런타임을 지우는 것도 막아 주지 않는다. Firefox가 아직 `gnome-3-38-2004`를 쓰던 시절, 아무 경고 없이 그 런타임이 지워지고 Firefox가 실행되지 않았다는 버그(2015348)가 있다. base snap은 쓰는 snap이 남아 있으면 지워지지 않는다는 보고도 있다. 그러니 지우는 순서는 이렇다.

1. `snap connections (런타임 이름)`으로 그 snap의 슬롯이 **전부** 연결이 없는지 본다.
2. 런타임을 먼저 지운다(`sudo snap remove gnome-3-38-2004`).
3. 그다음 그 런타임만 쓰던 base를 지운다(`sudo snap remove core20`).

`snap remove`는 기본적으로 그 snap의 데이터를 스냅샷으로 떠 둔 뒤 지운다(`snap help remove`). 런타임은 데이터 폴더가 16KB라 상관없지만, 앱을 지울 때는 `snap saved`에 남은 스냅샷도 공간을 차지한다. 떠 둘 필요가 없으면 `--purge`를 붙인다.

## 지운 리비전이 아직 붙어 있었다

loop 장치 32개와 `.snap` 파일 31개가 하나 차이가 났다. 장치마다 원본 파일을 다시 보니 하나가 이랬다.

```
loop8 /var/lib/snapd/snaps/core24_2124.snap (deleted)
```

core24가 업데이트되면서 디스크에서 지워진 옛 리비전이다. `mount`에는 안 나오는데 장치는 아직 붙어 있다. 어느 프로세스의 마운트 정보에 이 장치가 있는지 찾았다.

```bash
grep -l 'loop8 ' /proc/[0-9]*/mountinfo
```

데스크톱 세션에서 도는 `snapd-desktop-integration` snap의 프로세스 두 개가 나왔다. 둘은 같은 마운트 네임스페이스에 있었다. snap 앱은 각자 따로 마운트 네임스페이스에서 돈다. 그 안에서는 실행된 시점의 core24가 그대로 마운트돼 있다. 이 프로세스들은 머신이 켜진 날부터 30일 가까이 돌고 있고, 그동안 core24는 두 번 업데이트됐다. 파일은 지워졌지만 네임스페이스가 붙들고 있어서 66.8MB는 아직 비지 않았다. 그 앱의 프로세스가 모두 끝나고 다시 실행될 때 snapd가 옛 네임스페이스를 버리면서 풀리는 구조다. 이 서버에서 풀리는 것까지 확인하지는 않았다.

## 이 서버에서는

아무것도 지우지 않았다. 나중에 지운다면 쓰는 곳이 없는 런타임 두 개와 base 두 개, 1.99GB가 영구히 비는 공간이다. 나머지 앱의 직전 리비전 약 2GB는 지워도 다음 업데이트 때 돌아온다. 되돌릴 길까지 같이 사라지니 굳이 지울 이유가 적다.

## 확인 순서

1. `lsblk`에 loop 장치가 많으면 `/sys/block/loop*/loop/backing_file`로 무엇이 붙어 있는지 본다.
2. `snap list --all`의 `disabled`(`사용 불가`)는 되돌리기용 직전 리비전이다. 일반 우분투에서 `refresh.retain` 기본값은 이미 최솟값 2다.
3. 스크립트로 `disabled`를 거를 때는 `LANG=C`를 붙인다.
4. `snap connections --all`에서 Plug가 `-`인 content 슬롯을 찾고, 그 snap의 슬롯이 전부 비어 있을 때만 안 쓰는 런타임으로 본다. 런타임, 그 base 순서로 지운다.
5. `(deleted)`로 남은 loop 장치는 그 파일을 붙든 프로세스를 다시 시작해야 공간이 빈다.

snap은 업데이트도 정리도 알아서 하는 것처럼 보인다. 그런데 알아서 하는 건 리비전 개수 맞추기까지다. 쓰는 곳이 없어진 런타임은 계속 남는다. 쓰는 곳이 없는지도 직접 확인해야 안다.
