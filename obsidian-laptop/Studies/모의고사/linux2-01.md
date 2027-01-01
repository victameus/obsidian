# Day 1 · 파일과 디렉토리 권한

![-rwxr-xr-x 를 세 자리씩 끊어 읽기](img/l01.svg)

![권한을 판단하는 순서: 처음 맞는 칸 하나만 본다](img/m01.svg)

## 권한 핵심 표

| 구분 | 숫자 | 기호 | 위치 | 효과 |
|---|---|---|---|---|
| 읽기 | 4 | r | | 파일 내용 보기, 디렉토리 목록 보기 |
| 쓰기 | 2 | w | | 파일 수정, 디렉토리 안 파일 생성·삭제 |
| 실행 | 1 | x | | 파일 실행, 디렉토리 들어가기(cd) |
| SetUID | 4000 | s | 소유자 x 자리 | 실행하는 동안 소유자 권한 (예: /usr/bin/passwd) |
| SetGID | 2000 | s | 그룹 x 자리 | 실행 시 그룹 권한, 디렉토리면 새 파일이 그 그룹을 물려받음 |
| Sticky | 1000 | t | 기타 x 자리 | 자기 파일만 삭제 가능 (예: /tmp 1777) |

- x 없이 특수권한만 있으면 대문자 S, T 로 보인다.
- chmod u+s, g+s, o+t 또는 chmod 4755, 2755, 1777.

## chown · chgrp · umask

| 명령 | 뜻 |
|---|---|
| chown kim file | 소유자 변경 |
| chown kim:dev file | 소유자와 그룹 변경 |
| chown -R kim dir | 하위까지 |
| chgrp dev file | 그룹만 변경 |
| umask | 현재 값 보기 (보통 0022) |
| umask 027 | 새 파일 640, 새 디렉토리 750 |

- 새 파일 = 666 - umask, 새 디렉토리 = 777 - umask.

## 필수 명령어·옵션 TOP 10

| 명령 | 자주 나오는 옵션 |
|---|---|
| ls | -l 자세히, -a 숨김, -i inode, -R 재귀, -d 디렉토리 자체 |
| find | -name, -type f/d/l, -perm -4000, -user, -size +10M, -mtime -7, -exec cmd {} \; |
| grep | -i 대소문자, -v 제외, -c 개수, -n 줄번호, -r 재귀, -l 파일명만 |
| tar | c 묶기, x 풀기, t 목록, z gzip, j bzip2, J xz, f 파일, C 경로 |
| df | -h 단위, -T 종류, -i inode |
| du | -s 요약, -h 단위, --max-depth=1 |
| ln | 하드 링크, -s 심볼릭 |
| cp | -r 재귀, -p 속성 유지, -a 보관(아카이브) |
| mv | -i 덮어쓰기 확인, -f 강제 |
| chmod | -R 재귀, 숫자·기호 모드 |

## 풀어서 이해하기

- 권한은 세 자리씩 세 묶음이다. 앞에서부터 소유자, 그룹, 기타 순서이고 커널은 **맞는 첫 묶음 하나만** 적용한다. 소유자라면 그룹 권한이 더 넓어도 소유자 칸만 본다.
- 디렉토리에서 r 은 이름 목록 보기, x 는 안으로 들어가기다. 그래서 디렉토리는 보통 r 과 x 를 함께 준다.
- umask 는 더하는 값이 아니라 빼는 값이다. 파일은 실행 권한 없이 666 에서, 디렉토리는 777 에서 시작한다.

## 권한을 판단하는 순서

파일 `-rw-r-----  kim dev  a.txt` 를 여러 사람이 읽으려 할 때를 따라가 보자.

| 사용자 | 적용되는 칸 | 결과 |
|---|---|---|
| kim (소유자) | rw- | 읽기, 쓰기 가능 |
| lee (dev 그룹) | r-- | 읽기만 가능 |
| park (그룹 밖) | --- | 열 수 없음 |
| root | 검사 안 함 | 모두 가능 |

소유자가 아니면 그룹을 보고, 그룹도 아니면 기타를 본다. 권한이 ----rw-rw- 인 파일의 소유자는 기타보다 권한이 적어서 읽지 못한다. 넓은 쪽을 골라 주지 않는다는 점이 함정이다.

## 파일과 디렉토리에서 뜻이 달라진다

| 권한 | 파일 | 디렉토리 |
|---|---|---|
| r | cat 으로 읽기 | ls 로 이름 보기 |
| w | 내용 고치기 | 안에서 파일 만들기, 지우기, 이름 바꾸기 |
| x | 실행하기 | cd 로 들어가기, 안의 파일에 접근하기 |

- 파일이 읽기 전용이어도 디렉토리에 w 와 x 가 있으면 지울 수 있다.
- 디렉토리에 x 가 없으면 안의 파일 권한이 777 이어도 열 수 없다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 파일과 디렉토리를 만들고 umask 를 확인한다

```
$ touch memo.txt; mkdir work; umask
0022
```

**2.** umask 022 라서 파일은 644, 디렉토리는 755 다

```
$ ls -ld memo.txt work
-rw-r--r-- 1 root root    0 Jan  1 16:22 memo.txt
drwxr-xr-x 2 root root 4096 Jan  1 16:22 work
```

**3.** 숫자와 기호 두 방식으로 바꿔 본다

```
$ chmod 750 work; chmod u+x,go-r memo.txt
```

**4.** 결과가 750 과 700 으로 바뀌었다

```
$ ls -ld memo.txt work
-rwx------ 1 root root    0 Jan  1 16:22 memo.txt
drwxr-x--- 2 root root 4096 Jan  1 16:22 work
```

**5.** umask 를 027 로 바꾸면 새로 만드는 것부터 달라진다

```
$ umask 027; touch new.txt; mkdir newdir; ls -ld new.txt newdir
-rw-r----- 1 root root    0 Jan  1 16:22 new.txt
drwxr-x--- 2 root root 4096 Jan  1 16:22 newdir
```

**6.** Sticky(t)와 SetUID(s)를 걸어 본다

```
$ chmod 1777 work; chmod 4755 memo.txt; ls -ld work memo.txt
-rwsr-xr-x 1 root root    0 Jan  1 16:22 memo.txt
drwxrwxrwt 2 root root 4096 Jan  1 16:22 work
```

**7.** 숫자와 기호를 나란히 비교한다

```
$ stat -c '%a %A %U %n' work memo.txt new.txt
1777 drwxrwxrwt root work
4755 -rwsr-xr-x root memo.txt
640 -rw-r----- root new.txt
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 기호 모드로 그룹에 쓰기 권한 더하기
2. 기타 사용자의 모든 권한 없애기
3. 소유자를 kim, 그룹을 dev 로 한 번에 바꾸기
4. 그룹만 dev 로 바꾸기
5. 디렉토리에 Sticky bit 걸기

<details><summary>답 보기</summary>

1. `chmod g+w a.txt`
2. `chmod o= a.txt`
3. `chown kim:dev a.txt`
4. `chgrp dev a.txt`
5. `chmod +t shared`

</details>

6. 실행 파일에 SetUID 걸기
7. 현재 umask 를 기호로 보기
8. 소유자를 하위까지 kim 으로 바꾸기

<details><summary>답 보기</summary>

6. `chmod u+s prog`
7. `umask -S`
8. `chown -R kim dir`

</details>

## 기출 스타일 문제

1. chmod 2755 dir 결과로 옳은 것은?
   ① drwsr-xr-x ② drwxr-sr-x ③ drwxr-xr-t ④ drwxr-Sr-x
2. umask 027 에서 새 파일 권한은?
   ① 750 ② 640 ③ 644 ④ 755
3. 다음 중 Sticky bit 가 설정된 디렉토리의 권한 표시는?
   ① drwxrwxrwx ② drwxrwxrwt ③ drwsrwxrwx ④ drwxrwsrwx
4. 현재 디렉토리 아래에서 7일 이내에 수정된 일반 파일을 찾는 것은?
   ① find . -type f -mtime +7 ② find . -type f -mtime -7 ③ find . -type d -mtime 7 ④ find . -mtime -7 -type l
5. 원본을 지워도 내용이 남는 링크를 만드는 명령은?
   ① ln -s a b ② ln a b ③ cp -s a b ④ link -s a b

## 외부 자료

- [권한 숫자 계산기 (chmod calculator)](https://chmod-calculator.com/)
- [위키백과: 파일 시스템 권한](https://ko.wikipedia.org/wiki/%ED%8C%8C%EC%9D%BC_%EC%8B%9C%EC%8A%A4%ED%85%9C_%EA%B6%8C%ED%95%9C)
- [ls 설명서](https://man7.org/linux/man-pages/man1/ls.1.html)
- [chmod 설명서](https://man7.org/linux/man-pages/man1/chmod.1.html)
- [chown 설명서](https://man7.org/linux/man-pages/man1/chown.1.html)
- [umask 설명서](https://man7.org/linux/man-pages/man1/umask.1p.html)
- [stat 설명서](https://man7.org/linux/man-pages/man1/stat.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%ED%8C%8C%EC%9D%BC%EA%B3%BC%20%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC%20%EA%B6%8C%ED%95%9C)

---

정답: 1 ② 2 ② 3 ② 4 ② 5 ②

1. 2000 은 SetGID, 그룹 x 자리 s. 2. 666-027 = 640. 3. 기타 x 자리 t. 4. -mtime -7 은 7일 이내. 5. 하드 링크는 inode 를 공유.
