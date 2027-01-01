# Day 16 · 시그널과 kill, top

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

## 기출 스타일 5문제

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

---

정답: 1 ② 2 ④ 3 ③ 4 ② 5 ④

1. 9번 SIGKILL 과 19번 SIGSTOP 은 막을 수 없다.
2. kill -1 PID 또는 kill -HUP PID.
3. Ctrl+C 는 SIGINT, Ctrl+\ 는 SIGQUIT.
4. P 는 CPU, k 는 종료, r 은 우선순위 변경.
5. pgrep 은 찾기만 하고 pkill 은 시그널을 보낸다.
