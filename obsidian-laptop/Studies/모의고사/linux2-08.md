# Day 8 · 계정 만들기와 지우기

![useradd -m kim 이 하는 일](img/l08.svg)

![퇴사자 계정 정리 순서](img/m08.svg)

## useradd

| 옵션 | 뜻 |
|---|---|
| -u 1500 | UID 지정 |
| -g dev | 기본 그룹 |
| -G wheel,dev | 보조 그룹 |
| -d /data/kim | 홈 디렉토리 경로 |
| -m / -M | 홈 만들기 / 만들지 않기 |
| -s /bin/bash | 로그인 셸 |
| -c "설명" | 설명 |
| -e 2027-12-31 | 계정 만료일 |
| -f 7 | 암호 만료 후 7일 뒤 잠금 |
| -D | 기본값 보기, 바꾸기 |

## usermod

| 옵션 | 뜻 |
|---|---|
| -l new old | 로그인 이름 변경 |
| -d 경로 -m | 홈 변경하고 내용도 이동 |
| -aG wheel | 보조 그룹 추가 |
| -L / -U | 잠금 / 해제 |
| -s | 셸 변경 |
| -e | 만료일 변경 |

## userdel

- `userdel kim` : 계정만 삭제, 홈은 남는다.
- `userdel -r kim` : 홈 디렉토리와 메일까지 삭제.

## 풀어서 이해하기

- 계정은 데이터베이스가 아니라 글자 파일 몇 개다. useradd 는 그 파일들에 줄을 추가하고 홈을 만들어 주는 도구다.
- 레드햇 계열은 기본으로 홈을 만들고, 데비안 계열의 useradd 는 -m 이 있어야 만든다.
- UID 는 1000 부터가 일반 사용자, 그 아래는 시스템 계정이다. 기준값은 /etc/login.defs 에 있다.
- usermod -L 은 shadow 의 해시 앞에 느낌표를 붙인다. 암호가 절대 맞지 않게 만드는 방식이라 풀면 원래대로 돌아온다.

## 퇴사자 계정 처리

바로 지우면 파일의 주인이 사라져 찾기 어렵다. 보통 이렇게 한다.

1. `usermod -L kim` 으로 암호를 잠근다.
2. `usermod -s /sbin/nologin kim` 으로 셸을 막는다. 공개키 로그인까지 막기 위해서다.
3. `usermod -e 1 kim` 으로 계정을 만료시킨다.
4. `crontab -u kim -l` 로 남은 예약 작업을 확인한다.
5. 자료를 옮긴 뒤 `userdel -r kim` 으로 지운다.

암호 잠금만으로는 ssh 키 로그인이 막히지 않는다는 점이 중요하다.

## UID 범위 (레드햇 계열)

| UID | 대상 |
|---|---|
| 0 | root |
| 1~200 | 고정된 시스템 계정 |
| 201~999 | 패키지가 만드는 시스템 계정 |
| 1000~60000 | 일반 사용자 |

`useradd -r` 은 시스템 계정을 만든다. 서비스 전용 계정은 보통 홈 없이 nologin 셸로 만든다.

## 여러 명 한꺼번에

`for u in a1 a2 a3; do useradd $u; done` 처럼 반복하거나, passwd 형식의 파일을 `newusers 파일` 로 한 번에 등록한다. 암호는 `이름:암호` 를 chpasswd 에 넘긴다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 계정을 만들면 passwd 와 group 에 한 줄씩 생긴다

```
$ useradd -u 1500 -c 'Kim' -s /bin/bash kim; tail -1 /etc/passwd; tail -1 /etc/group
kim:x:1500:1500:Kim:/home/kim:/bin/bash
kim:x:1500:
```

**2.** /etc/skel 의 파일이 홈에 그대로 복사됐다

```
$ ls -A /etc/skel; ls -A /home/kim
.bash_logout
.bash_profile
.bashrc
.bash_logout
.bash_profile
.bashrc
```

**3.** 잠그면 해시 앞에 느낌표가 붙는다

```
$ echo 'kim:Test-pass1' | chpasswd; usermod -L kim; cut -d: -f2 /etc/shadow | tail -1 | cut -c1-6
!$6$9R
```

**4.** 풀면 느낌표가 사라진다

```
$ usermod -U kim; cut -d: -f2 /etc/shadow | tail -1 | cut -c1-6
$6$9Re
```

**5.** -aG 로 두 그룹을 더한다

```
$ groupadd dev; usermod -aG dev,wheel kim; id kim
uid=1500(kim) gid=1500(kim) groups=1500(kim),10(wheel),1501(dev)
```

**6.** -a 없이 쓰면 wheel 에서 빠져 버린다

```
$ usermod -G dev kim; id kim
uid=1500(kim) gid=1500(kim) groups=1500(kim),1501(dev)
```

**7.** 로그인 이름만 바뀌고 홈 경로는 그대로다

```
$ usermod -l lee kim; tail -1 /etc/passwd
lee:x:1500:1500:Kim:/home/kim:/bin/bash
```

**8.** useradd 기본값

```
$ useradd -D
GROUP=100
HOME=/home
INACTIVE=-1
EXPIRE=
SHELL=/bin/bash
SKEL=/etc/skel
CREATE_MAIL_SPOOL=yes
```

**9.** 계정만 지우면 홈이 남고 소유자가 숫자로 보인다

```
$ userdel lee; ls -ld /home/kim
drwx------ 2 1500 kim 4096 Jan  1 16:23 /home/kim
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. UID 를 2000 으로 지정해 만들기
2. 홈 디렉토리 없이 만들기
3. 기본 그룹을 dev 로 지정해 만들기
4. 로그인 셸을 바꾸기
5. 보조 그룹을 더하기

<details><summary>답 보기</summary>

1. `useradd -u 2000 kim`
2. `useradd -M kim`
3. `useradd -g dev kim`
4. `usermod -s /bin/zsh kim`
5. `usermod -aG dev kim`

</details>

6. 계정 잠그기
7. 계정 잠금 풀기
8. 계정과 홈을 함께 지우기
9. 계정 만료일 정하기

<details><summary>답 보기</summary>

6. `usermod -L kim`
7. `usermod -U kim`
8. `userdel -r kim`
9. `usermod -e 2027-12-31 kim`

</details>

## 기출 스타일 10문제

1. 계정과 함께 홈 디렉토리와 메일함까지 지우는 명령은?
   ① userdel kim ② userdel -r kim ③ usermod -d kim ④ userdel -f home kim
2. 로그인 이름을 kim 에서 lee 로 바꾸는 명령은?
   ① usermod -n lee kim ② useradd -l lee kim ③ usermod -l kim lee ④ usermod -l lee kim
3. useradd 의 기본 설정값을 보는 명령은?
   ① useradd -D ② useradd -d ③ useradd -g ④ useradd -l
4. 홈 디렉토리 경로를 바꾸면서 기존 파일도 옮기는 usermod 옵션은?
   ① -h 새경로 ② -m 새경로 -s ③ -d 새경로 ④ -d 새경로 -m
5. 2027년 12월 31일에 만료되는 계정을 만드는 명령은?
   ① useradd -u 2027-12-31 kim ② useradd -d 2027-12-31 kim ③ useradd -e 2027-12-31 kim ④ useradd -f 2027-12-31 kim
6. usermod -L 로 계정을 잠가도 막히지 않는 로그인 방식은?
   ① 암호를 쓰는 ssh 로그인 ② su 로 암호를 입력하는 전환 ③ 암호를 쓰는 콘솔 로그인 ④ ssh 공개키 로그인
7. 시스템 계정을 만드는 useradd 옵션은?
   ① -m ② -s ③ -n ④ -r
8. 이름:암호 형식의 입력으로 여러 계정의 암호를 한 번에 바꾸는 명령은?
   ① chage ② chpasswd ③ vipw ④ passwd -S
9. usermod -l lee kim 을 실행한 뒤 바뀌지 않는 것은?
   ① /etc/passwd 의 첫 필드 ② /etc/shadow 의 첫 필드 ③ 홈 디렉토리 경로 ④ 로그인 이름
10. 레드햇 계열에서 일반 사용자에게 처음 배정되는 UID 는?
   ① 1000 ② 0 ③ 500 ④ 100

## 외부 자료

- [useradd 설명서](https://man7.org/linux/man-pages/man8/useradd.8.html)
- [usermod 설명서](https://man7.org/linux/man-pages/man8/usermod.8.html)
- [userdel 설명서](https://man7.org/linux/man-pages/man8/userdel.8.html)
- [login.defs 설명서](https://man7.org/linux/man-pages/man5/login.defs.5.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EA%B3%84%EC%A0%95%20%EB%A7%8C%EB%93%A4%EA%B8%B0%EC%99%80%20%EC%A7%80%EC%9A%B0%EA%B8%B0)

---

정답: 1 ② 2 ④ 3 ① 4 ④ 5 ③ 6 ④ 7 ④ 8 ② 9 ③ 10 ①

1. 옵션이 없으면 홈 디렉토리가 남는다.
2. 새 이름이 먼저, 기존 이름이 나중이다.
3. /etc/default/useradd 내용을 보여 준다. 소문자 -d 는 홈 경로 지정.
4. -d 만 쓰면 경로만 바뀌고 파일은 그대로다.
5. -e 는 expire, -f 는 암호 만료 뒤 유예 일수.
6. 암호 해시만 무효로 만들기 때문이다. 셸을 nologin 으로 바꾸거나 계정을 만료시킨다.
7. 1000 미만의 UID 가 배정된다.
8. 스크립트에서 계정을 많이 만들 때 쓴다.
9. 홈까지 옮기려면 -d 새경로 -m 을 따로 쓴다.
10. 예전 버전은 500 부터였다. /etc/login.defs 의 UID_MIN 이 정한다.
