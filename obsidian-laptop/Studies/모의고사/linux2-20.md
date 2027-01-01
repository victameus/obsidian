# Day 20 · at, batch, anacron, 타이머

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

## 기출 스타일 5문제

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

---

정답: 1 ① 2 ① 3 ② 4 ④ 5 ①

1. cron 은 반복, at 은 1회.
2. at -l 도 같다.
3. batch 는 시각 대신 부하를 기준으로 한다.
4. 하루 단위 주기로 관리하고 설정은 /etc/anacrontab.
5. at -d 3 도 같다.
