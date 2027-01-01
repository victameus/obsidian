# Day 36 · 로그와 rsyslog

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

## 기출 스타일 5문제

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

---

정답: 1 ② 2 ④ 3 ② 4 ② 5 ④

1. 정확히 err 만 남기려면 .= 을 쓴다.
2. last 명령으로 본다. btmp 는 실패 기록.
3. 우분투는 /var/log/auth.log.
4. emerg, alert, crit, err, warning, notice, info, debug 순.
5. @ 하나는 UDP 다.
