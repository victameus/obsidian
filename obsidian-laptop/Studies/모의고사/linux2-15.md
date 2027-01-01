# Day 15 · 프로세스와 ps

![프로세스 상태와 ps 의 STAT 글자](img/l15.svg)

![프로세스의 일생](img/m15.svg)

## 기본 개념

| 용어 | 뜻 |
|---|---|
| PID / PPID | 프로세스 번호 / 부모 번호 |
| fork | 자신을 복제해 자식 프로세스를 새로 만듦 (PID 가 달라짐) |
| exec | 지금 프로세스를 다른 프로그램으로 바꿈 (PID 그대로) |
| 데몬 | 뒤에서 계속 도는 서비스. ps 의 TTY 가 ? |
| 좀비 | 끝났지만 부모가 아직 정리하지 않은 것 (Z) |
| 고아 | 부모가 먼저 끝난 것. PID 1 이 맡음 |

- PID 1 은 init 또는 systemd.

## ps 옵션

| 명령 | 뜻 |
|---|---|
| ps aux | BSD 형식, 모든 프로세스와 CPU, 메모리 |
| ps -ef | System V 형식, PPID 포함 |
| ps -u kim | kim 의 프로세스 |
| ps -l | nice 값(NI) 포함 |
| ps axjf | 부모 자식 관계 |

## STAT 글자

| 글자 | 뜻 |
|---|---|
| R | 실행 중 |
| S | 대기 (깨울 수 있음) |
| D | 입출력 대기 (깨울 수 없음) |
| T | 정지 |
| Z | 좀비 |
| < / N | 우선순위 높음 / 낮음 |
| s | 세션 리더 |
| + | 포그라운드 |

- /proc/PID 디렉토리에 프로세스별 정보가 있다.

## 풀어서 이해하기

- 셸에서 명령을 치면 셸이 fork 로 자신을 복제하고, 복제된 쪽이 exec 로 그 명령으로 바뀐다. 부모인 셸은 끝나기를 기다린다.
- 좀비는 이미 죽은 프로세스라 kill 로 없앨 수 없다. 정리하지 않은 부모를 종료하거나 재시작해야 사라진다.
- D 상태는 디스크나 네트워크 저장소의 응답을 기다리는 중이라 kill -9 도 바로 듣지 않는다.
- ps 는 찍는 순간의 사진, top 은 계속 갱신되는 영상이다.

## ps aux 열 읽기

| 열 | 뜻 |
|---|---|
| USER, PID | 실행한 사람, 번호 |
| %CPU, %MEM | CPU 와 메모리 비율 |
| VSZ | 요청한 가상 메모리 (KB) |
| RSS | 실제로 올라와 있는 메모리 (KB) |
| TTY | 터미널. ? 면 없음 |
| STAT | 상태 |
| START, TIME | 시작 시각, 지금까지 쓴 CPU 시간 |

메모리를 많이 쓰는 것을 찾을 때는 VSZ 가 아니라 RSS 를 본다. `ps aux --sort=-rss` 를 head 로 자르면 상위 목록이 된다.

## 프로세스의 일생

1. 셸이 fork 로 자식을 만든다. PID 가 새로 생긴다.
2. 자식이 exec 로 명령을 불러온다. PID 는 그대로다.
3. 실행을 마치면 종료 값을 남기고 좀비가 된다.
4. 부모가 wait 로 종료 값을 읽으면 완전히 사라진다.

부모가 먼저 죽으면 자식은 고아가 되어 PID 1 이 대신 맡는다. 고아는 해롭지 않지만 좀비는 부모가 정리하지 않으면 PID 를 차지한다.

## 스레드와 프로세스

| 항목 | 프로세스 | 스레드 |
|---|---|---|
| 메모리 | 따로 | 함께 사용 |
| 만드는 비용 | 큼 | 작음 |
| 하나가 죽으면 | 나머지는 영향 적음 | 모두 영향 |
| 보기 | ps -ef | ps -eLf, top 에서 H |

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 백그라운드로 하나 실행하고 내 프로세스를 본다

```
$ sleep 300 & sleep 0.2; ps -l
F S   UID     PID    PPID  C PRI  NI ADDR SZ WCHAN  TTY          TIME CMD
4 S     0       1       0  0  80   0 -   669 sigsus ?        00:00:00 timeout
4 S     0       8       1  0  80   0 -  1150 do_wai ?        00:00:00 bash
0 S     0       9       8  0  80   0 -   764 hrtime ?        00:00:00 sleep
4 R     0      11       8  0  80   0 -  1862 -      ?        00:00:00 ps
```

**2.** %CPU, %MEM, RSS 가 있는 BSD 형식

```
$ ps aux | head -3
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.0   2676  1472 ?        Ss   16:24   0:00 timeout 150 bash --norc /
root           8  0.0  0.0   4600  3372 ?        S    16:24   0:00 bash --norc /tmp/s.sh
```

**3.** 대괄호를 쓰면 grep 자신은 결과에서 빠진다

```
$ ps -ef | grep '[s]leep'
root           9       8  0 16:24 ?        00:00:00 sleep 300
```

**4.** 정지시키면 상태가 T 로 바뀐다

```
$ kill -STOP %1; sleep 0.2; ps -o pid,stat,comm
    PID STAT COMMAND
      1 Ss   timeout
      8 S    bash
      9 T    sleep
     17 R    ps
```

**5.** 다시 실행하면 S 로 돌아온다

```
$ kill -CONT %1; ps -o pid,stat,comm | grep sleep
      9 S    sleep
```

**6.** 부모가 정리하지 않은 자식이 Z 로 보인다

```
$ python3 -c 'import os,time; os.fork() or os._exit(0); time.sleep(0.3); os.system("ps -eo pid,ppid,stat,comm | grep Z")'
     21      20 Z    python3 <defunct>
```

**7.** 현재 셸의 정보를 파일로 읽는다

```
$ ls /proc/$$ | head -5; grep -E '^(Name|State|PPid)' /proc/$$/status
arch_status
attr
autogroup
auxv
cgroup
Name:   bash
State:  S (sleeping)
PPid:   1
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 모든 프로세스를 CPU, 메모리와 함께 보기
2. 모든 프로세스를 부모 번호와 함께 보기
3. nice 값까지 포함해 내 프로세스 보기
4. 프로세스를 나무 모양으로 보기
5. httpd 의 PID 만 얻기

<details><summary>답 보기</summary>

1. `ps aux`
2. `ps -ef`
3. `ps -l`
4. `pstree`
5. `pidof httpd`

</details>

6. 원하는 열만 골라 보기
7. 프로세스 정보가 파일로 있는 디렉토리 보기

<details><summary>답 보기</summary>

6. `ps -eo pid,comm`
7. `ls /proc`

</details>

## 기출 스타일 10문제

1. ps 의 STAT 이 Z 인 프로세스는?
   ① 종료됐지만 부모가 정리하지 않은 좀비 ② 우선순위가 높은 프로세스 ③ 입출력 대기 중인 프로세스 ④ 정지된 프로세스
2. PPID 를 포함해 모든 프로세스를 System V 형식으로 보는 명령은?
   ① ps aux ② ps -t ③ ps -u ④ ps -ef
3. 현재 프로세스의 메모리를 새 프로그램으로 바꾸고 PID 는 그대로인 방식은?
   ① fork ② wait ③ exec ④ spawn
4. systemd 를 쓰는 시스템에서 PID 가 1 인 프로세스는?
   ① systemd ② bash ③ cron ④ kthreadd
5. ps 의 TTY 항목이 ? 로 나오는 프로세스는?
   ① 터미널 없이 도는 데몬 ② 권한이 없는 프로세스 ③ 정지된 작업 ④ 좀비 프로세스만
6. ps aux 에서 실제로 쓰고 있는 물리 메모리 크기를 나타내는 열은?
   ① RSS ② TIME ③ VSZ ④ %CPU
7. 부모 프로세스가 먼저 끝난 자식 프로세스는?
   ① 정지 상태가 된다 ② 바로 강제 종료된다 ③ PID 1 이 새 부모가 된다 ④ 좀비가 된다
8. 메모리를 많이 쓰는 순서로 프로세스를 보는 명령은?
   ① ps aux --sort=pid ② ps aux --sort=-rss ③ ps -ef -m ④ ps -u root
9. 같은 프로세스의 스레드들이 함께 쓰는 것은?
   ① 별도의 파일시스템 ② 서로 다른 사용자 권한 ③ 메모리 공간 ④ PID 가 서로 다른 메모리
10. ps -ef 결과에서 grep 명령 자신을 빼고 httpd 를 찾는 요령은?
   ① grep -i httpd ② grep '[h]ttpd' ③ grep httpd -l ④ grep -c httpd

## 외부 자료

- [위키백과: 프로세스](https://ko.wikipedia.org/wiki/%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4)
- [ps 설명서](https://man7.org/linux/man-pages/man1/ps.1.html)
- [pstree 설명서](https://man7.org/linux/man-pages/man1/pstree.1.html)
- [proc 설명서](https://man7.org/linux/man-pages/man5/proc.5.html)
- [fork 설명서](https://man7.org/linux/man-pages/man2/fork.2.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4%EC%99%80%20ps)

---

정답: 1 ① 2 ④ 3 ③ 4 ① 5 ① 6 ① 7 ③ 8 ② 9 ③ 10 ②

1. T 는 정지, D 는 입출력 대기다.
2. ps aux 는 BSD 형식이고 %CPU, %MEM 을 보여 준다.
3. fork 는 새 PID 를 가진 자식을 만든다.
4. 예전 SysV 방식에서는 init 이 PID 1 이다.
5. 터미널과 연결되지 않았다는 뜻이다.
6. VSZ 는 요청한 가상 메모리라 더 크게 나온다.
7. 고아 프로세스라고 한다.
8. 앞의 빼기 기호가 내림차순이다.
9. 그래서 스레드는 가볍지만 하나의 오류가 전체에 영향을 준다.
10. 패턴 글자와 명령줄 글자가 달라져 자기 자신이 잡히지 않는다.
