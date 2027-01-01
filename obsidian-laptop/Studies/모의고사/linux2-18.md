# Day 18 · 작업 제어

![작업 상태를 오가는 키와 명령](img/l18.svg)

![로그아웃해도 살리기](img/m18.svg)

## 명령

| 명령, 키 | 뜻 |
|---|---|
| 명령 & | 백그라운드로 실행 |
| Ctrl+Z | 일시 정지 |
| jobs | 작업 목록 (-l 은 PID 포함) |
| fg %1 | 1번 작업을 포그라운드로 |
| bg %1 | 정지된 1번 작업을 백그라운드에서 계속 |
| kill %1 | 1번 작업 종료 |
| nohup 명령 & | 로그아웃해도 계속, 출력은 nohup.out |
| disown %1 | 셸의 작업 목록에서 빼기 |
| wait | 백그라운드 작업이 끝날 때까지 기다림 |

## 작업 번호

| 표기 | 뜻 |
|---|---|
| %1 | 1번 작업 |
| %+ 또는 %% | 현재 작업 |
| %- | 바로 전 작업 |
| %vi | vi 로 시작하는 작업 |
| %?txt | txt 가 들어 있는 작업 |

- `[1] 2345` 에서 1 은 작업 번호, 2345 는 PID.
- jobs 목록의 + 는 번호 없이 fg 를 쳤을 때 선택되는 작업.

## 상황 예

긴 복사를 포그라운드로 시작했다면 Ctrl+Z → bg → disown 순서로 로그아웃해도 계속되게 만들 수 있다.

## 풀어서 이해하기

- 작업 번호(%1)는 그 셸 안에서만 통하고 PID 는 시스템 전체에서 통한다.
- 터미널을 닫으면 셸이 자기 작업들에게 SIGHUP 을 보낸다. nohup 은 그 시그널을 무시하게 만들어 계속 살아 있게 한다.
- 백그라운드 작업이 키보드 입력을 읽으려 하면 저절로 멈춘다. 입력이 필요한 프로그램은 포그라운드에 둔다.
- 오래 걸리는 원격 작업에는 tmux 나 screen 이 더 편하다. 접속이 끊겨도 화면까지 그대로 남는다.

## 로그아웃해도 살리는 세 방법

| 방법 | 언제 | 특징 |
|---|---|---|
| nohup 명령 & | 시작할 때 | 출력이 nohup.out 에 쌓임 |
| disown -h %1 | 이미 시작했을 때 | 출력은 되살릴 수 없음 |
| tmux, screen | 길게 작업할 때 | 화면째 남아 다시 접속해 이어서 봄 |

tmux 는 `tmux new -s work` 로 시작하고 Ctrl+B 다음 d 로 빠져나온 뒤 `tmux attach -t work` 로 돌아온다.

## 출력이 섞일 때

백그라운드 작업의 출력은 여전히 내 화면에 나온다. 처음부터 `명령 > a.log 2>&1 &` 로 파일에 보내는 것이 좋다.

## 여러 작업을 나란히 돌리기

```
for h in a b c; do
  rsync -a $h/ /backup/$h/ &
done
wait
echo 모두 끝
```

반복문 안에서 & 로 띄우고 마지막에 wait 로 모두 끝나기를 기다린다. `echo $!` 는 가장 최근에 띄운 백그라운드 작업의 PID 를 알려 준다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 세 개를 백그라운드로 실행한다. + 가 현재 작업, - 가 그 전 작업이다

```
$ sleep 400 & sleep 401 & sleep 402 & sleep 0.2; jobs
[1]   Running                 sleep 400 &
[2]-  Running                 sleep 401 &
[3]+  Running                 sleep 402 &
```

**2.** -l 은 PID 를 함께 보여 준다

```
$ jobs -l | head -2
[1]      9 Running                 sleep 400 &
[2]-    10 Running                 sleep 401 &
```

**3.** 2번을 멈추면 Stopped 가 되고 현재 작업(+)이 된다

```
$ kill -TSTP %2; sleep 0.2; jobs
[1]   Running                 sleep 400 &
[2]+  Stopped                 sleep 401
[3]-  Running                 sleep 402 &
```

**4.** bg 로 다시 움직인다

```
$ bg %2; sleep 0.2; jobs %2
[2]+ sleep 401 &
[2]-  Running                 sleep 401 &
```

**5.** 1번을 끝낸다

```
$ kill %1; sleep 0.2; jobs
[1]   Terminated              sleep 400
[2]-  Running                 sleep 401 &
[3]+  Running                 sleep 402 &
```

**6.** 터미널이 아닌 곳에서는 nohup.out 없이 그대로 출력된다

```
$ cd /tmp; nohup sh -c 'echo 끝까지 실행됨' ; cat nohup.out 2>/dev/null
끝까지 실행됨
```

**7.** 셸 목록에서 빠졌지만 실행은 계속된다

```
$ disown %3; jobs
[2]+  Running                 sleep 401 &  (wd: ~/w)
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 명령을 처음부터 뒤에서 실행하기
2. 2번 작업을 앞으로 가져오기
3. 멈춘 2번 작업을 뒤에서 계속하기
4. 작업 목록을 PID 와 함께 보기
5. 2번 작업 끝내기

<details><summary>답 보기</summary>

1. `sleep 100 &`
2. `fg %2`
3. `bg %2`
4. `jobs -l`
5. `kill %2`

</details>

6. 로그아웃해도 계속 실행하기
7. 실행 중인 작업을 셸에서 떼어 내기
8. 백그라운드 작업이 모두 끝나기를 기다리기

<details><summary>답 보기</summary>

6. `nohup ./a.sh &`
7. `disown %2`
8. `wait`

</details>

## 기출 스타일 10문제

1. 실행 중인 포그라운드 작업을 멈추고 백그라운드에서 계속 돌리는 순서는?
   ① Ctrl+Z 후 fg ② Ctrl+D 후 fg ③ Ctrl+Z 후 bg ④ Ctrl+C 후 bg
2. nohup 으로 실행한 명령의 출력이 기본으로 저장되는 파일은?
   ① output.log ② /var/log/messages ③ /dev/null ④ nohup.out
3. jobs 목록에서 + 표시가 뜻하는 것은?
   ① fg 를 번호 없이 쓸 때 선택되는 현재 작업 ② 끝난 작업 ③ 우선순위가 높은 작업 ④ root 가 실행한 작업
4. 작업 번호 2번을 종료하는 명령은?
   ① kill %2 ② kill -2 ③ kill &2 ④ kill 2
5. 명령을 처음부터 백그라운드로 실행하려면 끝에 붙이는 기호는?
   ① # ② $ ③ & ④ %
6. 가장 최근에 백그라운드로 실행한 작업의 PID 를 담은 변수는?
   ① $! ② $# ③ $$ ④ $?
7. 이미 실행 중인 작업을 로그아웃해도 종료되지 않게 하는 명령은?
   ① disown ② wait ③ nohup ④ fg
8. 백그라운드로 여러 작업을 띄운 뒤 모두 끝나기를 기다리는 명령은?
   ① wait ② jobs ③ sleep ④ bg
9. 접속이 끊겨도 화면 상태까지 그대로 유지되는 도구는?
   ① nohup ② disown ③ tmux ④ at
10. 백그라운드 작업이 키보드 입력을 읽으려고 하면?
   ① 멈춘 상태(Stopped)가 된다 ② 강제 종료된다 ③ 입력을 자동으로 받는다 ④ 포그라운드로 바뀐다

## 외부 자료

- [bash 작업 제어 (TLDP)](https://tldp.org/LDP/abs/html/x9644.html)
- [nohup 설명서](https://man7.org/linux/man-pages/man1/nohup.1.html)
- [bash 설명서](https://man7.org/linux/man-pages/man1/bash.1.html)
- [tmux 설명서](https://man7.org/linux/man-pages/man1/tmux.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%9E%91%EC%97%85%20%EC%A0%9C%EC%96%B4)

---

정답: 1 ③ 2 ④ 3 ① 4 ① 5 ③ 6 ① 7 ① 8 ① 9 ③ 10 ①

1. Ctrl+C 는 종료라서 이어서 실행할 수 없다.
2. 현재 디렉토리에 쓸 수 없으면 홈 디렉토리에 만든다.
3. - 는 그 다음 순서의 작업이다.
4. % 가 없으면 PID 2 로 처리된다.
5. 예: cp big.iso /data &
6. $$ 는 현재 셸의 PID.
7. nohup 은 시작할 때만 쓸 수 있다.
8. 스크립트에서 병렬 작업의 끝을 맞출 때 쓴다.
9. screen 도 같은 종류다.
10. fg 로 가져와야 입력할 수 있다.
