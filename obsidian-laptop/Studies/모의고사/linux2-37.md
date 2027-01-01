# Day 37 · journalctl, logrotate, dmesg

## journalctl

| 명령 | 뜻 |
|---|---|
| journalctl | 전체 로그 |
| -u sshd | 서비스별 |
| -f | 실시간 |
| -b / -b -1 | 이번 부팅 / 이전 부팅 |
| -k | 커널 메시지 |
| -p err | err 이상 |
| -n 50 | 최근 50줄 |
| --since "1 hour ago" | 시간 지정 |
| -r | 최신이 위로 |
| --disk-usage | 차지한 용량 |

- 데몬은 systemd-journald, 설정은 /etc/systemd/journald.conf.
- 기본은 /run/log/journal (재부팅하면 사라짐). /var/log/journal 디렉토리가 있으면 계속 저장된다.

## logrotate

| 설정 | 뜻 |
|---|---|
| weekly, daily, monthly | 주기 |
| rotate 4 | 4개까지 보관 |
| create | 새 로그 파일 생성 |
| compress | 압축 |
| size 100M | 크기로 교체 |
| missingok | 파일이 없어도 오류 아님 |
| notifempty | 비어 있으면 교체 안 함 |
| postrotate ~ endscript | 교체 후 실행할 명령 |

- 전체 설정 /etc/logrotate.conf, 프로그램별 /etc/logrotate.d/

## 그 밖

| 명령 | 뜻 |
|---|---|
| dmesg | 커널 링 버퍼 (부팅 때 장치 인식) |
| last reboot | 재부팅 기록 |
| logger "글" | 로그에 한 줄 남기기 |

## 기출 스타일 5문제

1. 특정 서비스의 systemd 로그만 보는 명령은?
   ① journalctl -k sshd ② journalctl -b sshd ③ journalctl -u sshd ④ journalctl -p sshd
2. 로그 파일을 주기적으로 나누고 압축하고 지우는 도구는?
   ① anacron ② logrotate ③ rsyslogd ④ logger
3. logrotate 설정의 rotate 4 는 무슨 뜻인가?
   ① 4번 압축한다 ② 4MB 마다 교체한다 ③ 이전 로그를 4개까지 보관한다 ④ 4일마다 교체한다
4. 부팅할 때 커널이 하드웨어를 인식한 메시지를 보는 명령은?
   ① logger ② lastlog ③ dmesg ④ uptime
5. journald 로그를 재부팅 후에도 남게 하려면?
   ① rsyslog 를 끈다 ② journalctl -r 로 실행한다 ③ /tmp 에 저장한다 ④ /var/log/journal 디렉토리에 저장되게 한다

---

정답: 1 ③ 2 ② 3 ③ 4 ③ 5 ④

1. u 는 unit, k 는 커널, p 는 수준, b 는 부팅.
2. 설정은 /etc/logrotate.conf 와 /etc/logrotate.d.
3. 주기는 daily, weekly 등으로 따로 정한다.
4. 커널 링 버퍼의 내용을 출력한다. journalctl -k 도 비슷하다.
5. /run 은 메모리라 재부팅하면 사라진다.
