---
comments: true
layout: post
title: journalctl로 3주 전 로그를 찾았더니 없었다 — journald 4GB 상한과 로그를 채운 범인
date: 2026-12-12 09:00:00 +0900
category: infra
---

11월 22일에 HDMI 신호 문제 글을 보강할 때는 `journalctl`로 10월 23일 부팅 기록까지 거슬러 올라갈 수 있었다. 열흘 뒤 같은 기록을 다시 찾아보니 없었다. 가장 오래된 로그가 11월 15일이었다. 열흘 사이에 3주 치 로그가 지워진 셈이다.

```
$ journalctl --list-boots
-1 ... Sun 2026-11-15 10:35:25 KST—...
 0 ... Sat 2026-11-21 00:31:12 KST—...
```

지운 사람은 없다. journald가 정해진 용량을 넘자 오래된 파일부터 스스로 지운 것이다. 그 용량이 얼마인지, 무엇이 그 용량을 채웠는지 세어 봤다.

## 지금 얼마나 쓰고 있나

```
$ journalctl --disk-usage
Archived and active journals take up 4.0G in the file system.
```

journald는 시작할 때 자기 상태를 한 줄 남긴다. 마지막 부팅 때 기록이 이랬다.

```
systemd-journald[242]: System Journal (/var/log/journal/(machine-id)) is 4.0G, max 4.0G, 0B free.
```

이미 상한 4.0G에 꽉 차 있고 남은 자리가 0이다. 이 상태에서는 새 로그가 들어올 때마다 가장 오래된 파일이 지워진다.

## 4GB는 어디서 나왔나

`/etc/systemd/journald.conf`에는 `[Journal]` 한 줄뿐이고 나머지는 모두 주석이다. 즉 전부 기본값이다.

```
$ systemd-analyze cat-config systemd/journald.conf | grep -E '^#(SystemMaxUse|SystemKeepFree|MaxRetentionSec|MaxFileSec)'
#SystemMaxUse=
#SystemKeepFree=
#MaxRetentionSec=
#MaxFileSec=1month
```

`SystemMaxUse`를 비워 두면 기본값은 **로그가 있는 파일시스템 크기의 10%, 단 최대 4G**다. 이 서버 디스크는 468G라 10%면 46.8G지만, 상한에 걸려 4G가 된다. 디스크가 아무리 커도 기본값으로는 4G를 넘지 않는다.

또 하나 중요한 점은 `MaxRetentionSec`가 비어 있다는 것이다. **보존 기간이 날짜가 아니라 용량으로 정해진다.** "로그는 한 달 치 남는다" 같은 보장이 없다. 로그가 많이 쌓이면 며칠 만에 밀려난다.

## 하루에 얼마나 쌓이나

journal 파일은 일정 크기가 차면 새 파일로 넘어간다. 파일의 마지막 수정 날짜별로 크기를 더하면 그날 얼마나 썼는지 대략 나온다.

```bash
J=$(ls -d /var/log/journal/*/ | head -1)
ls -l --time-style=+%F "$J" | awk 'NR>1 && $7 ~ /^system/ {s[$6]+=$5} END{for(d in s) printf "%s %d MB\n", d, s[d]/1048576}' | sort
```

| 날짜 | 쓴 양 |
|---|---|
| 11-18 ~ 11-21 | 하루 약 310MB |
| 11-22 | 480MB |
| 11-23 | 640MB |
| 11-24 | 560MB |
| 11-25 | 240MB |
| 11-27 ~ 12-01 | 하루 약 80MB |

하루 80MB면 4G에 50일 치가 들어가지만, 하루 600MB면 일주일 치밖에 안 된다. 11월 하순 며칠 동안 평소의 6~8배가 쌓이면서 10월 로그가 한꺼번에 밀려난 것이다.

## 누가 채웠나

`journalctl -o json`으로 뽑으면 줄마다 어떤 프로그램이 남겼는지(`SYSLOG_IDENTIFIER`)가 붙어 있다. 하루 치를 프로그램별로 셌다.

```bash
journalctl --since "2026-11-22 00:00" --until "2026-11-22 23:59:59" \
  -o json --output-fields=SYSLOG_IDENTIFIER,_COMM | python3 -c '
import sys, json, collections
c = collections.Counter()
for line in sys.stdin:
    e = json.loads(line)
    c[e.get("SYSLOG_IDENTIFIER") or e.get("_COMM") or "?"] += 1
print(sum(c.values()))
for k, v in c.most_common(5): print(v, k)'
```

| 프로그램 | 11-19 | 11-22 | 12-01 (최근 24시간) |
|---|---|---|---|
| sshd | 160,286줄 | 267,268줄 | 29,965줄 |
| audit | 114,003줄 | 180,526줄 | 25,955줄 |
| 그 밖의 전부 | 약 1만 줄 | 약 7천 줄 | 약 5,600줄 |
| **합계** | 284,580줄 | 454,526줄 | 61,535줄 |

11월 22일 로그의 98%가 `sshd`와 `audit` 두 개였다. 내용을 보면 외부에서 들어오는 SSH 로그인 시도다. 대부분 이 서버에 없는 계정 이름을 차례로 넣어 보는 자동화된 시도다.

```
Invalid user (계정 이름) from (IP) port (번호)
Disconnected from invalid user (계정 이름) (IP) port (번호) [preauth]
```

로그인 시도 한 번에 sshd가 대여섯 줄을 남긴다. 여기에 `audit`가 같은 시도를 `USER_LOGIN ... res=failed` 같은 감사 기록으로 한 번 더 남긴다. 최근 한 시간 치 audit 1,051줄 중 836줄이 `res=failed`였다.

더 이상한 건 이 서버에 `auditd`가 이미 돌고 있다는 점이었다.

```
$ systemctl is-active auditd systemd-journald-audit.socket
active
active

$ grep -E '^(log_file|max_log_file|num_logs)' /etc/audit/auditd.conf
log_file = /var/log/audit/audit.log
max_log_file = 8
num_logs = 5
```

auditd는 감사 기록을 자기 파일(`/var/log/audit/audit.log`)에 8MB씩 5개까지 돌려 가며 남긴다. 그런데 journald도 `systemd-journald-audit.socket`을 통해 같은 커널 감사 메시지를 받아 journal에 저장한다. 같은 로그인 시도가 sshd 로그로 한 번, auditd 파일에 한 번, journal의 audit 줄로 또 한 번, 모두 세 번 기록되고 있었다.

시도가 많았던 11월 하순에 로그가 6~8배로 불었고, 그 바람에 10월 로그가 밀려났다. 시도가 줄어든 지금은 하루 80MB 정도다.

## 선택지

용량 문제를 푸는 방법은 세 가지가 있다.

**1. 상한을 올린다.** 디스크가 넉넉하면 가장 간단하다.

```ini
# /etc/systemd/journald.conf.d/size.conf
[Journal]
SystemMaxUse=8G
```

`systemctl restart systemd-journald`로 적용한다. 다만 공격이 몰리는 날엔 8G도 2주 만에 찰 수 있으니 근본 해결은 아니다.

**2. 중복 기록을 끈다.** auditd가 이미 자기 파일에 남기고 있으니, journald는 audit 메시지를 받지 않게 해도 기록이 사라지지는 않는다.

```bash
systemctl mask --now systemd-journald-audit.socket
systemctl restart systemd-journald
```

11월 22일 기준으로 로그 줄 수가 40% 가까이 줄어든다. 대신 AppArmor 거부 같은 감사 기록을 이제 `journalctl`이 아니라 `/var/log/audit/audit.log`(또는 `ausearch`)에서 봐야 한다. auditd가 없는 서버라면 이걸 끄는 순간 감사 기록이 아예 없어지니 따로 판단해야 한다.

**3. 오래 남겨야 할 것은 journal에 맡기지 않는다.** 이번에 사라진 것 중 아쉬운 건 HDMI 신호 문제 기록이었다. 몇 주에 걸쳐 비교해야 하는 기록은 감시 스크립트가 따로 작은 파일에 한 줄씩 남기게 하는 편이 낫다. journal은 "최근 상황을 자세히 보는 곳"으로 생각하는 게 맞다.

`journalctl --vacuum-time=2weeks` 같은 명령은 줄이는 쪽으로만 쓰인다. 오래 남기는 데는 소용이 없다.

## 확인 순서

1. `journalctl --disk-usage`와 `journalctl --list-boots`로 **지금 며칠 치가 남아 있는지** 본다.
2. journald 시작 줄의 `max ..., ... free`로 **상한에 닿았는지** 본다.
3. 파일 날짜별 크기로 **하루 쓰는 양**을 본다. 보존 기간은 상한을 하루 쓰는 양으로 나눈 값이다.
4. `-o json`으로 **어떤 프로그램이 채우는지** 센다.
5. 그다음에 상한을 올릴지, 중복을 끌지, 따로 남길지 정한다.

기본값 4G는 "언제나 충분한 양"이 아니다. 로그가 몰리는 일주일이면 그 이전 기록은 모두 사라진다.
