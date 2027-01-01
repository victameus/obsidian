# Day 45 · 원격 접속과 파일 전송

![ssh 키 인증](img/l45.svg)

![ssh 로컬 터널](img/m45.svg)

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

## 풀어서 이해하기

- 공개키는 자물쇠, 개인키는 열쇠다. 자물쇠는 여러 서버에 나눠 줘도 되지만 열쇠는 내 컴퓨터 밖으로 나가면 안 된다.
- 개인키 파일 권한이 넓으면 ssh 가 거부한다. ~/.ssh 는 700, 개인키와 authorized_keys 는 600 으로 둔다.
- 처음 접속할 때 나오는 질문은 서버의 신분 확인이다. 승인하면 known_hosts 에 저장되고, 나중에 달라지면 경고한다.
- 방화벽이나 sshd_config 를 바꿀 때는 접속을 하나 열어 둔 채로 새 창에서 시험한다. 잘못돼도 돌아올 길이 남는다.

## 공개키 로그인이 안 될 때

| 확인 | 명령 또는 값 |
|---|---|
| 접속 과정 보기 | ssh -v kim@host |
| 홈 디렉토리 권한 | 다른 사람에게 쓰기 권한이 없어야 함 |
| ~/.ssh | 700 |
| authorized_keys | 600, 한 줄에 키 하나 |
| 소유자 | 모두 그 사용자 |
| sshd 설정 | PubkeyAuthentication yes |
| 서버 로그 | /var/log/secure |

## ~/.ssh/config 로 줄여 쓰기

```
Host web
  HostName 192.168.0.10
  User kim
  Port 2222
  IdentityFile ~/.ssh/id_ed25519
```

이제 `ssh web`, `scp a web:` 만으로 된다.

## 터널

| 종류 | 명령 | 쓰임 |
|---|---|---|
| 로컬 | ssh -L 8080:db:3306 kim@host | 내 8080 으로 host 너머 db 에 접속 |
| 원격 | ssh -R 9000:localhost:80 kim@host | host 의 9000 으로 내 80 을 공개 |
| 동적 | ssh -D 1080 kim@host | SOCKS 프록시 |

## 서버를 단단하게

1. PermitRootLogin no
2. PasswordAuthentication no (키 등록을 확인한 뒤)
3. AllowUsers 로 쓸 사람만
4. fail2ban 으로 실패가 많은 IP 차단
5. 바꾼 뒤 `sshd -t` 로 문법 검사, 기존 접속을 끊지 않은 채 새 창에서 시험

## 전송 도구 비교

| 도구 | 암호화 | 이어받기 | 바뀐 것만 |
|---|---|---|---|
| ftp | 없음 | 가능 | 없음 |
| scp | 있음 | 없음 | 없음 |
| sftp | 있음 | 가능 | 없음 |
| rsync -e ssh | 있음 | 가능 | 있음 |

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 키 한 쌍을 만든다. 개인키는 600, 공개키는 644

```
$ ssh-keygen -q -t ed25519 -N '' -f k; ls -l k k.pub | awk '{print $1, $9}'; cut -c1-30 k.pub
-rw------- k
-rw-r--r-- k.pub
ssh-ed25519 AAAAC3NzaC1lZDI1NT
```

**2.** 서버를 켜고 공개키를 등록한다

```
$ ssh-keygen -A > /dev/null; /usr/sbin/sshd; mkdir -m 700 -p ~/.ssh; cat k.pub >> ~/.ssh/authorized_keys; chmod 600 ~/.ssh/authorized_keys
```

**3.** 암호 없이 접속된다

```
$ ssh -o StrictHostKeyChecking=accept-new -i k localhost 'echo 접속됨: $(whoami)' 2>&1 | tail -1
접속됨: root
```

**4.** 서버의 신분을 기억해 둔 파일

```
$ cut -d' ' -f1,2 ~/.ssh/known_hosts
localhost ssh-ed25519
```

**5.** 같은 키로 파일을 보낸다

```
$ echo data > f; scp -q -i k f localhost:/tmp/f2; cat /tmp/f2
data
```

**6.** 개인키 권한이 넓으면 거부한다

```
$ chmod 644 k; ssh -o BatchMode=yes -i k localhost true 2>&1 | grep -iE 'bad perm|too open'
Permissions 0644 for 'k' are too open.
Load key "k": bad permissions
```

**7.** 주석 처리된 것이 기본값이다

```
$ grep -E '^#?(Port|PermitRootLogin|PasswordAuthentication)' /etc/ssh/sshd_config
#Port 22
#PermitRootLogin prohibit-password
#PasswordAuthentication yes
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 2222번 포트로 접속하기
2. 2222번 포트로 파일 보내기
3. 디렉토리를 통째로 보내기
4. 새 키 만들기
5. 내 공개키를 서버에 등록하기

<details><summary>답 보기</summary>

1. `ssh -p 2222 kim@host`
2. `scp -P 2222 a kim@host:/tmp`
3. `scp -r dir kim@host:/tmp`
4. `ssh-keygen -t ed25519`
5. `ssh-copy-id kim@host`

</details>

6. 원격에서 명령 하나만 실행하기
7. X 프로그램 화면을 내 쪽에 띄우기
8. 대화형으로 파일 주고받기
9. 끊긴 다운로드 이어받기

<details><summary>답 보기</summary>

6. `ssh kim@host "df -h"`
7. `ssh -X kim@host`
8. `sftp kim@host`
9. `wget -c http://host/a.iso`

</details>

## 기출 스타일 10문제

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
6. ssh 접속 과정을 자세히 보며 원인을 찾는 옵션은?
   ① -p ② -X ③ -i ④ -v
7. 내 컴퓨터의 8080 포트로 접속하면 원격 서버 너머의 DB 로 연결되게 하는 옵션은?
   ① -R ② -X ③ -L ④ -D
8. sshd_config 를 고친 뒤 재시작하기 전에 문법을 검사하는 명령은?
   ① sshd -t ② sshd -D ③ ssh-keygen -l ④ ssh -v
9. 여러 서버의 주소, 포트, 사용자를 별명으로 저장하는 파일은?
   ① ~/.ssh/config ② ~/.ssh/known_hosts ③ ~/.ssh/authorized_keys ④ /etc/ssh/sshd_config
10. 바뀐 부분만 암호화해서 전송하기에 가장 알맞은 것은?
   ① rsync -e ssh ② scp -r ③ ftp mput ④ wget -r

## 외부 자료

- [OpenSSH 공식 설명서](https://www.openssh.com/manual.html)
- [위키백과: 시큐어 셸](https://ko.wikipedia.org/wiki/%EC%8B%9C%ED%81%90%EC%96%B4_%EC%85%B8)
- [ssh 설명서](https://man7.org/linux/man-pages/man1/ssh.1.html)
- [scp 설명서](https://man7.org/linux/man-pages/man1/scp.1.html)
- [ssh-keygen 설명서](https://man7.org/linux/man-pages/man1/ssh-keygen.1.html)
- [sshd_config 설명서](https://man7.org/linux/man-pages/man5/sshd_config.5.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%9B%90%EA%B2%A9%20%EC%A0%91%EC%86%8D%EA%B3%BC%20%ED%8C%8C%EC%9D%BC%20%EC%A0%84%EC%86%A1)

---

정답: 1 ④ 2 ④ 3 ③ 4 ③ 5 ① 6 ④ 7 ③ 8 ① 9 ① 10 ①

1. ssh 는 소문자 -p, scp 는 대문자 -P. scp 의 -p 는 시간과 권한 유지.
2. ssh-copy-id 가 이 파일에 추가해 준다.
3. put 계열은 보내기.
4. c 는 continue. -O 는 저장 이름, -r 은 재귀.
5. 암호가 그대로 노출될 수 있어 쓰지 않는 것이 좋다.
6. 어떤 키를 시도했고 왜 거부됐는지 나온다.
7. 로컬 포트 전달. -R 은 반대 방향.
8. 원격 작업에서 오류가 있으면 접속이 막힐 수 있다.
9. known_hosts 는 서버의 신분을 기억한다.
10. 두 번째 동기화부터 훨씬 빠르다.
