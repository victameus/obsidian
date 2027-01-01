# Day 9 · passwd, shadow, group 파일

![/etc/passwd 한 줄의 7필드](img/l09.svg)

![/etc/shadow 한 줄의 9필드](img/m09.svg)

## /etc/passwd (7필드)

`kim:x:1000:1000:Kim:/home/kim:/bin/bash`

| 순서 | 내용 |
|---|---|
| 1 | 로그인 이름 |
| 2 | 암호 자리 (x) |
| 3, 4 | UID, GID |
| 5 | 설명 |
| 6 | 홈 디렉토리 |
| 7 | 로그인 셸 |

## /etc/shadow (9필드)

| 순서 | 내용 |
|---|---|
| 1, 2 | 이름, 암호 해시 |
| 3 | 마지막 변경일 (1970-01-01 부터의 일수) |
| 4 | 최소 사용 일수 |
| 5 | 최대 사용 일수 |
| 6 | 만료 전 경고 일수 |
| 7 | 만료 후 잠기기까지 일수 |
| 8 | 계정 만료일 |
| 9 | 예약 |

- 해시 앞이 $6$ 이면 SHA-512, $5$ 는 SHA-256, $1$ 은 MD5.
- 암호 칸이 ! 또는 * 로 시작하면 암호 로그인 불가.

## /etc/group (4필드)

- 그룹명 : 암호 : GID : 보조 구성원 목록

## 관련 파일

| 파일 | 내용 |
|---|---|
| /etc/login.defs | UID 범위, 암호 기간 기본값 |
| /etc/default/useradd | 홈, 셸 기본값 |
| /etc/shells | 사용할 수 있는 셸 목록 |

- 로그인을 막는 셸: /sbin/nologin, /bin/false. root 의 UID 는 0.

## 풀어서 이해하기

- /etc/passwd 는 누구나 읽을 수 있어야 한다. ls 가 UID 를 이름으로 바꿀 때도 이 파일을 보기 때문이다. 그래서 해시는 root 만 읽는 shadow 로 분리했다.
- shadow 의 날짜는 1970-01-01 부터 센 일수다. `date -d '1970-01-01 +20500 days'` 로 날짜를 알 수 있다.
- UID 가 0 이면 이름과 상관없이 root 다. 점검할 때 UID 0 계정이 하나뿐인지 본다.
- 암호 칸이 비어 있으면 암호 없이 로그인되고, ! 나 * 이면 암호 로그인이 막힌다.

## shadow 한 줄 풀어 보기

`kim:$6$5Qo...:20819:7:90:14:30:21184:`

| 필드 | 값 | 뜻 |
|---|---|---|
| 3 | 20819 | 2027-01-01 에 암호를 바꿈 |
| 4 | 7 | 7일 동안은 다시 바꿀 수 없음 |
| 5 | 90 | 90일 뒤 만료 (2027-04-01) |
| 6 | 14 | 만료 14일 전부터 경고 |
| 7 | 30 | 만료 후 30일 동안은 암호를 바꾸면 로그인 가능 |
| 8 | 21184 | 2028-01-01 에 계정 자체가 만료 |

해시는 `$방식$소금$결과` 세 부분이다. 소금(salt)은 무작위 글자로, 같은 암호라도 사람마다 해시가 달라지게 해서 미리 계산한 표로 맞히는 공격을 막는다.

## 점검 명령 세 가지

| 확인할 것 | 명령 |
|---|---|
| UID 0 이 더 있는가 | awk -F: '$3==0' /etc/passwd |
| 암호가 빈 계정 | awk -F: '$2==""' /etc/shadow |
| 로그인 가능한 계정 | grep 'sh$' /etc/passwd |

- 파일이 서로 맞지 않으면 `pwck` (passwd, shadow), `grpck` (group, gshadow) 로 검사한다.
- pwconv 는 shadow 를 쓰게, pwunconv 는 passwd 로 되돌린다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 계정을 만들고 암호를 넣는다

```
$ useradd kim; echo 'kim:Test-pass1' | chpasswd
```

**2.** root 의 UID 는 0, kim 은 1000

```
$ grep -E '^(root|kim):' /etc/passwd
root:x:0:0:root:/root:/bin/bash
kim:x:1000:1000::/home/kim:/bin/bash
```

**3.** passwd 는 누구나 읽고 shadow 는 아무도 못 읽는다(root 만 예외)

```
$ ls -l /etc/passwd /etc/shadow
-rw-r--r-- 1 root root 875 Jan  1 16:23 /etc/passwd
---------- 1 root root 589 Jan  1 16:23 /etc/shadow
```

**4.** 변경일, 최소, 최대, 경고 순서다

```
$ grep ^kim /etc/shadow | cut -d: -f3-9
20819:0:99999:7:::
```

**5.** UID 가 0 인 계정이 root 하나뿐인지 점검

```
$ awk -F: '$3==0{print $1}' /etc/passwd
root
```

**6.** 로그인하지 않는 시스템 계정이 많다

```
$ awk -F: '$7~/nologin/{n++}END{print n"개 계정이 nologin"}' /etc/passwd
14개 계정이 nologin
```

**7.** 기본값은 여기서 정해진다

```
$ grep -E '^(UID_MIN|UID_MAX|PASS_MAX_DAYS|ENCRYPT_METHOD)' /etc/login.defs
PASS_MAX_DAYS   99999
UID_MIN                  1000
UID_MAX                 60000
ENCRYPT_METHOD SHA512
```

**8.** 쓸 수 있는 셸 목록

```
$ cat /etc/shells
/bin/sh
/bin/bash
/usr/bin/sh
/usr/bin/bash
```

**9.** 변경일 20819 는 오늘 날짜다

```
$ date -d '1970-01-01 +20819 days' +%F
2027-01-01
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. /etc/passwd 에서 홈 디렉토리 필드 번호
2. /etc/passwd 에서 기본 그룹 GID 필드 번호
3. /etc/passwd 에서 로그인 셸 필드 번호
4. /etc/shadow 에서 암호 해시 필드 번호
5. /etc/shadow 에서 마지막 변경일 필드 번호

<details><summary>답 보기</summary>

1. `6번째`
2. `4번째`
3. `7번째`
4. `2번째`
5. `3번째`

</details>

6. /etc/shadow 에서 암호 최대 사용 일수 필드 번호
7. /etc/shadow 에서 계정 만료일 필드 번호

<details><summary>답 보기</summary>

6. `5번째`
7. `8번째`

</details>

## 기출 스타일 10문제

1. /etc/shadow 의 다섯 번째 필드는?
   ① 계정 만료일 ② 만료 전 경고 일수 ③ 암호 최대 사용 일수 ④ 마지막 암호 변경일
2. /etc/shadow 의 암호가 $6$ 으로 시작하면 사용한 해시 방식은?
   ① MD5 ② SHA-512 ③ SHA-256 ④ DES
3. /etc/group 의 네 번째 필드는?
   ① 그룹 암호 ② GID ③ 그룹 관리자 셸 ④ 그룹에 속한 사용자 목록
4. 시스템 계정이 로그인하지 못하게 /etc/passwd 에 지정하는 셸은?
   ① /bin/login ② /bin/sh ③ /etc/shells ④ /sbin/nologin
5. 새 사용자의 UID 범위와 암호 기간 기본값을 정하는 파일은?
   ① /etc/shells ② /etc/skel ③ /etc/securetty ④ /etc/login.defs
6. shadow 의 해시에 소금(salt)을 넣는 이유는?
   ① 암호를 복호화하려고 ② 로그인 속도를 높이려고 ③ 같은 암호라도 해시가 달라지게 하려고 ④ 파일 크기를 줄이려고
7. /etc/passwd 와 /etc/shadow 의 내용이 서로 맞는지 검사하는 명령은?
   ① visudo ② pwck ③ fsck ④ grpck
8. shadow 파일을 사용하도록 암호를 옮기는 명령은?
   ① passwd -S ② pwunconv ③ pwconv ④ chpasswd
9. /etc/passwd 의 암호 칸이 비어 있으면?
   ① 암호 없이 로그인될 수 있어 위험하다 ② 로그인이 막힌다 ③ 계정이 만료된다 ④ root 가 된다
10. shadow 의 일곱 번째 필드가 30 이면?
   ① 30일 뒤 계정이 삭제된다 ② 암호 만료 뒤 30일 동안은 암호를 바꾸고 로그인할 수 있다 ③ 만료 30일 전부터 경고한다 ④ 30일마다 암호를 바꿔야 한다

## 외부 자료

- [위키백과: Passwd](https://ko.wikipedia.org/wiki/Passwd)
- [passwd 설명서](https://man7.org/linux/man-pages/man5/passwd.5.html)
- [shadow 설명서](https://man7.org/linux/man-pages/man5/shadow.5.html)
- [group 설명서](https://man7.org/linux/man-pages/man5/group.5.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20passwd%2C%20shadow%2C%20group%20%ED%8C%8C%EC%9D%BC)

---

정답: 1 ③ 2 ② 3 ④ 4 ④ 5 ④ 6 ③ 7 ② 8 ③ 9 ① 10 ②

1. 3 변경일, 4 최소, 5 최대, 6 경고, 7 유예, 8 만료.
2. $1$ MD5, $5$ SHA-256, $6$ SHA-512.
3. 그룹명:암호:GID:구성원 순서다.
4. /bin/false 도 같은 목적으로 쓴다.
5. 홈 위치와 셸 기본값은 /etc/default/useradd.
6. 미리 계산한 표를 이용한 공격을 어렵게 한다.
7. grpck 은 그룹 파일용.
8. pwunconv 는 반대로 되돌린다.
9. 정상이라면 x 가 있어야 한다.
10. 그 기간이 지나면 계정이 잠긴다.
