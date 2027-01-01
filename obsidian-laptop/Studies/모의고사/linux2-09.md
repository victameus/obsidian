# Day 9 · passwd, shadow, group 파일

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

## 기출 스타일 5문제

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

---

정답: 1 ③ 2 ② 3 ④ 4 ④ 5 ④

1. 3 변경일, 4 최소, 5 최대, 6 경고, 7 유예, 8 만료.
2. $1$ MD5, $5$ SHA-256, $6$ SHA-512.
3. 그룹명:암호:GID:구성원 순서다.
4. /bin/false 도 같은 목적으로 쓴다.
5. 홈 위치와 셸 기본값은 /etc/default/useradd.
