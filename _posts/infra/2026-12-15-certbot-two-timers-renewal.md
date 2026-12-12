---
comments: true
layout: post
title: certbot이 두 개 돌고 있었다 — 인증서 갱신은 성공했는데 nginx는 38분 동안 그걸 몰랐다
date: 2026-12-15 09:00:00 +0900
category: infra
---

이 서버에는 Let's Encrypt 인증서가 세 개 있다. 그중 두 개(A, C)가 2027년 1월 2일 0시 51분 무렵(한국 시간)에 만료될 예정이었다. certbot은 기본적으로 만료 30일 전부터 갱신하니, 12월 3일 0시 51분부터 갱신 대상이 된다. 그날 새벽에 자동 갱신이 제대로 되는지 지켜보기로 했다.

갱신은 둘 다 성공했다. 그런데 로그를 열어 보니 A는 snap으로 설치한 certbot이, C는 apt로 설치한 certbot이 갱신했다. 이 서버에는 certbot이 두 개 있었고, 그중 하나는 갱신하고 나서 nginx에 알리지 않았다.

## 타이머가 두 개

```
$ systemctl list-timers --all | grep -i certbot
... certbot.timer             certbot.service
... snap.certbot.renew.timer  snap.certbot.renew.service
```

| | apt 패키지 | snap |
|---|---|---|
| 실행 파일 | `/usr/bin/certbot` | `/snap/bin/certbot` |
| 버전 | 1.21.0 | 5.10.0 (글을 쓰는 사이 5.11.0으로 자동 업데이트) |
| 타이머 | 매일 0시·12시 + 최대 12시간 무작위 지연 | 하루 두 번, 시각은 snapd가 무작위로 정함 |

```
$ systemctl cat certbot.timer | grep -E '^(OnCalendar|RandomizedDelaySec)'
OnCalendar=*-*-* 00,12:00:00
RandomizedDelaySec=43200

$ systemctl cat snap.certbot.renew.service | grep ExecStart
ExecStart=/usr/bin/snap run --timer="00:00~24:00/2" certbot.renew
```

두 certbot은 같은 `/etc/letsencrypt` 폴더를 본다. 그러니 하루 서너 번, 서로 다른 버전의 certbot이 같은 인증서 세 개를 번갈아 검사하고 있었다. certbot 공식 설치 안내도 snap으로 설치하기 전에 apt 같은 OS 패키지로 깐 certbot을 먼저 지우라고 한다. 이 서버는 그 단계를 건너뛴 상태였다.

## 12월 3일 새벽에 일어난 일

`/var/log/letsencrypt/letsencrypt.log`와 `journalctl -u certbot.service -u snap.certbot.renew.service`를 시간순으로 맞춰 봤다.

| 시각 | 누가 | 무엇을 |
|---|---|---|
| 01:10:01 | snap | 시작. A는 "갱신 대상", 무작위로 440초 대기 |
| 01:17:27 | snap | A 갱신 시작 (`Authenticator nginx, Installer None`) |
| 01:17:45 | snap | A 새 인증서 저장. B·C는 "아직 대상 아님" |
| 01:50:39 | apt | 시작. A·B는 "아직", C는 "갱신 대상", 무작위로 261초 대기 |
| 01:55:03 | apt | C 갱신 시작 (`Authenticator nginx, Installer nginx`) |
| 01:55:20 | apt | C 새 인증서 저장, **nginx 다시 읽기** |

무작위 대기는 certbot이 사람 없이 돌 때 일부러 넣는 지연이다. 전 세계 서버가 같은 시각에 Let's Encrypt로 몰리지 않게 하려는 것이다.

```
INFO:certbot._internal.renewal:Non-interactive renewal: random delay of 440.27681913782976 seconds
```

## 같은 인증서를 두고 판단이 달랐다

C를 보고 snap은 01:17에 "아직"이라고 했고, apt는 33분 뒤에 "갱신"이라고 했다. 두 버전이 갱신 시점을 정하는 방식이 다르기 때문이다.

**apt 쪽(1.21.0)은 날짜만 본다.** 만료 30일 전이 지났으면 갱신한다. 12월 3일 0시 50분대가 지났으니 C는 대상이었다.

**snap 쪽(5.10.0)은 Let's Encrypt에 먼저 물어본다.** 로그에 인증서마다 `renewal-info` 요청이 찍혀 있었다.

```
GET /acme/renewal-info/(인증서 ID)
{
  "suggestedWindow": {
    "start": "2026-12-01T18:36:08Z",
    "end": "2026-12-03T13:46:58Z"
  }
}
```

인증 기관이 "이 기간 안에 갱신하라"는 창을 알려 주는 방식(ACME Renewal Info)이다. snap이 C를 검사한 시각은 12월 2일 16:17(UTC)로 이미 창 안이었다. 그런데도 "아직"이라고 했다. 창 안에서 시점을 무작위로 골라 그때가 오기 전까지는 미루는 것으로 보인다. 로그만으로는 그 시점이 언제였는지까지는 알 수 없다.

갱신이 실패한 건 아니다. 다만 두 certbot이 서로 다른 규칙으로 같은 인증서를 다루니, 어느 쪽이 언제 갱신할지 예측하기 어렵다.

## 진짜 문제: A는 갱신됐는데 nginx가 몰랐다

두 실행의 로그를 나란히 놓으면 차이가 보인다.

```
# snap — A
01:17:27 Plugins selected: Authenticator nginx, Installer None
01:17:30 Performing the following challenges:
01:17:39 Cleaning up challenges
01:17:45 Writing certificate to /etc/letsencrypt/archive/(이름)/cert16.pem.
01:17:46 Congratulations, all renewals succeeded

# apt — C
01:55:03 Plugins selected: Authenticator nginx, Installer nginx
01:55:05 Performing the following challenges:
01:55:14 Cleaning up challenges
01:55:20 Writing certificate to /etc/letsencrypt/archive/(이름)/cert16.pem.
01:55:20 Reloading nginx server after certificate renewal
01:55:21 Congratulations, all renewals succeeded
```

C에는 저장 바로 뒤에 `Reloading nginx server after certificate renewal`이 있는데, A에는 없다. 원인은 인증서별 갱신 설정 파일(`/etc/letsencrypt/renewal/(이름).conf`)에 있었다.

```
# A
authenticator = nginx

# C
authenticator = nginx
installer = nginx
```

`authenticator`는 "도메인 소유를 어떻게 증명할지"이고, `installer`는 "받은 인증서를 웹 서버에 어떻게 적용할지"다. A는 `installer` 줄이 없다. 그래서 certbot이 nginx를 소유 증명에만 쓰고, 새 인증서를 받은 뒤에는 nginx를 다시 읽히지 않는다.

소유 증명 과정에서도 nginx를 한 번 다시 읽히긴 한다. 하지만 그건 01:17:39 이전, 새 인증서 파일이 생기기 전이다. nginx는 이미 메모리에 올린 인증서를 계속 쓰기 때문에, 파일이 바뀐 것만으로는 새 인증서를 내보내지 않는다.

결국 01:17:45부터 01:55:20까지 약 38분 동안 A의 새 인증서는 디스크에만 있었다. nginx는 옛 인증서를 내보냈을 것이다. 옛 인증서도 아직 한 달 가까이 유효해서 접속자는 아무것도 느끼지 못했다. 그러다 apt 쪽이 C를 갱신하면서 nginx를 다시 읽혔고, 그때 A의 새 인증서도 같이 올라갔다. **우연히 두 번째 certbot이 뒤처리를 해 준 셈이다.**

지금 nginx가 실제로 무엇을 내보내는지는 이렇게 확인했다.

```bash
for n in $(ls /etc/letsencrypt/live | grep -v README); do
  d=$(openssl x509 -noout -ext subjectAltName -in /etc/letsencrypt/live/$n/cert.pem \
      | grep -oE 'DNS:[^,]+' | head -1 | cut -d: -f2)
  echo "== $n"
  echo -n "파일  "; openssl x509 -noout -enddate -in /etc/letsencrypt/live/$n/cert.pem
  echo -n "nginx "; echo | openssl s_client -connect 127.0.0.1:443 -servername "$d" 2>/dev/null \
      | openssl x509 -noout -enddate
done
```

| 인증서 | 파일 만료일 | nginx가 내보내는 만료일 |
|---|---|---|
| A | 2027-03-02 | 2027-03-02 |
| B | 2027-02-08 | 2027-02-08 |
| C | 2027-03-02 | A의 인증서가 나감 |

A는 지금 정상이다. 그런데 이 상태에서 누군가 "certbot이 두 개라 중복이네" 하고 apt 쪽을 지우면 어떻게 될까? 다음부터 A는 갱신될 때마다 파일만 바뀌고 nginx는 옛 인증서를 계속 쓴다. 다른 이유로 nginx가 재시작되지 않으면, 디스크에 멀쩡한 새 인증서를 두고도 만료일에 브라우저 경고가 뜬다. 중복을 정리하는 쪽이 오히려 장애를 만드는 구조다.

## C는 쓰지 않는 사이트의 인증서였다

C의 표에 "A의 인증서가 나감"이라고 적힌 이유가 있다. C를 쓰던 사이트는 11월에 HTTPS 설정을 주석 처리해 두었다. 그래서 C 이름으로 접속하면 nginx는 기본 서버의 인증서(A)를 내준다.

그런데도 C는 갱신에 성공했다. nginx 방식의 소유 증명은 해당 도메인용 server 블록이 없으면 임시 블록을 만들어 쓰기 때문이다. 로그에도 `Generated server block:`이 남아 있었다. 80번 포트로 그 도메인 요청이 이 서버에 들어오기만 하면, 쓰지 않는 사이트의 인증서도 60일마다 계속 갱신된다. 해는 없지만 필요도 없는 일이다.

## 정리한다면 이 순서로

서버 설정은 아직 그대로 두었다. 바꾼다면 순서가 중요하다.

**1. nginx 다시 읽기를 먼저 보장한다.** 두 certbot 모두 `/etc/letsencrypt/renewal-hooks/deploy/` 안의 스크립트를 갱신 성공 뒤에 실행한다. 여기에 스크립트를 하나 두면 인증서별 설정과 관계없이 적용된다.

```bash
cat > /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh <<'EOF'
#!/bin/sh
systemctl reload nginx
EOF
chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

A의 설정 파일에 `installer = nginx`를 넣는 방법도 있다. 다만 인증서를 새로 만들 때마다 같은 문제가 반복될 수 있어서 훅 쪽이 더 확실하다.

**2. 그다음에 certbot을 하나만 남긴다.** 계속 업데이트되는 snap 쪽을 남기는 게 맞다. apt 패키지를 지우면 `certbot.timer`도 같이 사라진다. `/usr/bin/certbot`도 없어지니, 공식 안내대로 snap 쪽을 연결해 둔다.

```bash
apt remove certbot python3-certbot-nginx
ln -s /snap/bin/certbot /usr/bin/certbot
certbot renew --dry-run
```

**3. 쓰지 않는 인증서는 지운다.** 어느 server 블록도 쓰지 않는다는 걸 확인한 뒤 `certbot delete --cert-name (이름)`으로 지운다.

1번 없이 2번부터 하면 앞에서 말한 장애가 그대로 생긴다.

## 확인 순서

1. `systemctl list-timers --all | grep -i certbot` — 타이머가 둘 이상인지 본다.
2. `which -a certbot`, `ls /snap/bin/certbot`, `dpkg -l certbot` — certbot이 몇 개 깔려 있는지 본다.
3. `grep -L '^installer' /etc/letsencrypt/renewal/*.conf` — 갱신 뒤 웹 서버에 적용하는 설정이 빠진 인증서를 찾는다.
4. `ls /etc/letsencrypt/renewal-hooks/deploy/` — 비어 있다면 3번에 걸린 인증서는 갱신돼도 적용되지 않는다.
5. 파일의 만료일과 `openssl s_client`로 본 실제 만료일을 비교한다. 다르면 지금 이 순간 옛 인증서가 나가고 있는 것이다.

"자동 갱신 성공" 메일이나 로그만 보고 끝내면 안 된다. 갱신은 파일을 바꾸는 일이고, 접속자가 받는 인증서는 nginx가 메모리에 올린 것이다. 둘이 같은지는 따로 확인해야 한다.
