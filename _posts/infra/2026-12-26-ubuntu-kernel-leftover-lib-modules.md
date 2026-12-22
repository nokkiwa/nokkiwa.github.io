---
comments: true
layout: post
title: /lib/modules에 커널 폴더가 91개 — 부팅해 본 건 12개, 옛 이름 패키지를 지우면 커널 업데이트가 끊긴다
date: 2026-12-26 09:00:00 +0900
category: infra
---

디스크에 뭐가 쌓였는지 보다가 `/lib/modules`를 열었다. 커널 버전마다 모듈 폴더가 하나씩 생기는 곳이다.

```
$ ls /lib/modules | wc -l
91
$ dpkg -l | awk '/^ii/ && $2 ~ /^linux-image-[0-9]/{print $2}'
linux-image-5.15.0-208-generic
linux-image-6.8.0-138-generic
linux-image-6.8.0-149-generic
```

깔려 있는 커널은 3개인데 폴더는 91개다. 나머지 88개는 이미 지워진 커널의 폴더다. 5.15가 53개, 6.8이 32개, 6.5가 3개였다.

이 서버가 2년 반 동안 실제로 부팅한 커널은 몇 개인지도 세어 봤다. `last`는 부팅할 때마다 커널 버전을 같이 남긴다.

```bash
last -x -F reboot | awk '/reboot/{print $4}' | sort | uniq -c
```

| 계열 | 깔린 적 있는 버전 | 부팅한 버전 | 부팅 횟수 |
|---|---|---|---|
| 5.15 | 54 | 1 | 2 |
| 6.5 | 3 | 1 | 1 |
| 6.8 | 34 | 10 | 22 |
| 합계 | **91** | **12** | 25 |

5.15로 부팅한 두 번은 모두 처음 설치한 날, 22.04로 판올림하기 전이었다. 22.04가 된 뒤로 5.15는 한 번도 부팅하지 않았다. 그런데도 새 버전이 나올 때마다 깔리고 지워지기를 반복했다.

## 지운 커널의 폴더는 왜 남나

남은 폴더를 열어 보면 88개 모두 똑같이 파일 10개만 있다. 모듈(`.ko`)은 없다.

```
$ ls /lib/modules/6.8.0-40-generic
modules.alias      modules.builtin.alias.bin  modules.dep      modules.devname  modules.symbols
modules.alias.bin  modules.builtin.bin        modules.dep.bin  modules.softdep  modules.symbols.bin
```

`depmod`가 만드는 색인 파일이다. 패키지에 들어 있던 파일이 아니라서 `dpkg -S`로 찾아도 주인이 없다. 주인이 없으니 패키지를 지울 때 같이 지워지지 않는다. 여기까지는 짐작할 수 있는데, 커널 모듈 패키지의 삭제 스크립트를 보니 한 가지가 더 있었다.

```
$ cat /var/lib/dpkg/info/linux-modules-6.8.0-40-generic.postrm
...
if [ "$1" != remove ]; then
    exit 0
fi

depmod -a -F /boot/System.map-$version $version 2>/dev/null || true
```

모듈을 지운 **뒤에** `depmod`를 한 번 더 돌린다. 지우면서 색인을 새로 만드는 셈이다. 이 파일들을 치우는 코드는 `linux-image` 패키지의 삭제 스크립트에 따로 있고, `purge`일 때만 실행된다.

```
if [ "$1" = purge ]; then
    for extra_file in modules.dep ... modules.\*.bin modules.softdep modules.devname; do
	eval rm -f /lib/modules/$version/$extra_file
    done
    rmdir /lib/modules/$version || true
fi
```

apt에서 `remove`는 설정 파일을 남기고, `purge`는 설정까지 지운다. 커널에는 남길 설정이 딱히 없는데도 이 구분 때문에 `remove`로 지우면 폴더가 남는다. `dpkg -l`에서 `rc`로 시작하는 줄이 그 상태다(지웠지만 설정은 남음).

이 서버의 옛 커널은 자동 업데이트(`unattended-upgrades`)가 지운다. 스크립트를 보면 지울 패키지를 `mark_delete()`로 표시하는데, 이 함수의 `purge` 인자는 기본값이 `False`다. 스크립트 전체에 `purge`라는 단어가 한 번도 안 나온다. 그래서 커널을 지울 때마다 폴더가 하나씩 남았다. 우분투 커뮤니티에도 2023년에 "의도한 동작이냐 버그냐"를 묻는 글이 올라왔는데, 답은 purge를 쓰라는 것이었다.

### 시험해 봤다

`ubuntu:22.04` 컨테이너에 커널 패키지를 깔고 지우는 방법을 바꿔 봤다. 컨테이너 안이라 서버의 커널과 부팅 설정에는 영향이 없다.

| 방법 | `/lib/modules/(버전)` |
|---|---|
| `apt-get remove` | 파일 10개, 1.2MB가 남는다 |
| 그 뒤에 `apt-get autoremove --purge` | **그대로 남는다** |
| 그 뒤에 `apt-get purge '~c'` | 폴더째 없어진다 |
| 처음부터 `apt-get purge` | 남지 않는다 |

둘째 줄이 헷갈리기 쉽다. `autoremove --purge`는 *이제 지울* 패키지를 purge로 지운다. 이미 지워져서 `rc`로 남은 것은 건드리지 않는다.

`~c`는 `rc` 상태인 패키지를 전부 고르는 apt 패턴이다. 그런데 전부가 문제다. 이 서버에는 `rc`가 269개 있고, 그중 5개는 커널이 아니었다. DB 패키지가 `rc`로 남아 있다면 더 조심해야 한다. MySQL 서버 패키지처럼 purge할 때 데이터 디렉터리까지 지울지 묻는 것도 있다. 커널만 고르려면 이렇게 쓴다.

```bash
# -s: 실제로 지우지 않고 목록만 본다
apt-get -s purge '?and(?config-files,?name(^linux-))' | grep '^Purg'
```

이 서버에서는 264개(88개 버전 × 패키지 3개)가 나왔고, 지금 깔려 있는 커널 세 개는 목록에 없었다. 컨테이너에서는 `-s`를 빼고 실행해 폴더가 없어지는 것까지 확인했다.

다만 급한 일은 아니다. 88개를 다 합쳐도 105MB다. 하나에 1.2MB밖에 안 된다. 치울 이유는 용량보다 헷갈림 쪽이다. `/lib/modules`나 `dpkg -l | grep linux-image`만 보면 커널이 90개쯤 깔린 것처럼 보인다. 깔린 것만 보려면 `^ii`로 걸러야 한다.

## 5.15 커널은 왜 계속 깔리나

공간을 실제로 쓰는 쪽은 부팅하지 않는 5.15다. 지금 깔린 5.15.0-208 하나가 패키지 559MB에 initrd 72MB를 쓴다. 새 버전이 나올 때마다 약 114MB를 내려받고 이만큼을 다시 쓴다.

[자동 업데이트 로그를 본 글](/security/2026/12/10/unattended-upgrades-7-months-log.html)에서 5.15가 13개월 동안 22번 깔린 것을 봤다. 그때는 `linux-generic`(5.15)과 `linux-generic-hwe-22.04`(6.8)가 같이 있는 이유를 "판올림하면서 둘 다 남은 것 같다"고 적었다. 판올림 로그를 찾아보니 그 추측은 틀렸다.

판올림 도구는 시작 전 패키지 목록을 `/var/log/dist-upgrade/apt-clone_system_state.tar.gz`에 남겨 둔다. 20.04 때 있던 메타 패키지는 `linux-generic-hwe-20.04` 하나였다. `linux-generic`은 없었다. 그런데 판올림 로그에 이렇게 적혀 있다.

```
$ grep 'linux metapackage' /var/log/dist-upgrade/main.log
19:29:34 INFO installing linux metapackage: linux-generic
19:29:34 DEBUG Installing 'linux-generic' (linux metapackage may have been accidentally uninstalled)
```

(날짜는 줄였다.) 남아 있던 게 아니라 **판올림 도구가 새로 넣은 것**이다. "메타 패키지가 실수로 지워진 것 같다"면서 넣었는데, 실제로는 HWE용 메타 패키지가 멀쩡히 있었다. 18.04에서 20.04로 올릴 때 엉뚱한 클라우드용 커널이 깔렸다는 비슷한 버그 보고(Launchpad 2028306)가 있고, 거기에도 도구가 `hwe`가 붙은 이름을 제대로 다루지 못한다는 분석이 달려 있다.

우분투 문서에 따르면 데스크톱 설치는 HWE 커널, 서버 설치는 기본(GA) 커널을 따라가는 게 기본이다. 둘 다 따라가라는 설명은 없다. 이 서버는 데스크톱으로 설치했으니 원래대로라면 6.8만 있었을 것이다.

## 지울 때의 함정: "지워도 안전한" 패키지

메타 패키지 셋을 놓고 보면 지울 후보가 두 개로 보인다. 5.15를 끌어오는 `linux-generic`과, 이름부터 옛날 것인 `linux-generic-hwe-20.04`다. 뒤엣것은 패키지 설명에도 이렇게 나온다.

```
$ apt-cache show linux-generic-hwe-20.04 | grep -A1 dummy
Description-en: Complete Generic Linux kernel and headers (dummy transitional package)
 Transitional package for upgrades. This package can be safely removed.
```

"지워도 안전하다"고 한다. 자동 정리까지 함께 돌렸을 때 무엇이 지워지는지 `-s`로 미리 봤다.

```
$ apt-get -s --autoremove purge linux-generic-hwe-20.04 | awk '/^Purg/{print $2}' | grep linux
linux-generic-hwe-20.04
linux-generic-hwe-22.04
linux-headers-generic-hwe-22.04
linux-image-generic-hwe-22.04
```

지금 쓰는 6.8 커널의 메타 패키지가 같이 지워진다. 6.8 커널 자체는 남아서 부팅은 된다. 그런데 메타 패키지가 없으면 **새 6.8 커널이 나와도 더는 깔리지 않는다.** 아무 오류 없이 커널 보안 업데이트만 끊긴다.

이유는 `apt-mark`에 있었다.

```
$ apt-mark showmanual | grep ^linux
linux-generic
linux-generic-hwe-20.04
$ apt-mark showauto | grep -E '^linux-generic'
linux-generic-hwe-22.04
```

직접 설치한 것으로 표시된 건 옛 이름 쪽이고, 진짜로 필요한 `hwe-22.04`는 거기에 딸려 온 자동 설치로 표시돼 있다. 옛 이름을 지우면 붙들고 있던 이유가 없어져서 자동 정리 대상이 된다. 그러니 지우기 전에 이 한 줄이 먼저다.

```bash
sudo apt-mark manual linux-generic-hwe-22.04
```

### 반대쪽은 덜 지워진다

5.15를 끊으려고 `linux-generic`만 지우면 이번에는 반대 일이 생긴다.

```
$ apt-get -s --autoremove purge linux-generic | awk '/^Purg/{print $2}' | grep linux
linux-generic
linux-headers-generic
```

5.15 커널은 목록에 없다. `linux-image-generic`이 남아 있어서 새 5.15가 나오면 계속 깔린다. 이것도 자동 설치로 표시된 패키지인데 자동 정리에서 빠졌다. apt 설정에 예외가 있기 때문이다.

```
$ grep -A6 NeverAutoRemove /etc/apt/apt.conf.d/01autoremove
  NeverAutoRemove
  {
	"^firmware-linux.*";
	"^linux-firmware$";
	"^linux-image-[a-z0-9]*$";
	"^linux-image-[a-z0-9]*-[a-z0-9]*$";
  };
```

커널 메타 패키지가 실수로 지워지지 않게 하는 보호 규칙이다. `linux-image-generic`은 셋째 줄에 걸려 보호받는다. 그런데 `linux-image-generic-hwe-22.04`는 하이픈이 더 많고 점도 있어서 어느 줄에도 안 걸린다. 그래서 안 쓰는 5.15 쪽은 남고, 쓰고 있는 6.8 쪽은 지워지는 결과가 나왔다.

5.15를 끊으려면 두 개를 같이 적어야 한다. 이렇게 하면 시뮬레이션에서 5.15 관련 패키지 8개만 나오고 6.8은 하나도 없었다.

```bash
apt-get -s --autoremove purge linux-generic linux-image-generic
```

`--autoremove`는 커널과 상관없이 쌓여 있던 다른 자동 설치 패키지도 함께 지운다. 이 서버에서도 예전에 지운 `npm`에 딸려 왔던 `node-*` 패키지가 잔뜩 나왔다. `grep`으로 거르지 않은 전체 목록도 한 번은 봐야 한다.

### 지우지 않을 이유도 있다

5.15를 남겨 두면 6.8이 부팅에 실패할 때 GRUB에서 다른 계열 커널을 고를 수 있다. 다만 이 서버에는 직전 6.8 커널(6.8.0-138)도 같이 남아 있어서, 새 버전 하나가 잘못된 정도라면 그걸로도 된다. 그리고 2년 반 동안 한 번도 부팅해 보지 않은 커널이 막상 필요할 때 잘 뜰지는 모른다. 비상용으로 둘 거라면 한 번은 부팅해 봐야 한다.

`/boot`을 따로 나눈 서버라면 판단이 달라진다. 커널 하나가 `/boot`에서 90~105MB를 쓰는데, 이 서버처럼 세 벌을 두면 업데이트 도중에는 네 벌이 같이 있게 된다. 이 서버는 `/boot`이 루트와 같은 파티션이라 문제가 없었다.

## 이 서버에서는

아무것도 지우지 않았다. 정리한다면 순서는 이렇다.

1. `apt-mark manual linux-generic-hwe-22.04`로 지금 쓰는 커널의 메타 패키지를 고정한다.
2. `linux-generic`과 `linux-image-generic`을 같이 지워 5.15를 더 받지 않게 한다.
3. `rc`로 남은 커널 패키지를 purge해 남은 폴더 88개를 치운다.

1번은 정리를 안 하더라도 해 두는 게 좋다. 누가 나중에 "안전하게 지울 수 있다"는 말만 믿고 옛 이름을 지울 수도 있다.

## 확인 순서

1. `ls /lib/modules | wc -l`과 `dpkg -l | grep -c '^ii  linux-image-[0-9]'`를 비교한다. 차이만큼이 지운 커널이 남긴 폴더다.
2. `last -x -F reboot`로 실제로 부팅한 커널 계열을 본다.
3. `dpkg -l 'linux-generic*' | grep ^ii`로 메타 패키지가 몇 계열인지 본다. 둘이면 양쪽 커널을 다 받고 있다.
4. `apt-mark showmanual | grep ^linux`에 지금 쓰는 계열의 메타 패키지가 있는지 본다. 없으면 `apt-mark manual`로 고정한다.
5. 커널 관련 패키지를 지울 때는 먼저 `-s`를 붙여 목록을 보고, 지금 쓰는 커널(`uname -r`)과 메타 패키지가 거기 없는지 확인한다.
