# Day 7 · 1주차 정리와 파일 속성

![보호 수단 세 가지 비교](img/l07.svg)

![접근이 거부될 때 확인 순서](img/m07.svg)

## chattr, lsattr

| 명령 | 뜻 |
|---|---|
| chattr +i file | 수정, 삭제, 이름 변경 금지 (root 도) |
| chattr +a file | 추가만 가능 (로그 보호) |
| chattr -i file | 해제 |
| lsattr file | 속성 보기 |

## ACL

| 명령 | 뜻 |
|---|---|
| getfacl file | ACL 보기 |
| setfacl -m u:kim:rw file | kim 에게 rw |
| setfacl -m g:dev:r file | dev 그룹에 r |
| setfacl -x u:kim file | kim 항목 제거 |
| setfacl -b file | 모두 제거 |

- ACL 이 있으면 ls -l 권한 끝에 + 가 붙는다.

## 1주차 헷갈리는 짝

| 짝 | 구분 |
|---|---|
| chmod / chown / chgrp | 권한 / 소유자 / 그룹 |
| s / S | 실행 권한 있음 / 없음 |
| -mtime -7 / +7 | 이내 / 이전 |
| mtime / ctime | 내용 / inode |
| which / whereis | 실행 파일 / 매뉴얼까지 |
| df / du | 파일시스템 / 디렉토리 |

## 풀어서 이해하기

- 소유자, 그룹, 기타만으로는 "이 사람 한 명만 더" 를 표현할 수 없다. 그럴 때 쓰는 것이 ACL 이다.
- ACL 의 mask 는 사용자와 그룹 항목이 가질 수 있는 최대 권한이다. mask 가 r 이면 rw 를 줘도 실제로는 r 만 된다.
- chattr 는 파일시스템이 지키는 속성이라 root 에게도 통한다. 설정 파일이 안 고쳐질 때 lsattr 를 확인해 보자.

## 1주차 종합 문제: 왜 안 열릴까

kim 이 /srv/data/report.txt 를 열지 못한다. 어디부터 봐야 할까?

| 순서 | 확인 | 명령 |
|---|---|---|
| 1 | 경로의 모든 디렉토리에 x 가 있는가 | namei -l /srv/data/report.txt |
| 2 | 파일의 권한과 소유자 | ls -l report.txt |
| 3 | 내가 그 그룹에 들어 있는가 | id kim |
| 4 | ACL 과 mask | getfacl report.txt |
| 5 | SELinux 가 막는가 | ls -Z, getenforce |

파일만 보고 777 로 바꾸는 것은 나쁜 습관이다. 대부분 1번이나 3번이 원인이다. 그룹에 새로 넣었다면 다시 로그인해야 적용된다.

## ACL 계산 연습

| 항목 | 설정 | mask | 실제 권한 |
|---|---|---|---|
| user:kim | rwx | r-x | r-x |
| group:dev | rw- | r-x | r-- |
| user:: (소유자) | rw- | 해당 없음 | rw- |
| other:: | r-- | 해당 없음 | r-- |

mask 는 이름이 적힌 사용자와 모든 그룹 항목에만 적용되고, 소유자와 기타에는 적용되지 않는다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** kim 에게만 읽기와 쓰기를 더 준다

```
$ useradd kim; touch a; chmod 640 a; setfacl -m u:kim:rw a
```

**2.** 권한 끝에 + 가 생겼고 mask 가 rw 다

```
$ ls -l a; getfacl a
-rw-rw----+ 1 root root 0 Jan  1 16:23 a
# file: a
# owner: root
# group: root
user::rw-
user:kim:rw-
group::r--
mask::rw-
other::---
```

**3.** mask 를 r 로 낮추면 kim 의 실제 권한이 읽기로 줄어든다

```
$ setfacl -m m::r a; getfacl a | grep kim
user:kim:rw-    #effective:r--
```

**4.** ACL 을 지우면 + 도 사라진다

```
$ setfacl -b a; ls -l a
-rw-r----- 1 root root 0 Jan  1 16:23 a
```

**5.** shadow 는 일반 사용자가 읽지 못한다

```
$ su kim -c 'cat /etc/shadow' 2>&1
cat: /etc/shadow: Permission denied
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 파일의 ACL 보기
2. kim 에게 읽기만 추가 허용하기
3. kim 의 ACL 항목만 지우기
4. ACL 을 모두 지우기
5. 추가만 되고 수정은 안 되게 하기

<details><summary>답 보기</summary>

1. `getfacl a`
2. `setfacl -m u:kim:r a`
3. `setfacl -x u:kim a`
4. `setfacl -b a`
5. `chattr +a log`

</details>

6. 아무도 수정, 삭제 못 하게 하기
7. chattr 속성 확인하기
8. 실행 파일의 위치를 PATH 에서 찾기

<details><summary>답 보기</summary>

6. `chattr +i conf`
7. `lsattr conf`
8. `which ls`

</details>

## 기출 스타일 10문제

1. root 도 지울 수 없게 파일을 잠그는 명령은?
   ① chmod 000 file ② lsattr -i file ③ chattr +a file ④ chattr +i file
2. 파일에 내용을 덧붙이는 것만 허용하는 속성은?
   ① i ② a ③ t ④ s
3. ls -l 권한 표시 끝에 + 가 붙어 있다면?
   ① 읽기 전용이다 ② ACL 이 설정되어 있다 ③ 파일이 압축되어 있다 ④ SetUID 가 설정되어 있다
4. 사용자 kim 에게만 읽기와 쓰기를 추가로 허용하는 명령은?
   ① chmod kim+rw file ② getfacl -m kim:rw file ③ setfacl -m u:kim:rw file ④ setfacl -x u:kim:rw file
5. 파일에 걸린 chattr 속성을 확인하는 명령은?
   ① ls -Z ② getfacl ③ lsattr ④ stat -f
6. ACL 의 mask 가 적용되지 않는 항목은?
   ① 이름이 지정된 그룹 ② 파일 소유자(user::) ③ 소유 그룹 ④ 이름이 지정된 사용자
7. 어떤 사용자를 그룹에 추가했는데 권한이 적용되지 않는다. 가장 먼저 할 일은?
   ① 재부팅한다 ② 그 사용자가 다시 로그인하게 한다 ③ 그룹을 지운다 ④ 파일을 777 로 바꾼다
8. 경로에 있는 모든 디렉토리의 권한을 한 번에 보여 주는 명령은?
   ① namei -l ② ls -R ③ stat -f ④ tree -d
9. user:kim:rwx 이고 mask::r-- 일 때 kim 의 실제 권한은?
   ① r-- ② rwx ③ --- ④ rw-
10. 디렉토리에 기본 ACL 을 걸어 새 파일에도 이어지게 하는 명령은?
   ① setfacl -x u:kim dir ② getfacl -d dir ③ setfacl -d -m u:kim:rw dir ④ setfacl -b dir

## 외부 자료

- [getfacl 설명서](https://man7.org/linux/man-pages/man1/getfacl.1.html)
- [setfacl 설명서](https://man7.org/linux/man-pages/man1/setfacl.1.html)
- [chattr 설명서](https://man7.org/linux/man-pages/man1/chattr.1.html)
- [lsattr 설명서](https://man7.org/linux/man-pages/man1/lsattr.1.html)
- [acl 설명서](https://man7.org/linux/man-pages/man5/acl.5.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%201%EC%A3%BC%EC%B0%A8%20%EC%A0%95%EB%A6%AC%EC%99%80%20%ED%8C%8C%EC%9D%BC%20%EC%86%8D%EC%84%B1)

---

정답: 1 ④ 2 ② 3 ② 4 ③ 5 ③ 6 ② 7 ② 8 ① 9 ① 10 ③

1. i 는 immutable. chmod 000 은 root 에게 통하지 않는다.
2. chattr +a. 로그 파일 보호에 쓴다.
3. getfacl 로 확인한다.
4. -m 은 수정, -x 는 제거.
5. chattr 로 바꾸고 lsattr 로 본다.
6. 소유자와 기타에는 mask 가 영향을 주지 않는다.
7. 그룹 목록은 로그인할 때 정해진다. newgrp 로 바로 적용할 수도 있다.
8. 중간 디렉토리의 x 권한이 없는 곳을 찾을 때 쓴다.
9. 둘 다 허용된 것만 남는다. getfacl 에 effective 로 표시된다.
10. d 는 default. 이후 만들어지는 파일이 물려받는다.
