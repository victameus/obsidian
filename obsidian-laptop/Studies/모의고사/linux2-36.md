# Day 36 · 로그와 rsyslog

![rsyslog 규칙 한 줄](img/l36.svg)

![로그 수준: 적은 수준과 그보다 심각한 것이 모두 남는다](img/m36.svg)

## 로그 파일

| 파일 | 내용 | 보는 명령 |
|---|---|---|
| /var/log/messages | 시스템 전반 (우분투는 syslog) | tail, less |
| /var/log/secure | 인증, sudo, ssh (우분투는 auth.log) | tail |
| /var/log/maillog | 메일 | |
| /var/log/cron | cron 실행 기록 | |
| /var/log/boot.log | 부팅 때 서비스 시작 | |
| /var/log/dmesg | 커널 장치 인식 | dmesg |
| /var/log/wtmp | 로그인 성공, 재부팅 | last |
| /var/log/btmp | 로그인 실패 | lastb |
| /var/log/lastlog | 계정별 마지막 로그인 | lastlog |
| /run/utmp | 현재 접속자 | who, w |

- wtmp, btmp, lastlog, utmp 는 바이너리라 cat 으로 읽을 수 없다.

## /etc/rsyslog.conf

`기능.수준  대상`

| 수준 (높은 순) | 뜻 |
|---|---|
| emerg | 시스템 사용 불가 |
| alert, crit | 즉시 조치, 심각 |
| err | 오류 |
| warning, notice | 경고, 알림 |
| info, debug | 정보, 디버그 |
| none | 기록 안 함 |

| 예 | 뜻 |
|---|---|
| mail.* /var/log/maillog | 메일 기록 전부 |
| authpriv.* /var/log/secure | 인증 기록 |
| cron.err /var/log/cron | err 이상 |
| cron.=err | 정확히 err 만 |
| *.emerg :omusrmsg:* | 모든 접속자에게 |
| *.info @192.168.0.1 | 원격 서버로 (UDP), @@ 는 TCP |

## 풀어서 이해하기

- 규칙은 `기능.수준 대상` 한 줄이 전부다. 수준은 적은 것 **이상으로 심각한 것**을 모두 포함한다.
- `mail.none` 은 그 기능을 제외한다는 뜻이다. messages 규칙에 mail.none, authpriv.none 이 붙어 있는 이유는 따로 저장하기 때문이다.
- 침입 흔적은 세 곳을 본다. 성공 기록 last, 실패 기록 lastb, 인증 과정 /var/log/secure.
- 로그가 해커 손에 지워질 수 있어 중요한 서버는 @@ 로 다른 서버에도 보낸다.

## 기능(facility) 목록

| 이름 | 내용 |
|---|---|
| auth, authpriv | 인증 (공개, 비공개) |
| cron | 예약 작업 |
| daemon | 그 밖의 데몬 |
| kern | 커널 |
| lpr | 인쇄 |
| mail | 메일 |
| syslog | 로그 데몬 자신 |
| user | 사용자 프로그램 |
| local0 ~ local7 | 관리자가 자유롭게 사용 |

## 규칙 해석 연습

| 규칙 | 해석 |
|---|---|
| mail.err /var/log/mail.err | 메일의 err, crit, alert, emerg |
| *.=debug /var/log/debug | 모든 기능의 debug 만 |
| kern.* /dev/console | 커널 메시지 전부를 콘솔로 |
| *.info;mail.none /var/log/messages | 메일을 뺀 모든 기능의 info 이상 |
| auth.!warning /var/log/a | warning 이상을 뺀 것 |
| local7.* -/var/log/boot.log | 앞의 - 는 바로 쓰지 않고 모아서 씀 |

## 원격 로그 서버 만들기

받는 쪽 rsyslog.conf 에서 `module(load="imtcp")` 와 `input(type="imtcp" port="514")` 를 켜고 방화벽에서 514/tcp 를 연다. 보내는 쪽은 `*.* @@서버주소:514` 한 줄이면 된다.

## 침입 흔적 찾기

- 실패가 많은 IP: `lastb` 결과의 셋째 칸을 sort, uniq -c 로 센다.
- ssh 로그인 성공: /var/log/secure 에서 `Accepted` 를 찾는다.
- sudo 사용: /var/log/secure 에서 `COMMAND=` 를 찾는다.
- 새벽 시간 로그인: `last -F` 로 정확한 시각을 본다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 실제 레드햇 계열의 기본 규칙. messages 에는 mail, authpriv, cron 이 빠진다

```
$ grep -vE '^#|^$' /etc/rsyslog.conf | grep -E '^(\*|mail|auth|cron|uucp|local)'
*.info;mail.none;authpriv.none;cron.none action(type="omfile" file="/var/log/messages")
authpriv.* action(type="omfile" file="/var/log/secure")
mail.* action(type="omfile" file="/var/log/maillog" sync="on")
cron.* action(type="omfile" file="/var/log/cron")
*.emerg action(type="omusrmsg" users="*")
uucp,news.crit action(type="omfile" file="/var/log/spooler")
local7.* action(type="omfile" file="/var/log/boot.log")
```

**2.** 버전 확인

```
$ rsyslogd -v | head -1 | cut -c1-40
rsyslogd  8.2604.0-4.el9_9.1 (aka 2026.0
```

**3.** 설정 문법 검사

```
$ rsyslogd -N1 2>&1 | tail -1 | cut -c1-70
rsyslogd: End of config validation run. Bye.
```

**4.** 로그 디렉토리

```
$ ls /var/log | head -12 | paste -sd' '
README btmp dnf.librepo.log dnf.log dnf.rpm.log hawkey.log httpd lastlog maillog messages pr
```

**5.** wtmp 와 btmp 는 글자 파일이 아니다

```
$ file /var/log/wtmp /var/log/btmp /var/log/lastlog
/var/log/wtmp:    empty
/var/log/btmp:    empty
/var/log/lastlog: data
```

**6.** 한 번도 로그인하지 않은 계정은 이렇게 나온다

```
$ useradd kim; lastlog -u kim
Username         Port     From                                       Latest
kim                                                                 **Never logged in**
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 로그인 실패 기록 보기
2. 로그인과 재부팅 기록 보기
3. 계정별 마지막 로그인 보기
4. ssh 인증 기록 파일 (레드햇)
5. ssh 인증 기록 파일 (우분투)

<details><summary>답 보기</summary>

1. `lastb`
2. `last`
3. `lastlog`
4. `/var/log/secure`
5. `/var/log/auth.log`

</details>

6. 시스템 전반 기록 파일 (레드햇)
7. 메일 기록 파일
8. 로그 규칙을 정하는 파일
9. 예약 작업 실행 기록 파일

<details><summary>답 보기</summary>

6. `/var/log/messages`
7. `/var/log/maillog`
8. `/etc/rsyslog.conf`
9. `/var/log/cron`

</details>

## 기출 스타일 10문제

1. rsyslog 에서 cron.err 로 적으면 기록되는 것은?
   ① 모든 수준 ② err 와 그보다 심각한 수준 모두 ③ err 만 ④ err 보다 낮은 수준만
2. 로그인 성공과 재부팅 기록이 저장되는 바이너리 파일은?
   ① /var/log/btmp ② /var/log/secure ③ /var/log/messages ④ /var/log/wtmp
3. 레드햇 계열에서 ssh 로그인과 sudo 사용이 기록되는 텍스트 로그는?
   ① /var/log/messages ② /var/log/secure ③ /var/log/dmesg ④ /var/log/lastlog
4. 다음 중 가장 심각한 로그 수준은?
   ① debug ② emerg ③ err ④ crit
5. rsyslog 에서 로그를 TCP 로 원격 서버에 보내는 표기는?
   ① &192.168.0.1 ② >192.168.0.1 ③ @192.168.0.1 ④ @@192.168.0.1
6. rsyslog 규칙 *.info;mail.none 의 뜻은?
   ① 메일의 info 만 ② 메일을 제외한 모든 기능의 info 이상 ③ 모든 기능의 info 만 ④ 아무것도 기록하지 않음
7. 관리자가 원하는 용도로 쓰도록 비워 둔 rsyslog 기능은?
   ① user ② daemon ③ syslog ④ local0 ~ local7
8. ssh 로그인에 성공한 기록을 찾을 때 검색할 단어는?
   ① Denied ② COMMAND ③ Accepted ④ Failed
9. 로그를 TCP 로 받는 서버에서 기본으로 여는 포트는?
   ① 443 ② 514 ③ 161 ④ 22
10. rsyslog 설정 파일의 문법을 검사하는 명령은?
   ① logrotate -d ② journalctl --verify ③ rsyslogd -v ④ rsyslogd -N1

## 외부 자료

- [rsyslog 공식 문서](https://www.rsyslog.com/doc/index.html)
- [위키백과: 시스로그](https://ko.wikipedia.org/wiki/%EC%8B%9C%EC%8A%A4%EB%A1%9C%EA%B7%B8)
- [rsyslogd 설명서](https://man7.org/linux/man-pages/man8/rsyslogd.8.html)
- [last 설명서](https://man7.org/linux/man-pages/man1/last.1.html)
- [lastlog 설명서](https://man7.org/linux/man-pages/man8/lastlog.8.html)
- [syslog 설명서](https://man7.org/linux/man-pages/man3/syslog.3.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EB%A1%9C%EA%B7%B8%EC%99%80%20rsyslog)

---

정답: 1 ② 2 ④ 3 ② 4 ② 5 ④ 6 ② 7 ④ 8 ③ 9 ② 10 ④

1. 정확히 err 만 남기려면 .= 을 쓴다.
2. last 명령으로 본다. btmp 는 실패 기록.
3. 우분투는 /var/log/auth.log.
4. emerg, alert, crit, err, warning, notice, info, debug 순.
5. @ 하나는 UDP 다.
6. none 은 그 기능을 빼라는 뜻이다.
7. 프로그램 설정에서 local3 같은 값을 지정해 따로 모은다.
8. Failed password 는 실패 기록이다.
9. syslog 표준 포트다.
10. 서비스를 재시작하기 전에 확인한다.
