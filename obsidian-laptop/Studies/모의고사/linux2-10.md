# Day 10 · 암호, 그룹, 접속자 명령

![암호의 수명: shadow 의 3~7번째 필드](img/l10.svg)

![sudoers 한 줄 읽기](img/m10.svg)

## passwd 와 chage

| 명령 | 뜻 |
|---|---|
| passwd -l kim / -u kim | 잠금 / 해제 |
| passwd -d kim | 암호 삭제 |
| passwd -e kim | 다음 로그인 때 변경하게 함 |
| passwd -S kim | 상태 보기 |
| chage -l kim | 암호 기간 정보 보기 |
| chage -M 90 kim | 최대 90일 |
| chage -m 7 kim | 최소 7일 |
| chage -W 7 kim | 만료 7일 전 경고 |
| chage -E 2027-12-31 kim | 계정 만료일 |
| chage -d 0 kim | 다음 로그인 때 암호 변경 |

## 그룹

| 명령 | 뜻 |
|---|---|
| groupadd -g 2000 dev | GID 지정해 생성 |
| groupmod -n new old | 그룹 이름 변경 |
| groupdel dev | 삭제 (누군가의 기본 그룹이면 불가) |
| gpasswd -a kim dev / -d | 구성원 추가 / 제거 |
| newgrp dev | 현재 세션의 기본 그룹 변경 |
| groups kim | 속한 그룹 보기 |

## 접속자와 권한 전환

| 명령 | 뜻 |
|---|---|
| id | UID, GID, 그룹 |
| who / w | 접속자 / 접속자와 하는 일, 부하 |
| whoami | 현재 유효 사용자 |
| last | 접속 기록 |
| su - kim | kim 의 환경까지 불러와 전환 |
| su kim | 환경은 그대로 |
| sudo | 설정 파일 /etc/sudoers, 편집은 visudo |

## 풀어서 이해하기

- su 는 대상 계정의 암호를, sudo 는 내 암호를 묻는다. 누가 무엇을 했는지 기록이 남는 sudo 가 관리에 유리하다.
- su 에 - 를 붙이지 않으면 PATH 나 HOME 이 이전 사용자 것이라 명령이 안 찾아지는 일이 생긴다.
- chage 의 대소문자는 M 최대, m 최소, W 경고, I 유예, E 계정 만료, d 마지막 변경일이다.
- sudoers 한 줄은 `사용자 호스트=(대상) 명령` 순서다. `%wheel ALL=(ALL) ALL` 의 % 는 그룹을 뜻한다.

## sudoers 한 줄 읽기

`kim  ALL=(ALL)  NOPASSWD: /usr/bin/systemctl restart httpd`

| 부분 | 뜻 |
|---|---|
| kim | 사용자. %dev 면 그룹 |
| ALL= | 어느 컴퓨터에서 |
| (ALL) | 누구 권한으로 |
| NOPASSWD: | 암호를 묻지 않음 |
| 마지막 | 허용할 명령. 전체 경로로 적는다 |

필요한 명령만 허용하는 것이 원칙이다. 편집기(vi)를 sudo 로 허용하면 그 안에서 셸을 열 수 있어 사실상 모든 권한을 준 것과 같다.

## sudo 와 su 비교

| 항목 | su | sudo |
|---|---|---|
| 묻는 암호 | 바꾸려는 계정의 것 | 내 것 |
| root 암호 공유 | 필요 | 필요 없음 |
| 기록 | 전환했다는 것만 | 실행한 명령마다 |
| 범위 | 전부 | 명령 단위로 제한 |

- `sudo -l` 은 내가 쓸 수 있는 명령, `sudo -i` 는 root 로그인 셸, `sudo -u kim 명령` 은 kim 권한으로 실행.

## 지금 누가 들어와 있나

`w` 의 JCPU 는 그 터미널에서 쓴 CPU 시간, WHAT 은 실행 중인 명령이다. 접속을 끊으려면 `pkill -KILL -t pts/1` 처럼 터미널을 지정한다. `write kim`, `wall` 로 메시지를 보낼 수 있고 `mesg n` 으로 거부한다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** PS 는 암호가 설정된 상태, LK 면 잠긴 상태다

```
$ useradd kim; echo 'kim:Test-pass1' | chpasswd; passwd -S kim
kim PS 2027-01-01 0 99999 7 -1 (Password set, SHA512 crypt.)
```

**2.** 최대 90, 최소 7, 경고 14일로 바꾸고 확인한다

```
$ chage -M 90 -m 7 -W 14 kim; chage -l kim
Last password change                                    : Jan 01, 2027
Password expires                                        : Apr 01, 2027
Password inactive                                       : never
Account expires                                         : never
Minimum number of days between password change          : 7
Maximum number of days between password change          : 90
Number of days of warning before password expires       : 14
```

**3.** 마지막 변경일을 0 으로 만들면 다음 로그인 때 바꿔야 한다

```
$ chage -d 0 kim; chage -l kim | head -2
Last password change                                    : password must be changed
Password expires                                        : password must be changed
```

**4.** 그룹을 만들고 넣는다

```
$ groupadd -g 2000 dev; gpasswd -a kim dev; groups kim
Adding user kim to group dev
kim : kim dev
```

**5.** 그룹에서 빼고 이름을 바꾼다. GID 는 그대로

```
$ gpasswd -d kim dev; groupmod -n devel dev; grep 2000 /etc/group
Removing user kim from group dev
devel:x:2000:
```

**6.** - 가 없으면 작업 디렉토리가 그대로, 있으면 홈으로 간다

```
$ su kim -c 'echo $HOME; pwd'; su - kim -c 'echo $HOME; pwd'
/home/kim
/root/w
/home/kim
/home/kim
```

**7.** sudoers 문법 검사

```
$ visudo -c
/etc/sudoers: parsed OK
```

**8.** wheel 그룹이 모든 명령을 쓸 수 있다

```
$ grep -E '^%' /etc/sudoers
%wheel  ALL=(ALL)       ALL
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 암호 기간 정보 보기
2. 암호 만료 14일 전부터 경고하기
3. 암호를 바꾼 뒤 7일 동안 다시 못 바꾸게 하기
4. 그룹 이름을 바꾸기
5. 그룹에서 kim 빼기

<details><summary>답 보기</summary>

1. `chage -l kim`
2. `chage -W 14 kim`
3. `chage -m 7 kim`
4. `groupmod -n devel dev`
5. `gpasswd -d kim dev`

</details>

6. 현재 사용자의 UID 와 그룹 보기
7. 재부팅과 로그인 기록 보기
8. 현재 접속자가 실행 중인 명령까지 보기
9. 암호를 잠그기

<details><summary>답 보기</summary>

6. `id`
7. `last`
8. `w`
9. `passwd -l kim`

</details>

## 기출 스타일 10문제

1. 사용자가 다음 로그인할 때 반드시 암호를 바꾸게 하는 명령은?
   ① chage -l kim ② chage -M 0 -l kim ③ passwd -l kim ④ chage -d 0 kim
2. 접속한 사용자와 그들이 실행 중인 명령, 시스템 부하까지 보여 주는 명령은?
   ① last ② id ③ who ④ w
3. su - kim 과 su kim 의 차이는?
   ① 차이가 없다 ② - 를 붙이면 root 만 쓸 수 있다 ③ - 를 붙이면 kim 의 로그인 환경을 새로 불러온다 ④ - 를 붙이면 암호를 묻지 않는다
4. /etc/sudoers 를 안전하게 편집하는 명령은?
   ① visudo ② vigr ③ sudoedit -l ④ vipw
5. 암호 최대 사용 기간을 90일로 정하는 명령은?
   ① chage -I 90 kim ② chage -m 90 kim ③ chage -W 90 kim ④ chage -M 90 kim
6. sudoers 에서 %dev 가 뜻하는 것은?
   ① dev 사용자 ② dev 그룹 ③ 암호 생략 ④ dev 호스트
7. 내가 sudo 로 실행할 수 있는 명령을 확인하는 것은?
   ① sudo -i ② sudo -k ③ sudo -l ④ sudo -u
8. 접속한 모든 사용자에게 메시지를 보내는 명령은?
   ① write ② wall ③ mesg ④ talk
9. su 와 비교한 sudo 의 장점이 아닌 것은?
   ① 명령별로 허용할 수 있다 ② 실행 기록이 남는다 ③ root 암호를 여러 사람이 알아야 한다 ④ 자기 암호로 쓸 수 있다
10. passwd -S kim 결과에 LK 가 나오면?
   ① 암호가 없는 상태 ② 암호가 설정된 상태 ③ 암호가 만료된 상태 ④ 암호가 잠긴 상태

## 외부 자료

- [chage 설명서](https://man7.org/linux/man-pages/man1/chage.1.html)
- [gpasswd 설명서](https://man7.org/linux/man-pages/man1/gpasswd.1.html)
- [su 설명서](https://man7.org/linux/man-pages/man1/su.1.html)
- [sudoers 설명서](https://man7.org/linux/man-pages/man5/sudoers.5.html)
- [w 설명서](https://man7.org/linux/man-pages/man1/w.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%95%94%ED%98%B8%2C%20%EA%B7%B8%EB%A3%B9%2C%20%EC%A0%91%EC%86%8D%EC%9E%90%20%EB%AA%85%EB%A0%B9)

---

정답: 1 ④ 2 ④ 3 ③ 4 ① 5 ④ 6 ② 7 ③ 8 ② 9 ③ 10 ④

1. 마지막 변경일을 0 으로 만든다. passwd -e 도 같은 효과.
2. who 는 접속자 목록만 보여 준다.
3. - 가 없으면 이전 사용자의 환경변수가 많이 남는다.
4. 저장할 때 문법을 검사한다. vipw 는 passwd, vigr 는 group 파일용.
5. 대문자 M 은 최대, 소문자 m 은 최소.
6. 퍼센트 기호가 그룹을 나타낸다.
7. -i 는 root 의 로그인 셸을 연다.
8. write 는 한 사람에게, mesg 는 받을지 말지를 정한다.
9. root 암호를 나눠 줄 필요가 없는 것이 장점이다.
10. PS 는 설정됨, NP 는 암호 없음.
