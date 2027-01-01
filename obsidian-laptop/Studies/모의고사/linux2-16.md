# Day 16 · 시그널과 kill, top

![프로세스를 끝내는 세 단계](img/l16.svg)

![서버가 느릴 때 top 에서 볼 곳](img/m16.svg)

## 시그널

| 번호 | 이름 | 뜻 |
|---|---|---|
| 1 | SIGHUP | 터미널 끊김. 데몬은 설정을 다시 읽음 |
| 2 | SIGINT | Ctrl+C |
| 3 | SIGQUIT | Ctrl+\ , 코어 덤프 |
| 9 | SIGKILL | 강제 종료. 무시 불가 |
| 15 | SIGTERM | 정상 종료 요청 (기본값) |
| 18 | SIGCONT | 다시 실행 |
| 19 | SIGSTOP | 정지. 무시 불가 |
| 20 | SIGTSTP | Ctrl+Z |

## 종료 명령

| 명령 | 뜻 |
|---|---|
| kill -9 1234 | PID 로 |
| kill -l | 시그널 목록 |
| killall httpd | 이름이 정확히 같은 것 모두 |
| pkill -u kim | 사용자, 패턴으로 |
| pgrep -l ssh | 이름으로 PID 찾기 |
| pidof httpd | 실행 파일 이름의 PID |

## top 안에서 쓰는 키

| 키 | 동작 |
|---|---|
| P / M / T | CPU / 메모리 / 시간 순 정렬 |
| k | 종료 (PID 입력) |
| r | nice 값 변경 |
| 1 | CPU 별로 보기 |
| q | 끝내기 |

- `top -d 5` 5초마다, `top -b -n 1` 한 번만 텍스트로, `top -p PID` 특정 프로세스만.
- load average 세 숫자는 1분, 5분, 15분 평균.
- pstree -p 는 PID 를 붙여 트리로 보여 준다.

## 풀어서 이해하기

- kill 은 이름과 달리 시그널을 보내는 명령이다. 어떤 시그널이냐에 따라 종료, 정지, 설정 다시 읽기가 된다.
- 처음부터 -9 를 쓰면 프로그램이 저장하거나 임시 파일을 지울 틈이 없다. 15 를 먼저 보내고 몇 초 기다린다.
- load average 는 실행 중이거나 기다리는 프로세스 수의 평균이다. CPU 코어 수보다 크면 밀리고 있다는 뜻이다.
- killall 은 이름이 정확히 같아야 하고 pkill 은 일부만 같아도 잡힌다. pkill 전에 pgrep 으로 무엇이 잡히는지 확인하자.

## top 요약 읽기

| 줄 | 볼 것 |
|---|---|
| load average | CPU 개수보다 계속 크면 밀리는 중 |
| Tasks | zombie 가 늘어나는지 |
| %Cpu us / sy | 사용자 프로그램 / 커널이 쓴 비율 |
| %Cpu wa | 디스크를 기다린 비율. 높으면 디스크가 병목 |
| %Cpu id | 쉬는 비율 |
| Mem avail | 새 프로그램이 쓸 수 있는 메모리. free 보다 이것을 본다 |

free 가 작아도 놀라지 않는다. 리눅스는 남는 메모리를 파일 캐시로 쓰다가 필요하면 바로 돌려준다.

## 상황별 판단

| 증상 | 가능성이 큰 원인 |
|---|---|
| load 높음, us 높음 | 계산이 많은 프로그램 |
| load 높음, wa 높음 | 느린 디스크, 스왑 사용 |
| load 낮음, 느림 | 네트워크나 외부 응답 대기 |
| available 거의 0, si/so 증가 | 메모리 부족으로 스왑 중 |

vmstat 1 은 초마다 si, so(스왑)와 wa 를 보여 주고, iostat -x 1 은 디스크별 사용률을 보여 준다.

## 시그널을 보낼 권한

일반 사용자는 자기 프로세스에만 보낼 수 있다. `kill -0 PID` 는 실제로 보내지 않고 프로세스가 있는지와 권한만 확인한다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 번호와 이름을 확인한다

```
$ kill -l | head -4
 1) SIGHUP       2) SIGINT       3) SIGQUIT      4) SIGILL       5) SIGTRAP
 6) SIGABRT      7) SIGBUS       8) SIGFPE       9) SIGKILL     10) SIGUSR1
11) SIGSEGV     12) SIGUSR2     13) SIGPIPE     14) SIGALRM     15) SIGTERM
16) SIGSTKFLT   17) SIGCHLD     18) SIGCONT     19) SIGSTOP     20) SIGTSTP
```

**2.** 이름으로 PID 를 찾는다

```
$ sleep 500 & sleep 501 & sleep 0.2; pgrep -a sleep
11 sleep 500
12 sleep 501
```

**3.** 15번 시그널로 첫 번째를 끝낸다

```
$ kill %1; sleep 0.2; jobs
[1]-  Terminated              sleep 500
[2]+  Running                 sleep 501 &
```

**4.** 명령줄 전체에서 찾아 끝낸다

```
$ pkill -f 'sleep 501'; sleep 0.2; pgrep sleep || echo '남은 sleep 없음'
[2]+  Terminated              sleep 501
남은 sleep 없음
```

**5.** TERM 을 무시하는 프로그램은 KILL 로만 끝난다

```
$ bash -c 'trap "echo 15번은 무시" TERM; for i in 1 2 3 4; do sleep 0.3; done' & sleep 0.2; kill $!; sleep 0.5; kill -9 $!; sleep 0.2; jobs
15번은 무시
bash:    19 Killed                  bash -c 'trap "echo 15번은 무시" TERM; for i in 1 2 3 4; do 
```

**6.** 1, 5, 15분 평균과 CPU 개수

```
$ uptime | sed 's/.*load/load/'; nproc
load average: 4.46, 3.94, 3.35
12
```

**7.** 첫 다섯 줄이 요약이다

```
$ top -b -n 1 | head -4
top - 16:25:06 up 7 days, 11:11,  0 users,  load average: 4.46, 3.94, 3.35
Tasks:   5 total,   1 running,   3 sleeping,   0 stopped,   1 zombie
%Cpu(s):  6.1 us,  4.4 sy,  0.0 ni, 82.3 id,  7.2 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :  15598.6 total,    656.7 free,  10039.0 used,   6529.0 buff/cache
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. PID 1234 를 정상 종료하기
2. PID 1234 를 강제로 끝내기
3. PID 1234 가 설정을 다시 읽게 하기
4. PID 1234 를 잠시 멈추기
5. 멈춘 PID 1234 를 다시 실행하기

<details><summary>답 보기</summary>

1. `kill 1234`
2. `kill -9 1234`
3. `kill -HUP 1234`
4. `kill -STOP 1234`
5. `kill -CONT 1234`

</details>

6. 이름이 정확히 httpd 인 것을 모두 종료하기
7. 시그널 번호 목록 보기
8. 이름으로 PID 를 찾기만 하기
9. 프로세스 목록을 5초마다 갱신하며 보기

<details><summary>답 보기</summary>

6. `killall httpd`
7. `kill -l`
8. `pgrep httpd`
9. `top -d 5`

</details>

## 기출 스타일 10문제

1. 프로세스가 무시하거나 처리할 수 없는 시그널은?
   ① SIGTERM ② SIGKILL ③ SIGHUP ④ SIGINT
2. 데몬이 설정 파일을 다시 읽게 할 때 흔히 보내는 시그널은?
   ① 19 SIGSTOP ② 9 SIGKILL ③ 2 SIGINT ④ 1 SIGHUP
3. Ctrl+Z 를 눌렀을 때 보내지는 시그널은?
   ① SIGINT ② SIGKILL ③ SIGTSTP ④ SIGQUIT
4. top 화면에서 메모리 사용량 순으로 정렬하는 키는?
   ① P ② M ③ k ④ r
5. 사용자 kim 이 실행한 프로세스를 한꺼번에 종료하는 명령은?
   ① killall -l kim ② kill -l kim ③ pgrep -u kim ④ pkill -u kim
6. top 에서 wa 값이 높다면 의심할 것은?
   ① 사용자 수 초과 ② 디스크 입출력 병목 ③ CPU 계산 과다 ④ 네트워크 포트 부족
7. 리눅스에서 새 프로그램이 쓸 수 있는 메모리를 판단할 때 볼 값은?
   ① shared ② available ③ free ④ buff/cache
8. CPU 가 4개인 서버의 load average 가 8.0 이라면?
   ① 절반만 쓰고 있다 ② 평균적으로 처리 능력의 두 배가 밀려 있다 ③ 메모리가 부족하다 ④ 정상이며 여유가 있다
9. 프로세스가 살아 있는지만 확인하고 아무 시그널도 보내지 않는 명령은?
   ① kill -l PID ② kill -9 PID ③ kill -1 PID ④ kill -0 PID
10. 1초마다 메모리, 스왑, CPU 대기 상태를 한 줄씩 보여 주는 명령은?
   ① pstree ② free ③ vmstat 1 ④ uptime

## 외부 자료

- [위키백과: 신호 (IPC)](https://ko.wikipedia.org/wiki/%EC%8B%A0%ED%98%B8_%28IPC%29)
- [kill 설명서](https://man7.org/linux/man-pages/man1/kill.1.html)
- [signal 설명서](https://man7.org/linux/man-pages/man7/signal.7.html)
- [pgrep 설명서](https://man7.org/linux/man-pages/man1/pgrep.1.html)
- [killall 설명서](https://man7.org/linux/man-pages/man1/killall.1.html)
- [top 설명서](https://man7.org/linux/man-pages/man1/top.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%8B%9C%EA%B7%B8%EB%84%90%EA%B3%BC%20kill%2C%20top)

---

정답: 1 ② 2 ④ 3 ③ 4 ② 5 ④ 6 ② 7 ② 8 ② 9 ④ 10 ③

1. 9번 SIGKILL 과 19번 SIGSTOP 은 막을 수 없다.
2. kill -1 PID 또는 kill -HUP PID.
3. Ctrl+C 는 SIGINT, Ctrl+\ 는 SIGQUIT.
4. P 는 CPU, k 는 종료, r 은 우선순위 변경.
5. pgrep 은 찾기만 하고 pkill 은 시그널을 보낸다.
6. 입출력을 기다리며 CPU 가 놀고 있는 비율이다.
7. 캐시는 필요하면 비워지므로 free 만 보면 오해한다.
8. 개수와 비슷하면 꽉 찬 상태, 넘으면 대기가 생긴다.
9. 종료 값이 0 이면 존재하고 권한도 있다.
10. si 와 so 가 0 이 아니면 스왑을 쓰는 중이다.
