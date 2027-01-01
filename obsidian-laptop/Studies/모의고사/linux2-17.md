# Day 17 · 우선순위 nice, renice

![nice 값: 숫자가 작을수록 우선순위가 높다](img/l17.svg)

![nice 는 더하고 renice 는 바꾼다](img/m17.svg)

## nice 값

| 항목 | 내용 |
|---|---|
| 범위 | -20 (가장 높음) ~ 19 (가장 낮음) |
| 기본값 | 0 |
| 일반 사용자 | 값을 올리는 것만 가능 (우선순위 낮추기) |
| root | 음수도 지정 가능 |

## 명령

| 명령 | 뜻 |
|---|---|
| nice 명령 | nice 값 10 으로 실행 |
| nice -n 5 명령 | 5 로 실행 |
| nice -5 명령 | 5 로 실행 (옛 표기) |
| nice --5 명령 | -5 로 실행 (옛 표기) |
| nice | 현재 nice 값 출력 |
| renice 5 1234 | 실행 중인 PID 1234 를 5 로 |
| renice -n -5 -p 1234 | -5 로 |
| renice 10 -u kim | kim 의 모든 프로세스 |

## PRI 와 NI

- NI 는 사용자가 정하는 값, PRI 는 커널이 실제로 쓰는 우선순위.
- top 에서는 일반 프로세스가 PR = 20 + NI 로 보인다.
- NI 확인: `ps -l`, `ps -eo pid,ni,comm`, top.

## 풀어서 이해하기

- nice 는 "착한 정도" 다. 값이 클수록 남에게 CPU 를 양보한다고 외우면 방향이 헷갈리지 않는다.
- CPU 가 남으면 nice 값은 거의 의미가 없다. 여러 프로세스가 CPU 를 다툴 때만 차이가 난다.
- nice 는 새로 실행할 때 현재 값에 **더하고**, renice 는 실행 중인 것을 그 값으로 **바꾼다**.
- 백업이나 압축처럼 급하지 않은 일은 nice 를 높여 실행하면 서비스에 영향을 덜 준다.

## 계산 연습

현재 셸의 nice 가 0 일 때 결과를 예상해 보자.

| 명령 | 결과 NI |
|---|---|
| nice sleep 9 | 10 |
| nice -n 3 sleep 9 | 3 |
| nice -n 30 sleep 9 | 19 (최댓값에서 멈춤) |
| nice -n -5 sleep 9 (root) | -5 |
| nice -n 5 bash 안에서 nice -n 3 sleep 9 | 8 (더해짐) |
| renice 3 PID (현재 8) | 3 (그 값으로 바뀜) |

nice 는 부모 값에 더해지고 renice 는 덮어쓴다는 차이가 마지막 두 줄에 드러난다.

## PR 과 RT

top 에서 PR 이 `rt` 로 보이면 실시간 스케줄링이다. 일반 프로세스보다 항상 먼저 실행된다. chrt 로 확인하고 바꾼다.

| 종류 | 정책 | 우선순위 |
|---|---|---|
| 일반 | SCHED_OTHER | nice 로 조절 |
| 실시간 | SCHED_FIFO, SCHED_RR | 1~99 |

## 디스크 우선순위

nice 는 CPU 만 조절한다. 백업이 디스크를 독차지하면 `ionice -c3 명령` 으로 한가할 때만 입출력하게 한다. 둘을 함께 쓰면 `nice -n 19 ionice -c3 tar ...` 가 된다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 기본 0, nice 를 거치면 10, -n 5 면 5 가 된다

```
$ nice; nice nice; nice -n 5 nice
0
10
5
```

**2.** PRI 가 80 에서 85 로 커졌다. 커질수록 나중이다

```
$ nice -n 5 sleep 300 & sleep 0.2; ps -l | grep sleep
0 S     0      12       8  0  85   5 -   764 hrtime ?        00:00:00 sleep
```

**3.** 실행 중인 것을 12 로 바꾼다

```
$ renice -n 12 -p $!; ps -o pid,ni,comm -p $!
12 (process ID) old priority 5, new priority 12
    PID  NI COMMAND
     12  12 sleep
```

**4.** 일반 사용자는 음수를 쓸 수 없다

```
$ useradd kim; su kim -c 'nice -n -5 true'
nice: cannot set niceness: Permission denied
```

**5.** 올릴 수는 있지만 다시 내릴 수는 없다

```
$ su kim -c 'sleep 60 & renice -n 5 -p $!; renice -n 1 -p $!'
29 (process ID) old priority 0, new priority 5
renice: failed to set priority for 29 (process ID): Permission denied
```

**6.** NI 12 라서 PR 이 32 다

```
$ top -b -n 1 -p $! | tail -2
    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
     12 root      32  12    3056   1952   1836 S   0.0   0.0   0:00.00 sleep
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. nice 값 15 로 백업 시작하기
2. nice 값 -10 으로 시작하기 (root)
3. 실행 중인 1234 의 nice 를 10 으로
4. kim 의 모든 프로세스 nice 를 10 으로
5. 현재 셸의 nice 값 보기

<details><summary>답 보기</summary>

1. `nice -n 15 tar czf b.tgz /home`
2. `nice -n -10 prog`
3. `renice 10 1234`
4. `renice 10 -u kim`
5. `nice`

</details>

6. nice 값이 포함된 프로세스 목록 보기

<details><summary>답 보기</summary>

6. `ps -l`

</details>

## 기출 스타일 10문제

1. nice 명령에 값을 주지 않고 프로그램을 실행하면 적용되는 nice 값은?
   ① 5 ② 19 ③ 10 ④ 0
2. 우선순위가 가장 높은 nice 값은?
   ① 0 ② 20 ③ 19 ④ -20
3. 일반 사용자가 할 수 있는 것은?
   ① 다른 사용자의 nice 값 바꾸기 ② root 프로세스의 nice 값 올리기 ③ 자기 프로세스의 nice 값을 -5 로 내리기 ④ 자기 프로세스의 nice 값을 0 에서 10 으로 올리기
4. 사용자 kim 의 모든 프로세스 nice 값을 10 으로 바꾸는 명령은?
   ① renice 10 -p kim ② nice 10 -u kim ③ nice -n 10 kim ④ renice 10 -u kim
5. top 에서 NI 가 5 인 일반 프로세스의 PR 값은?
   ① 5 ② 25 ③ 20 ④ 15
6. nice 값이 5 인 셸에서 nice -n 3 명령 을 실행하면 그 명령의 nice 값은?
   ① 8 ② 2 ③ 5 ④ 3
7. nice -n 30 으로 실행했을 때 실제 적용되는 값은?
   ① 19 ② 20 ③ 30 ④ 0
8. 디스크 입출력의 우선순위를 조절하는 명령은?
   ① nice ② renice ③ chrt ④ ionice
9. 일반 사용자가 자기 프로세스의 nice 값을 10 으로 올린 뒤 다시 0 으로 내리려고 하면?
   ① 5 까지만 내려간다 ② 권한이 없어 실패한다 ③ 정상적으로 내려간다 ④ 프로세스가 종료된다
10. top 의 PR 열에 rt 로 표시되는 것은?
   ① 정지된 프로세스 ② 좀비 프로세스 ③ 실시간 우선순위 프로세스 ④ nice 값이 0 인 프로세스

## 외부 자료

- [nice 설명서](https://man7.org/linux/man-pages/man1/nice.1.html)
- [renice 설명서](https://man7.org/linux/man-pages/man1/renice.1.html)
- [sched 설명서](https://man7.org/linux/man-pages/man7/sched.7.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%9A%B0%EC%84%A0%EC%88%9C%EC%9C%84%20nice%2C%20renice)

---

정답: 1 ③ 2 ④ 3 ④ 4 ④ 5 ② 6 ① 7 ① 8 ④ 9 ② 10 ③

1. 셸의 nice 값이 0 일 때 기본 증가값 10 이 더해진다.
2. 숫자가 작을수록 CPU 를 먼저 받는다.
3. 음수 지정과 남의 프로세스 변경은 root 만 가능하다.
4. -p PID, -g 그룹, -u 사용자.
5. PR = 20 + NI 다.
6. nice 는 현재 값에 더한다.
7. 허용 범위의 끝에서 멈춘다.
8. chrt 는 실시간 스케줄링 정책을 다룬다.
9. 낮추는(우선순위를 높이는) 것은 root 만 가능하다.
10. 일반 프로세스보다 먼저 CPU 를 받는다.
