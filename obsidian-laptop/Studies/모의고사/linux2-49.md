# Day 49 · X 실행과 접근 제어

![DISPLAY 값 읽기](img/l49.svg)

![원격 프로그램을 내 화면에 띄우기](img/m49.svg)

## 실행

| 명령, 파일 | 뜻 |
|---|---|
| startx | 텍스트 로그인 상태에서 X 시작 |
| xinit | startx 가 내부에서 부르는 명령 |
| ~/.xinitrc | startx 로 시작할 때 실행할 것 |
| startx -- :1 | 두 번째 화면으로 시작 |
| Ctrl+Alt+F1~F6 | 가상 콘솔 전환 |
| Ctrl+Alt+Backspace | X 강제 종료 (설정에 따라 꺼져 있음) |

## DISPLAY

`export DISPLAY=192.168.0.10:0.0`

| 부분 | 뜻 |
|---|---|
| 192.168.0.10 | X 서버 주소 (없으면 내 컴퓨터) |
| :0 | 디스플레이 번호 |
| .0 | 스크린 번호 |

## 접근 허용

| 명령 | 뜻 |
|---|---|
| xhost | 현재 상태 보기 |
| xhost + | 모두 허용 (위험) |
| xhost - | 목록에 있는 곳만 허용 |
| xhost +192.168.0.20 | 그 호스트만 허용 |
| xauth list | 인증 키 목록 |
| ~/.Xauthority | 키(MIT-MAGIC-COOKIE) 저장 파일 |

- xhost 는 컴퓨터 단위, xauth 는 사용자 키 단위라 xauth 가 더 안전하다.
- 원격 프로그램 띄우기: 내 컴퓨터에서 xhost +원격, 원격에서 DISPLAY 를 내 주소로 지정.
- ssh -X 를 쓰면 DISPLAY 설정이 자동이고 암호화된다.

## 풀어서 이해하기

- 원격 프로그램이 안 뜨면 두 가지를 본다. 원격 쪽의 DISPLAY 가 내 주소인지, 내 쪽에서 xhost 로 허락했는지.
- 오류 문구로 구분된다. "cannot open display" 는 DISPLAY 문제, "No protocol specified" 는 허가 문제다.
- `xhost +` 는 누구나 내 화면을 훔쳐보고 키 입력까지 가로챌 수 있게 여는 것이다. 실무에서는 ssh -X 를 쓴다.

## 원격 프로그램 띄우기 두 가지 방법

내 컴퓨터는 192.168.0.10, 프로그램이 있는 서버는 192.168.0.20 이다.

**방법 1. xhost (예전 방식, 암호화 없음)**

| 순서 | 어디서 | 명령 |
|---|---|---|
| 1 | 내 컴퓨터 | xhost +192.168.0.20 |
| 2 | 내 컴퓨터 | telnet 이나 ssh 로 서버 접속 |
| 3 | 서버 | export DISPLAY=192.168.0.10:0.0 |
| 4 | 서버 | firefox & |

**방법 2. ssh -X (권장)**

| 순서 | 명령 |
|---|---|
| 1 | ssh -X kim@192.168.0.20 |
| 2 | echo $DISPLAY 로 localhost:10.0 확인 |
| 3 | firefox & |

서버의 sshd_config 에 X11Forwarding yes 가 있어야 한다. -Y 는 제한을 줄인 신뢰 모드다.

## DISPLAY 값 예

| 값 | 뜻 |
|---|---|
| :0 | 내 컴퓨터의 첫 화면 |
| :0.1 | 첫 화면의 두 번째 모니터 (옛 방식) |
| 192.168.0.10:0 | 다른 컴퓨터의 첫 화면 |
| localhost:10.0 | ssh 가 만들어 준 가상 화면 |

## xauth 로 키 옮기기

1. 내 컴퓨터: `xauth list` 로 키를 본다.
2. 서버: `xauth add 192.168.0.10:0 . 키값` 으로 등록한다.

xhost 는 그 컴퓨터의 모든 사용자를 믿는 것이고, xauth 는 키를 가진 사람만 믿는다.

## 런레벨과의 관계

텍스트 모드(3)에서 로그인한 뒤 startx 로 X 를 켤 수 있다. 5번은 처음부터 그래픽 로그인이 나온다. Ctrl+Alt+F3 으로 가상 콘솔에 가면 X 가 멈춰도 로그인해 고칠 수 있다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 화면을 지정하지 않으면 나오는 오류

```
$ unset DISPLAY; xterm 2>&1 | tail -1
xterm: DISPLAY is not set
```

**2.** 없는 화면을 지정했을 때의 오류

```
$ DISPLAY=:9 xhost 2>&1 | tail -1
xhost:  unable to open display ":9"
```

**3.** 직접 만든 인증 키가 목록에 보인다

```
$ xauth -f /tmp/xa add :0 . $(openssl rand -hex 16) 2>&1 | grep -v 'does not exist'; xauth -f /tmp/xa list | awk '{print $1, $2}' | sed 's#^[^/]*/#호스트/#'
호스트/unix:0 MIT-MAGIC-COOKIE-1
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 모든 호스트의 접속 허용하기
2. 192.168.0.20 만 허용하기
3. 192.168.0.20 의 허용 취소하기
4. 인증 키 목록 보기
5. 텍스트 로그인 상태에서 X 시작하기

<details><summary>답 보기</summary>

1. `xhost +`
2. `xhost +192.168.0.20`
3. `xhost -192.168.0.20`
4. `xauth list`
5. `startx`

</details>

6. 두 번째 화면으로 X 시작하기
7. 화면을 띄울 곳 정하기

<details><summary>답 보기</summary>

6. `startx -- :1`
7. `export DISPLAY=192.168.0.10:0.0`

</details>

## 기출 스타일 10문제

1. 원격 호스트 192.168.0.20 만 내 X 서버에 접속하게 허용하는 명령은?
   ① xhost -192.168.0.20 ② xauth -192.168.0.20 ③ xhost + ④ xhost +192.168.0.20
2. DISPLAY=192.168.0.10:1.0 에서 1 은 무엇인가?
   ① 포트 번호 ② 디스플레이 번호 ③ 스크린 번호 ④ 사용자 번호
3. 텍스트 모드에서 로그인한 뒤 X 윈도우를 시작하는 명령은?
   ① xhost ② xterm ③ startx ④ init 3
4. X 서버의 키 인증 정보가 저장되는 파일은?
   ① ~/.Xauthority ② ~/.Xresources ③ ~/.xinitrc ④ /etc/X11/xorg.conf
5. 암호화된 연결로 원격 X 프로그램을 내 화면에 띄우는 간단한 방법은?
   ① telnet 으로 접속해 실행한다 ② xhost - 를 실행한다 ③ scp 로 프로그램을 복사한다 ④ ssh -X 로 접속해 실행한다
6. ssh -X 로 접속했을 때 DISPLAY 값으로 흔히 보이는 것은?
   ① :0 ② 192.168.0.10:22 ③ localhost:10.0 ④ /dev/tty1
7. 서버에서 ssh 로 X 화면을 전달하게 하려면 sshd_config 에 필요한 설정은?
   ① X11Forwarding yes ② AllowTcpForwarding no ③ PermitRootLogin yes ④ UsePAM no
8. xhost 와 비교한 xauth 의 특징은?
   ① 로그인 화면을 바꾼다 ② 키를 가진 사용자만 허용한다 ③ 창의 크기를 조절한다 ④ 컴퓨터 단위로 모두 허용한다
9. X 화면이 멈췄을 때 텍스트 콘솔로 가는 키는?
   ① Ctrl+Alt+Del ② Alt+F4 ③ Ctrl+Alt+F3 ④ Ctrl+Z
10. 원격 서버의 프로그램을 내 화면에 띄울 때 DISPLAY 에는 누구의 주소를 적는가?
   ① DNS 서버 ② 원격 서버 ③ 내 컴퓨터(X 서버) ④ 게이트웨이

## 외부 자료

- [xhost 설명서 (X.Org)](https://www.x.org/releases/current/doc/man/man1/xhost.1.xhtml)
- [ssh 설명서](https://man7.org/linux/man-pages/man1/ssh.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20X%20%EC%8B%A4%ED%96%89%EA%B3%BC%20%EC%A0%91%EA%B7%BC%20%EC%A0%9C%EC%96%B4)

---

정답: 1 ④ 2 ② 3 ③ 4 ① 5 ④ 6 ③ 7 ① 8 ② 9 ③ 10 ③

1. + 만 쓰면 모두 허용되어 위험하다.
2. 호스트:디스플레이.스크린 형식.
3. 내부에서 xinit 을 실행한다.
4. xauth 명령으로 다룬다.
5. DISPLAY 도 자동으로 설정된다.
6. ssh 가 가상의 화면을 만들어 암호화해 전달한다.
7. 고친 뒤 sshd 를 다시 읽힌다.
8. 그래서 더 안전하다.
9. 로그인해 문제 프로세스를 종료할 수 있다.
10. 화면이 있는 쪽이 X 서버다.
