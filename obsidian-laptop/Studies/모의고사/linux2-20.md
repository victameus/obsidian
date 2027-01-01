# Day 20 · at, batch, anacron, 타이머

![언제 무엇을 쓰나](img/l20.svg)

![꺼져 있던 컴퓨터에서 작업이 어떻게 되나](img/m20.svg)

## at

| 명령 | 뜻 |
|---|---|
| at 14:00 | 오늘 14시에 한 번 (지났으면 내일) |
| at now + 2 hours | 2시간 뒤 |
| at 10am tomorrow | 내일 10시 |
| at -f a.sh 23:00 | 파일의 명령 실행 |
| atq 또는 at -l | 예약 목록 |
| atrm 3 또는 at -d 3 | 3번 예약 삭제 |
| batch | 부하가 낮을 때 실행 |

- 입력은 Ctrl+D 로 끝낸다. 데몬은 atd.
- 접근 제어: /etc/at.allow, /etc/at.deny.

## 비교

| 도구 | 용도 |
|---|---|
| cron | 반복 실행. 그 시각에 꺼져 있으면 건너뜀 |
| anacron | 꺼져 있어 놓친 작업을 나중에 실행 (하루 단위) |
| at | 한 번만 실행 |
| batch | 시스템이 한가할 때 한 번 |
| systemd timer | 서비스와 짝을 이루는 .timer 유닛 |

- anacron 설정은 /etc/anacrontab: 주기(일), 지연(분), 이름, 명령.
- 타이머 목록: `systemctl list-timers`

## 풀어서 이해하기

- at 은 지금 작업 디렉토리와 환경변수를 기억했다가 그대로 실행한다. cron 과 다른 점이다.
- at 은 atd 데몬이 돌고 있어야 예약이 실행된다. `systemctl status atd` 로 확인한다.
- 서버는 cron, 밤에 끄는 컴퓨터는 anacron 이 맞다. 최근 레드햇은 cron.daily 를 anacron 이 실행한다.
- systemd 타이머는 로그가 journalctl 에 남고 놓친 작업도 `Persistent=true` 로 실행할 수 있다.

## 시각 표현 모음

| 표현 | 뜻 |
|---|---|
| at 4pm | 오늘 또는 내일 16시 |
| at 4pm + 3 days | 3일 뒤 16시 |
| at noon, midnight, teatime | 12시, 0시, 16시 |
| at 09:00 2027-03-13 | 날짜 지정 |
| at now + 30 minutes | 30분 뒤 |

## anacrontab 한 줄

`7  25  cron.weekly  nice run-parts /etc/cron.weekly`

| 칸 | 뜻 |
|---|---|
| 7 | 7일마다 |
| 25 | 켜진 뒤 25분 기다렸다가 |
| cron.weekly | 기록 파일 이름 (/var/spool/anacron) |
| 나머지 | 실행할 명령 |

마지막으로 실행한 날짜를 파일에 적어 두고, 주기가 지났으면 실행한다. 그래서 꺼져 있어도 놓치지 않는다.

## systemd 타이머 만들기

```
[Timer]
OnCalendar=Mon..Fri 09:30
Persistent=true

[Install]
WantedBy=timers.target
```

backup.timer 라는 이름이면 backup.service 를 실행한다. `systemctl enable --now backup.timer` 로 켜고, `systemd-analyze calendar "Mon..Fri 09:30"` 으로 다음 실행 시각을 확인한다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 23시 30분에 한 번 실행되도록 예약

```
$ echo 'tar czf /backup/h.tgz /home' | at 23:30 2>/dev/null
```

**2.** 이틀 뒤 예약

```
$ echo 'echo hi' | at now + 2 days 2>/dev/null
```

**3.** 번호와 시각, 소유자가 보인다

```
$ atq | sort | awk '{print $1, $5, $7, $8}'
1 23:30:00 a root
2 16:25:00 a root
```

**4.** 예약 내용의 끝부분을 본다

```
$ at -c 1 | tail -2

marcinDELIMITER5ecb4116
```

**5.** 1번을 지우면 하나만 남는다

```
$ atrm 1; atq | wc -l
1
```

**6.** 주기(일), 지연(분), 이름, 명령 순서다

```
$ grep -v '^#' /etc/anacrontab

SHELL=/bin/sh
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root
RANDOM_DELAY=45
START_HOURS_RANGE=3-22

1       5       cron.daily              nice run-parts /etc/cron.daily
7       25      cron.weekly             nice run-parts /etc/cron.weekly
@monthly 45     cron.monthly            nice run-parts /etc/cron.monthly
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 오늘 밤 11시 반에 한 번 실행 예약하기
2. 두 시간 뒤에 한 번 실행 예약하기
3. 스크립트 파일의 내용을 예약하기
4. 예약 목록 보기
5. 3번 예약 지우기

<details><summary>답 보기</summary>

1. `at 23:30`
2. `at now + 2 hours`
3. `at -f a.sh 23:00`
4. `atq`
5. `atrm 3`

</details>

6. 한가할 때 실행하기
7. systemd 타이머 목록 보기

<details><summary>답 보기</summary>

6. `batch`
7. `systemctl list-timers`

</details>

## 기출 스타일 10문제

1. 지정한 시각에 한 번만 명령을 실행하는 도구는?
   ① at ② nohup ③ cron ④ anacron
2. at 으로 예약한 작업 목록을 보는 명령은?
   ① atq ② jobs ③ atd ④ atrm
3. 시스템 부하가 낮아졌을 때 작업을 실행하는 명령은?
   ① at now ② batch ③ nice ④ anacron
4. 컴퓨터가 꺼져 있어 놓친 정기 작업을 켜진 뒤 실행해 주는 것은?
   ① batch ② atd ③ crond 만으로 가능 ④ anacron
5. 예약 번호 3번인 at 작업을 삭제하는 명령은?
   ① atrm 3 ② kill 3 ③ atq 3 ④ at -l 3
6. anacrontab 의 첫 번째 칸이 뜻하는 것은?
   ① 실행 주기(일) ② 실행 시각(시) ③ 사용자 이름 ④ 지연 시간(분)
7. systemd 타이머에서 놓친 작업을 켜진 뒤 실행하게 하는 설정은?
   ① Persistent=true ② OnBootSec=0 ③ WantedBy=timers.target ④ Restart=always
8. at now + 30 minutes 의 뜻은?
   ① 30분마다 실행 ② 30분 동안 실행 ③ 매시 30분에 실행 ④ 지금부터 30분 뒤 한 번 실행
9. 예약된 at 작업의 내용을 확인하는 명령은?
   ① at -c 번호 ② atrm 번호 ③ at -f 번호 ④ atq 번호
10. backup.timer 가 기본으로 실행하는 유닛은?
   ① backup.service ② timer.target ③ cron.service ④ backup.socket

## 외부 자료

- [at 설명서](https://linux.die.net/man/1/at)
- [anacron 설명서](https://man7.org/linux/man-pages/man8/anacron.8.html)
- [anacrontab 설명서](https://man7.org/linux/man-pages/man5/anacrontab.5.html)
- [systemd.timer 설명서](https://man7.org/linux/man-pages/man5/systemd.timer.5.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20at%2C%20batch%2C%20anacron%2C%20%ED%83%80%EC%9D%B4%EB%A8%B8)

---

정답: 1 ① 2 ① 3 ② 4 ④ 5 ① 6 ① 7 ① 8 ④ 9 ① 10 ①

1. cron 은 반복, at 은 1회.
2. at -l 도 같다.
3. batch 는 시각 대신 부하를 기준으로 한다.
4. 하루 단위 주기로 관리하고 설정은 /etc/anacrontab.
5. at -d 3 도 같다.
6. 두 번째 칸이 지연(분)이다.
7. anacron 과 비슷한 효과다.
8. at 은 항상 한 번이다.
9. 환경변수와 함께 실행할 명령이 출력된다.
10. 이름이 같은 서비스를 찾는다.
