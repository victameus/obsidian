# Day 45 · 원격 접속과 파일 전송

## ssh

| 명령 | 뜻 |
|---|---|
| ssh kim@192.168.0.10 | 접속 |
| ssh -l kim 주소 | 사용자 지정 |
| ssh -p 2222 주소 | 포트 지정 (소문자 p) |
| ssh kim@주소 "df -h" | 명령만 실행 |
| ssh -X 주소 | X 프로그램 화면 전달 |
| ssh-keygen -t ed25519 | 키 만들기 |
| ssh-copy-id kim@주소 | 공개키 등록 |

| 파일 | 내용 |
|---|---|
| /etc/ssh/sshd_config | 서버 설정 |
| ~/.ssh/id_ed25519, .pub | 개인키, 공개키 |
| ~/.ssh/authorized_keys | 접속을 허용한 공개키 |
| ~/.ssh/known_hosts | 접속했던 서버의 키 |

| sshd_config 항목 | 뜻 |
|---|---|
| Port 22 | 포트 |
| PermitRootLogin no | root 로그인 금지 |
| PasswordAuthentication no | 암호 로그인 금지 |
| AllowUsers kim | 허용 사용자 |

## 파일 전송

| 명령 | 뜻 |
|---|---|
| scp a kim@주소:/tmp | 보내기 |
| scp -r dir, -P 2222 | 디렉토리, 포트 (대문자 P) |
| sftp kim@주소 | 대화형 전송 (22번 포트) |
| wget 주소 | 웹 파일 받기 (-c 이어받기) |
| curl -O 주소 | 원래 이름으로 받기 |

## ftp 내부 명령

| 명령 | 뜻 |
|---|---|
| get / mget | 하나 / 여러 개 받기 |
| put / mput | 하나 / 여러 개 보내기 |
| bin / ascii | 바이너리 / 텍스트 전송 |
| hash | 진행 표시 |
| prompt | 하나씩 묻기 켜고 끄기 |
| lcd | 내 컴퓨터 쪽 디렉토리 이동 |
| bye | 종료 |

- telnet, rlogin, rsh 는 암호화하지 않아 ssh 로 대체됐다.

## 기출 스타일 5문제

1. scp 에서 포트 번호를 지정하는 옵션은?
   ① -r ② -l ③ -p ④ -P
2. 암호 없이 접속하려고 내 공개키를 등록하는 서버 쪽 파일은?
   ① ~/.ssh/id_rsa ② ~/.ssh/known_hosts ③ /etc/ssh/ssh_config ④ ~/.ssh/authorized_keys
3. ftp 에서 여러 파일을 한 번에 내려받는 명령은?
   ① get ② mput ③ mget ④ lcd
4. 받다가 끊긴 파일을 이어받는 wget 옵션은?
   ① -q ② -r ③ -c ④ -O
5. 통신 내용을 암호화하지 않는 원격 접속 방식은?
   ① telnet ② scp ③ ssh ④ sftp

---

정답: 1 ④ 2 ④ 3 ③ 4 ③ 5 ①

1. ssh 는 소문자 -p, scp 는 대문자 -P. scp 의 -p 는 시간과 권한 유지.
2. ssh-copy-id 가 이 파일에 추가해 준다.
3. put 계열은 보내기.
4. c 는 continue. -O 는 저장 이름, -r 은 재귀.
5. 암호가 그대로 노출될 수 있어 쓰지 않는 것이 좋다.
