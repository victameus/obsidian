# Day 37 · journalctl, logrotate, dmesg

![로그가 지나가는 길](img/l37.svg)

![weekly, rotate 3 일 때 4주 뒤의 파일](img/m37.svg)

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

## 풀어서 이해하기

- journald 는 구조화된 로그라서 서비스, 시간, 수준으로 바로 걸러 볼 수 있다. 글자 파일을 grep 하는 것보다 정확하다.
- logrotate 는 스스로 도는 데몬이 아니라 cron 이나 타이머가 하루 한 번 불러 주는 프로그램이다.
- 로그 파일을 그냥 지우면 프로그램이 계속 옛 파일에 쓴다. 그래서 postrotate 에서 서비스에 reload 를 보낸다.
- `rotate 4` 와 `weekly` 를 함께 쓰면 약 한 달 치가 남는다.

## logrotate 가 하는 일을 따라가기

weekly, rotate 3, compress, delaycompress 일 때 app.log 의 변화:

| 주 | 파일 |
|---|---|
| 1주 | app.log |
| 2주 | app.log, app.log.1 |
| 3주 | app.log, app.log.1, app.log.2.gz |
| 4주 | app.log, app.log.1, app.log.2.gz, app.log.3.gz |
| 5주 | 가장 오래된 것이 지워지고 다시 3개 |

delaycompress 는 바로 전 것은 압축하지 않는다. 프로그램이 아직 그 파일에 쓰고 있을 수 있기 때문이다.

## 두 가지 교체 방식

| 설정 | 동작 | 쓰는 때 |
|---|---|---|
| create + postrotate reload | 이름을 바꾸고 새 파일을 만든 뒤 프로그램에 알림 | 대부분 |
| copytruncate | 복사한 뒤 원본을 비움 | 알림을 못 받는 프로그램. 그 순간의 기록이 조금 빠질 수 있음 |

시험 실행은 `logrotate -d 설정`, 강제 실행은 `-f`. 마지막 실행 날짜는 /var/lib/logrotate/logrotate.status 에 남는다.

## journalctl 조합

| 상황 | 명령 |
|---|---|
| 어제 오후 sshd 오류 | journalctl -u sshd -p err --since yesterday --until today |
| 특정 프로세스 | journalctl _PID=1234 |
| 특정 사용자 | journalctl _UID=1000 |
| 부팅 목록 | journalctl --list-boots |
| 200MB 만 남기기 | journalctl --vacuum-size=200M |
| JSON 으로 | journalctl -o json-pretty |

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 전체 기본값. 매주, 4개 보관, 날짜를 이름에 붙인다

```
$ grep -vE '^#|^$' /etc/logrotate.conf
weekly
rotate 4
create
dateext
include /etc/logrotate.d
```

**2.** httpd 전용 설정. 교체 후 서비스에 다시 읽으라고 알린다

```
$ cat /etc/logrotate.d/httpd
# Note that logs are not compressed unless "compress" is configured,
# which can be done either here or globally in /etc/logrotate.conf.
/var/log/httpd/*log {
    missingok
    notifempty
    sharedscripts
    delaycompress
    postrotate
        /bin/systemctl reload httpd.service > /dev/null 2>/dev/null || true
    endscript
}
```

**3.** 세 번 돌리면 이전 로그가 .1, .2 로 밀린다

```
$ mkdir lg; for i in 1 2 3; do echo "line $i" > lg/app.log; printf "$PWD/lg/app.log {\n rotate 2\n create\n}\n" > lg.conf; chmod 644 lg.conf; logrotate -f -s lg.st lg.conf; ls lg | paste -sd' '; done
app.log app.log.1
app.log app.log.1 app.log.2
app.log app.log.1 app.log.2
```

**4.** 가장 최근에 밀린 내용이 .1 에 있다

```
$ cat lg/app.log.1
line 3
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. sshd 서비스 로그만 보기
2. 새 로그를 실시간으로 보기
3. 이전 부팅의 로그 보기
4. 커널 메시지만 보기
5. 오류 이상만 보기

<details><summary>답 보기</summary>

1. `journalctl -u sshd`
2. `journalctl -f`
3. `journalctl -b -1`
4. `journalctl -k`
5. `journalctl -p err`

</details>

6. 최근 50줄만 보기
7. 한 시간 전부터 보기
8. 로그가 차지한 용량 보기
9. 로그에 한 줄 직접 남기기

<details><summary>답 보기</summary>

6. `journalctl -n 50`
7. `journalctl --since "1 hour ago"`
8. `journalctl --disk-usage`
9. `logger "test"`

</details>

## 기출 스타일 10문제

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
6. logrotate 에서 바로 전 로그는 압축하지 않고 남겨 두는 설정은?
   ① delaycompress ② compress ③ nocompress ④ missingok
7. 새 파일을 만들지 않고 복사한 뒤 원본을 비우는 설정은?
   ① create ② sharedscripts ③ copytruncate ④ postrotate
8. 실제로 바꾸지 않고 logrotate 동작을 시험하는 옵션은?
   ① -f ② -s ③ -d ④ -v
9. 저널 로그를 200MB 까지만 남기고 지우는 명령은?
   ① journalctl -n 200M ② journalctl --vacuum-size=200M ③ logrotate size 200M ④ journalctl --disk-usage=200M
10. 지금까지의 부팅 목록을 보는 명령은?
   ① journalctl -b ② journalctl --list-boots ③ dmesg -T ④ last -x

## 외부 자료

- [journalctl 설명서](https://man7.org/linux/man-pages/man1/journalctl.1.html)
- [logrotate 설명서](https://man7.org/linux/man-pages/man8/logrotate.8.html)
- [logger 설명서](https://man7.org/linux/man-pages/man1/logger.1.html)
- [dmesg 설명서](https://man7.org/linux/man-pages/man1/dmesg.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20journalctl%2C%20logrotate%2C%20dmesg)

---

정답: 1 ③ 2 ② 3 ③ 4 ③ 5 ④ 6 ① 7 ③ 8 ③ 9 ② 10 ②

1. u 는 unit, k 는 커널, p 는 수준, b 는 부팅.
2. 설정은 /etc/logrotate.conf 와 /etc/logrotate.d.
3. 주기는 daily, weekly 등으로 따로 정한다.
4. 커널 링 버퍼의 내용을 출력한다. journalctl -k 도 비슷하다.
5. /run 은 메모리라 재부팅하면 사라진다.
6. compress 와 함께 쓴다.
7. 다시 읽으라는 신호를 받지 못하는 프로그램에 쓴다.
8. debug. -f 는 강제로 실행한다.
9. 시간 기준은 --vacuum-time.
10. 번호를 -b 뒤에 적어 그 부팅의 로그만 볼 수 있다.
