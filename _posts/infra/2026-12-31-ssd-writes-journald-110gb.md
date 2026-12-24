---
comments: true
layout: post
title: SSD에 한 달 동안 437GB를 썼다 — 1위는 하루 로그 22MB를 남기는 journald의 110GB
date: 2026-12-31 09:00:00 +0900
category: infra
---

[지난 글](/infra/2026/12/29/swap-full-but-memory-available.html)에서 스왑을 보다가 디스크 쓰기도 궁금해졌다. 이 서버는 SATA SSD 한 개로 돌아간다. 누가 얼마나 쓰고 있는지, SSD 수명을 걱정할 양인지 재 봤다.

## 부팅 후 33일 동안 437GB

```bash
awk '{printf "write=%.1fGB\n", $7*512/1e9}' /sys/block/sda/stat
# write=436.8GB
```

하루 약 13GB다. ext4는 파일시스템을 만든 뒤 지금까지 쓴 양도 따로 기억한다.

```bash
cat /sys/fs/ext4/sda2/lifetime_write_kbytes
# 3740270227   (약 3.8TB)
```

2024년 6월에 설치한 뒤 하루 평균 4GB꼴이다. 최근 한 달은 그 세 배로 쓰고 있다.

## 누가 썼나

cgroup v2에는 서비스마다 `io.stat` 파일이 있고, 그 안의 `wbytes`가 실제로 디스크에 나간 바이트 수다. `iotop`을 며칠 띄워 둘 필요가 없다.

```bash
cd /sys/fs/cgroup/system.slice
for f in */io.stat; do
  w=$(awk -v d="$(cat /sys/block/sda/dev)" '$1==d{sub("wbytes=","",$3); print $3}' "$f")
  [ -n "$w" ] && echo "$((w/1000000))MB ${f%/io.stat}"
done | sort -rn | head
```

| 쓴 양 | 무엇 |
|---|---|
| **110.3GB** | **systemd-journald** |
| 88.1GB | cron이 띄워 둔 장기 실행 프로그램들 |
| 65.7GB | 데스크톱 로그인 세션 (`user.slice`) |
| 18.0GB | docker.service (이미지 받기·빌드) |
| 8.6GB | containerd |
| 4.2GB | snapd |
| 2.3GB | MySQL |
| 0.45GB | rsyslog |

`user.slice`는 `system.slice` 옆 폴더라 따로 봤다. 표에 없는 약 140GB는 지금은 없어진 컨테이너와 서비스, 그리고 어느 서비스에도 묶이지 않은 커널 쓰기다.

브라우저가 도는 세션과 Docker는 그럴 만하다. 이상한 건 1위다. journald는 로그를 받아 적기만 하는데 MySQL의 48배를 썼다.

## 로그 22MB에 디스크 쓰기 3.3GB

이 서버의 journal은 [4GB 상한](/infra/2026/12/12/journald-4gb-cap-retention.html)에 걸려 있다. 110GB를 썼는데 남은 파일은 4GB다. 하루 단위로 나눠 보면 이렇다.

| 하루 기준 | 양 |
|---|---|
| 글자로 뽑은 로그 (`journalctl -o short`, 12월 23일) | 22MB, 12만 6천 줄 |
| 그날 생긴 journal 파일 | 약 90~180MB |
| journald가 디스크에 쓴 양 (33일 평균) | **3.3GB** |
| rsyslog가 디스크에 쓴 양 (33일 평균) | 13MB |

rsyslog도 같은 로그를 `/var/log/auth.log`와 `/var/log/syslog`에 텍스트로 적는다. journald에만 가는 audit 줄을 빼면 12월 23일에 7만 8천 줄, 9.5MB였다. 줄 수는 journald의 60%인데 디스크 쓰기는 **240분의 1**이다.

1분을 따로 재도 비슷했다. 로그가 60줄 들어오는 동안 journald는 2.2MB를 썼다. 한 줄에 37KB다.

## 임시 컨테이너에서 따로 재 봤다

이 서버에만 있는 문제인지 보려고 `ubuntu:22.04` 컨테이너에 같은 버전의 journald만 띄웠다. 80바이트쯤 되는 똑같은 로그를 넣고, 컨테이너마다 `io.stat`이 11분 44초 동안 얼마나 늘었는지 쟀다. 비교용으로 같은 내용을 텍스트 파일에 덧붙이기만 하는 컨테이너도 같이 돌렸다.

| 저장 방식 | 로그 속도 | 들어온 줄 | 디스크 쓰기 | 한 줄당 |
|---|---|---|---|---|
| journald | 10초에 1줄 | 70 | 2.1MB | 31KB |
| journald | 1초에 1줄 | 698 | 13.5MB | 19KB |
| journald | 1초에 약 9줄 | 6,513 | 64.8MB | 10KB |
| 텍스트 덧붙이기 | 1초에 1줄 | 699 | 0.21MB | 0.3KB |
| 텍스트 덧붙이기 | 1초에 약 9줄 | 6,603 | 0.64MB | 0.1KB |
| journald, `Storage=volatile` | 1초에 1줄 | 698 | **0** | 0 |

같은 로그인데 journald가 텍스트보다 65배에서 100배를 썼다. 로그가 드문드문 올수록 한 줄당 비용이 커진다.

## 왜 이렇게 많이 쓰나

텍스트 로그는 파일 끝에 이어 붙이면 끝이다. 30초 동안 쌓인 30줄이 4KB 한두 쪽에 들어간다.

journald 파일은 작은 데이터베이스에 가깝다. 한 줄이 들어오면 본문뿐 아니라 프로그램 이름, PID, 유닛 이름 같은 항목마다 색인이 바뀐다. 이 색인들이 파일 여기저기에 흩어져 있다. 리눅스는 4KB 쪽 단위로 디스크에 쓰니까, 몇십 바이트만 바뀌어도 그 쪽 전체가 나간다. 같은 쪽이 30초 뒤에 또 바뀌면 또 나간다. 그래서 파일은 커지지 않았는데 쓰기만 쌓인다. 시험에서도 13.5MB를 쓰는 동안 journal 파일은 처음 만들어진 8MB 그대로였다.

systemd 저장소에도 [같은 문제를 다루는 이슈](https://github.com/systemd/systemd/issues/40262)가 올해 1월부터 열려 있다. 로그가 1초에 두 줄쯤 들어오는데 디스크 쓰기는 초당 50번씩 나간다는 신고이고, 12월 24일 현재 아직 닫히지 않았다. 신고된 버전은 257인데 249를 쓰는 이 서버에서도 보이니 새 버전만의 문제는 아니다.

`SyncIntervalSec`(기본 5분)를 늘리면 될 것 같지만 이 값은 강제로 동기화하는 간격이다. 바뀐 쪽은 그 전에 커널이 알아서 디스크로 내보낸다(이 서버 설정으로는 30초). 이슈에서도 이 값은 쓰기를 미루는 간격이 아니라고 설명한다. 이건 직접 시험하지 않았다.

## SSD 수명을 걱정할 양인가

이 서버라면 아니다. 비슷한 용량의 소비자용 SSD인 삼성 870 EVO 500GB는 보증 쓰기량이 [300TB](https://www.samsung.com/us/computing/memory-storage/solid-state-drives/870-evo-sata-2-5-ssd-500gb-mz-77e500b-am/)다. 하루 13GB면 60년이 넘는다. 이 서버의 SSD는 저가형이라 제조사가 밝힌 값을 찾지 못했지만, 3분의 1로 잡아도 20년이다.

SSD가 스스로 기록한 값(SMART)도 봤다. 보통 `smartctl -A /dev/sda`로 보는 값이다. 두 가지를 조심해야 했다.

- **단위가 제각각이다.** 241번 `Total_LBAs_Written`은 이름대로면 512바이트 단위여야 한다. 그런데 이 서버에서 914MB를 쓰는 동안 939가 늘었다. 1이 약 1MB라는 뜻이다. 512바이트로 계산했다면 2천 배 작게 봤을 것이다. 지금 값은 약 1,190만, 그러니까 12TB쯤이다. ext4가 기억하는 3.8TB보다 큰 건 리눅스를 깔기 전에도 쓰던 디스크라서로 보인다.
- **수명 값을 그대로 믿기 어렵다.** 남은 수명은 100%, 마모 횟수는 0으로 나온다. 3년 넘게 켜져 있었고 12TB를 쓴 디스크다. 이 모델은 값을 채우지 않는 것 같다.

그래서 이 서버는 SMART의 남은 수명 대신 `lifetime_write_kbytes`가 얼마나 빨리 느는지를 보기로 했다.

라즈베리 파이처럼 SD 카드나 eMMC를 쓰는 기기는 다르다. 견디는 쓰기량이 훨씬 적어서 하루 3GB도 부담이 될 수 있다.

## 줄이고 싶다면

**1. 로그 줄 수를 줄인다.** 시험에서 줄 수가 10분의 1이 되자 쓰기는 6분의 1이 됐다. 이 서버는 하루 로그의 40%가 audit 기록이다. 같은 내용을 auditd가 따로 저장하고 있어서 [journald 쪽은 꺼도 된다](/infra/2026/12/12/journald-4gb-cap-retention.html). 잃는 것이 가장 적은 방법이다.

**2. 메모리에만 저장한다.**

```ini
# /etc/systemd/journald.conf.d/volatile.conf
[Journal]
Storage=volatile
```

시험에서 디스크 쓰기가 0이 됐다. 대신 재부팅하면 journal이 사라져서 `journalctl -b -1`로 지난 부팅을 볼 수 없다. 서버가 갑자기 꺼진 원인을 찾을 때 가장 필요한 기록이다. rsyslog가 같이 돌고 있으면 텍스트 로그는 남는다.

**3. 그냥 둔다.** SSD를 쓰고 하루 몇 GB 수준이면 이것도 답이다.

이 서버는 아직 아무것도 바꾸지 않았다. 바꾼다면 1번이다. 지난 부팅 기록은 이 블로그 글을 쓰면서도 여러 번 필요했다.

## 확인 순서

1. `/sys/block/(디스크)/stat`의 7번째 값에 512를 곱해 부팅 후 쓴 양을 본다. 켜 둔 날수로 나눈다.
2. ext4라면 `lifetime_write_kbytes`로 설치 후 평균과 비교한다.
3. `system.slice/*/io.stat`의 `wbytes`로 누가 썼는지 줄을 세운다.
4. journald가 위에 있으면 `journalctl --since -24h | wc -lc`로 하루 로그 양과 비교한다.
5. SMART의 총 쓰기량은 단위부터 확인한다. 큰 파일을 하나 쓰고 값이 얼마나 늘었는지 보면 된다.
6. 하루 쓰는 양과 보증 쓰기량으로 몇 년인지 계산한 뒤에 줄일지 정한다.
