# Day 4 · chmod 기호 모드와 특수권한

![SetUID 가 걸린 4755](img/l04.svg)

![특수 권한 세 가지가 하는 일](img/m04.svg)

## 기호 모드

| 부분 | 값 |
|---|---|
| 대상 | u 소유자, g 그룹, o 기타, a 모두 |
| 연산 | + 추가, - 제거, = 지정 |
| 권한 | r, w, x, s, t, X |

| 예 | 결과 |
|---|---|
| chmod u+x a | 소유자에 실행 추가 |
| chmod go-w a | 그룹, 기타의 쓰기 제거 |
| chmod o= a | 기타 권한 모두 제거 |
| chmod u=rw,go=r a | 644 |
| chmod -R a+X dir | 디렉토리에만 x 추가 (이미 x 가 있는 파일 포함) |

## 특수권한이 보이는 모습

| 모드 | 표시 |
|---|---|
| 4755 | -rwsr-xr-x |
| 4644 | -rwSr--r-- |
| 2755 | -rwxr-sr-x |
| 1777 | drwxrwxrwt |
| 1776 | drwxrwxrwT |

## 디렉토리 권한 함정

- r 만 있으면 이름은 보이지만 들어갈 수 없다.
- 파일 삭제는 파일이 아니라 디렉토리의 w, x 권한이 결정한다.
- 파일 권한은 파일 주인과 root 만 바꿀 수 있다. 소유자 변경(chown)은 root 만 한다.

## umask 표

| umask | 파일 | 디렉토리 |
|---|---|---|
| 002 | 664 | 775 |
| 022 | 644 | 755 |
| 027 | 640 | 750 |
| 077 | 600 | 700 |

## 풀어서 이해하기

- 일반 사용자가 자기 암호를 바꾸려면 root 만 쓸 수 있는 /etc/shadow 를 고쳐야 한다. passwd 에 SetUID 가 있어 실행하는 동안만 root 가 된다.
- SetUID 파일은 그만큼 위험하다. 보안 점검에서 `find / -perm -4000` 으로 목록을 확인하는 이유다.
- 공동 디렉토리는 SetGID(새 파일이 같은 그룹을 물려받음)와 Sticky(남의 파일을 못 지움)를 함께 쓴다.
- 대문자 X 는 디렉토리와 이미 실행 가능한 파일에만 x 를 준다. 하위 전체에 권한을 줄 때 안전하다.

## 숫자와 기호 변환 연습

| 기호 | 풀이 | 숫자 |
|---|---|---|
| rwxr-x--x | 4+2+1, 4+1, 1 | 751 |
| rw-rw---- | 4+2, 4+2, 0 | 660 |
| r-xr-xr-x | 4+1, 4+1, 4+1 | 555 |
| rwsr-x--- | SetUID + 750 | 4750 |
| rwxrwsr-t | SetGID + Sticky + 775 | 3775 |
| rw-r-Sr-- | SetGID + 644 | 2644 |

## 공유 디렉토리 만들기

개발팀이 함께 쓰는 /srv/dev 를 만든다고 하자.

1. `groupadd dev` 와 `usermod -aG dev kim` 으로 사람을 그룹에 넣는다.
2. `mkdir /srv/dev; chgrp dev /srv/dev` 로 그룹을 바꾼다.
3. `chmod 3770 /srv/dev` 로 SetGID(2)와 Sticky(1)를 함께 건다.
4. 각자 umask 를 007 로 두면 새 파일을 팀원이 함께 고칠 수 있다.

| 비트 | 이 경우의 역할 |
|---|---|
| SetGID | 누가 만들어도 그룹이 dev |
| Sticky | 남의 파일을 지우지 못함 |
| 기타 0 | 팀 밖에서는 들어오지 못함 |

## SetUID 가 통하지 않는 것

- 셸 스크립트에 SetUID 를 걸어도 리눅스는 무시한다. 보안 때문이다.
- nosuid 로 마운트한 파일시스템에서도 무시된다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 그룹 공유용 디렉토리를 만들고 SetGID 를 건다

```
$ groupadd dev; mkdir team; chgrp dev team; chmod 2770 team
```

**2.** 안에 만든 파일의 그룹이 저절로 dev 가 된다

```
$ ls -ld team; touch team/x; ls -l team/x
drwxrws--- 2 root dev 4096 Jan  1 16:22 team
-rw-r--r-- 1 root dev 0 Jan  1 16:22 team/x
```

**3.** x 없이 SetUID 만 걸면 대문자 S, x 를 더하면 소문자 s

```
$ touch s; chmod 4644 s; ls -l s; chmod u+x s; ls -l s
-rwSr--r-- 1 root root 0 Jan  1 16:22 s
-rwsr--r-- 1 root root 0 Jan  1 16:22 s
```

**4.** -R a+X 는 디렉토리에만 x 를 줬다. 파일 f 는 그대로다

```
$ mkdir -p p/q; touch p/f; chmod 600 p/f; chmod -R a+X p; ls -ld p/q p/f
-rw------- 1 root root    0 Jan  1 16:22 p/f
drwxr-xr-x 2 root root 4096 Jan  1 16:22 p/q
```

**5.** passwd 명령에 걸린 SetUID

```
$ ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root 32656 May 14  2022 /usr/bin/passwd
```

**6.** umask 네 가지의 결과를 한 번에 비교한다

```
$ for m in 002 022 027 077; do umask $m; rm -rf z zd; touch z; mkdir zd; stat -c "$m %a %n" z zd; done
002 664 z
002 775 zd
022 644 z
022 755 zd
027 640 z
027 750 zd
077 600 z
077 700 zd
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. rw-r--r-- 를 숫자로
2. rwxr-x--- 를 숫자로
3. rwsr-xr-x 를 숫자로
4. rwxrws--- 를 숫자로
5. rwxrwxrwt 를 숫자로

<details><summary>답 보기</summary>

1. `644`
2. `750`
3. `4755`
4. `2770`
5. `1777`

</details>

6. umask 027 일 때 새 파일 권한
7. umask 077 일 때 새 디렉토리 권한
8. umask 002 일 때 새 디렉토리 권한
9. rw------- 를 숫자로

<details><summary>답 보기</summary>

6. `640`
7. `700`
8. `775`
9. `600`

</details>

## 기출 스타일 10문제

1. 권한이 -rwSr--r-- 로 보이는 이유는?
   ① 파일이 소켓이다 ② SetUID 는 있지만 소유자 실행 권한이 없다 ③ SetGID 와 실행 권한이 함께 있다 ④ Sticky bit 가 걸렸다
2. chmod u=rw,go=r file 과 같은 명령은?
   ① chmod 644 file ② chmod 640 file ③ chmod 755 file ④ chmod 664 file
3. 디렉토리 안의 파일을 지울 수 있는지 결정하는 것은?
   ① 그 디렉토리의 r 권한만 ② 그 파일의 x 권한 ③ 그 디렉토리의 w, x 권한 ④ 그 파일의 w 권한
4. 새 파일 권한이 600, 새 디렉토리 권한이 700 이 되는 umask 는?
   ① 600 ② 077 ③ 022 ④ 007
5. 디렉토리에 SetGID 를 걸었을 때의 효과는?
   ① 모든 파일이 root 권한으로 실행된다 ② 파일 이름을 바꿀 수 없다 ③ 안에 새로 만든 파일이 디렉토리의 그룹을 물려받는다 ④ 자기 파일만 지울 수 있다
6. rwxrwsr-t 를 숫자로 나타내면?
   ① 2775 ② 3775 ③ 1775 ④ 6775
7. 팀 공유 디렉토리에서 서로의 파일을 지우지 못하게 하면서 그룹은 물려받게 하는 권한은?
   ① 3770 ② 2770 ③ 1770 ④ 4770
8. chmod 660 으로 바꾼 파일을 기호로 쓰면?
   ① r--r----- ② rwxrwx--- ③ rw-rw---- ④ rw-r-----
9. 기호 모드 chmod ug=rx,o= a 와 같은 숫자는?
   ① 440 ② 550 ③ 750 ④ 555
10. 셸 스크립트 파일에 SetUID 를 걸었을 때의 동작은?
   ① 리눅스는 SetUID 를 무시하고 실행한 사람의 권한으로 돈다 ② 그룹 권한으로 돈다 ③ 항상 root 권한으로 돈다 ④ 실행되지 않고 삭제된다

## 외부 자료

- [위키백과: Setuid](https://ko.wikipedia.org/wiki/Setuid)
- [chmod 설명서](https://man7.org/linux/man-pages/man1/chmod.1.html)
- [umask 설명서](https://man7.org/linux/man-pages/man2/umask.2.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20chmod%20%EA%B8%B0%ED%98%B8%20%EB%AA%A8%EB%93%9C%EC%99%80%20%ED%8A%B9%EC%88%98%EA%B6%8C%ED%95%9C)

---

정답: 1 ② 2 ① 3 ③ 4 ② 5 ③ 6 ② 7 ① 8 ③ 9 ② 10 ①

1. 대문자 S 는 특수권한만 있고 x 가 없다는 표시다.
2. rw 는 6, r 은 4.
3. 삭제는 디렉토리 목록을 고치는 일이다.
4. 666 과 777 에서 그룹, 기타 권한을 모두 뺀 값이다.
5. 공동 작업 디렉토리에 chmod g+s 를 쓴다.
6. SetGID 2000 + Sticky 1000 + 775.
7. SetGID 와 Sticky 를 함께 건다.
8. 6 은 4+2, 즉 rw-.
9. 소유자와 그룹이 r-x(5), 기타는 없음(0).
10. 스크립트를 통한 권한 상승을 막기 위해서다.
