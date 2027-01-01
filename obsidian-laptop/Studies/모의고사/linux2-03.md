# Day 3 · find로 파일 찾기

![find 의 구조와 -mtime 의 방향](img/l03.svg)

![날짜 조건은 24시간 단위의 칸으로 생각한다](img/m03.svg)

## 조건

| 조건 | 뜻 |
|---|---|
| -name "*.txt" | 이름 (대소문자 구분) |
| -iname | 이름 (구분 안 함) |
| -type f, d, l | 파일, 디렉토리, 링크 |
| -size +10M / -10M | 10MB 초과 / 미만 |
| -mtime -7 / +7 | 7일 이내 / 7일보다 오래전 수정 |
| -mmin -30 | 30분 이내 수정 |
| -atime / -ctime | 접근 / inode 변경 기준 |
| -user kim, -group dev | 소유자, 그룹 |
| -nouser | 주인이 없는 파일 |
| -newer a | a 보다 나중에 수정된 파일 |
| -empty | 빈 파일, 빈 디렉토리 |

## -perm 세 가지

| 표기 | 뜻 |
|---|---|
| -perm 644 | 정확히 644 |
| -perm -644 | 644 비트를 모두 포함 |
| -perm /222 | 쓰기 비트가 하나라도 있음 |

## 동작

| 동작 | 뜻 |
|---|---|
| -exec rm {} \; | 찾은 파일마다 실행 |
| -ok rm {} \; | 실행 전에 물어봄 |
| -delete | 바로 삭제 |
| -ls | 자세히 출력 |

- 조건을 나란히 쓰면 그리고(-a), -o 는 또는, ! 는 부정.
- locate 는 미리 만든 DB 를 검색해 빠르다. DB 갱신은 updatedb.
- which 는 PATH 에서 실행 파일을, whereis 는 실행 파일과 매뉴얼 위치를 찾는다.

## 풀어서 이해하기

- 조건은 왼쪽부터 차례로 검사하고 모두 맞아야 동작이 실행된다. -delete 를 조건보다 앞에 쓰면 전부 지워지니 항상 맨 뒤에 둔다.
- -mtime 은 24시간 단위로 버림한다. -mtime -1 은 24시간 이내, -mtime +1 은 48시간 이상 지난 것이다.
- -exec 의 `{}` 자리에 찾은 이름이 들어가고 `\;` 로 끝낸다. `+` 로 끝내면 여러 개를 한 번에 넘겨 더 빠르다.
- 일반 사용자가 / 를 뒤지면 허가 거부가 많이 나온다. `2>/dev/null` 로 에러만 버린다.

## 조건을 조합하는 법

| 하고 싶은 것 | 명령 |
|---|---|
| log 이거나 tmp | find . \( -name "*.log" -o -name "*.tmp" \) |
| txt 가 아닌 파일 | find . -type f ! -name "*.txt" |
| 1MB 이상 10MB 미만 | find . -size +1M -size -10M |
| 두 단계까지만 | find . -maxdepth 2 |
| node_modules 는 건너뛰기 | find . -name node_modules -prune -o -type f -print |

괄호는 셸이 먼저 해석하지 않게 역슬래시를 붙인다. -o 를 쓸 때 괄호를 빠뜨리면 뒤쪽 조건에만 동작이 걸려 결과가 달라진다.

## 날짜 조건 그림으로 이해하기

| 표기 | 잡히는 파일 |
|---|---|
| -mtime 0 | 지난 24시간 안에 수정 |
| -mtime 1 | 24시간 전부터 48시간 전 사이 |
| -mtime -7 | 7일이 안 된 것 |
| -mtime +7 | 8일 이상 된 것 |

## 자주 쓰는 점검 명령

- 디스크가 찼을 때: `find / -xdev -type f -size +500M -exec ls -lh {} \;`
- 누구나 쓸 수 있는 파일: `find / -xdev -type f -perm -0002`
- 주인 없는 파일: `find / -xdev -nouser -o -nogroup`
- -xdev 는 다른 파일시스템으로 넘어가지 않게 한다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 시험용 파일을 만든다. 하나는 10일 전 날짜로, 하나는 12MB 로

```
$ mkdir -p t/sub; touch t/a.log t/b.txt t/sub/c.LOG; touch -d '10 days ago' t/old.log; truncate -s 12M t/big.log
```

**2.** 대소문자를 구분하므로 c.LOG 는 빠진다

```
$ find t -name '*.log'
t/big.log
t/a.log
t/old.log
```

**3.** -iname 과 7일 이내 조건을 함께 쓴다

```
$ find t -iname '*.log' -mtime -7
t/sub/c.LOG
t/big.log
t/a.log
```

**4.** 7일보다 오래된 것만 남는다

```
$ find t -type f -mtime +7
t/old.log
```

**5.** 10MB 를 넘는 파일을 찾아 ls 로 넘긴다

```
$ find t -type f -size +10M -exec ls -lh {} \;
-rw-r--r-- 1 root root 12M Jan  1 16:22 t/big.log
```

**6.** 크기가 0 인 파일만 찾는다

```
$ find t -type f -empty | sort
t/a.log
t/b.txt
t/old.log
t/sub/c.LOG
```

**7.** SetUID 가 걸린 명령들이다

```
$ find /usr/bin -perm -4000 | sort | head -5
/usr/bin/at
/usr/bin/chage
/usr/bin/chfn
/usr/bin/chsh
/usr/bin/crontab
```

**8.** 실행 파일과 관련 파일 위치를 찾는다

```
$ which passwd; whereis passwd
/usr/bin/passwd
passwd: /usr/bin/passwd /etc/passwd
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 이름에 대소문자 구분 없이 찾기
2. 7일보다 오래된 로그를 바로 지우기
3. 빈 디렉토리 찾기
4. kim 이 소유한 파일 찾기
5. 정확히 권한이 777 인 파일 찾기

<details><summary>답 보기</summary>

1. `find . -iname "readme*"`
2. `find /var/log -name "*.log" -mtime +7 -delete`
3. `find . -type d -empty`
4. `find / -user kim`
5. `find / -perm 777`

</details>

6. SetGID 가 포함된 파일 찾기
7. 30분 안에 수정된 파일 찾기
8. a.txt 보다 나중에 수정된 파일 찾기
9. 찾은 txt 파일을 모두 /backup 으로 복사하기

<details><summary>답 보기</summary>

6. `find / -perm -2000`
7. `find . -mmin -30`
8. `find . -newer a.txt`
9. `find . -name "*.txt" -exec cp {} /backup \;`

</details>

## 기출 스타일 10문제

1. find 로 찾은 파일마다 삭제 여부를 물어보고 지우는 것은?
   ① find . -name "*.bak" -exec rm {} \; ② find . -name "*.bak" -print ③ find . -name "*.bak" -delete ④ find . -name "*.bak" -ok rm {} \;
2. 계정이 삭제되어 소유자가 없는 파일을 찾는 find 조건은?
   ① -nouser ② -empty ③ -user none ④ -noowner
3. 쓰기 권한이 소유자, 그룹, 기타 중 하나라도 있는 파일을 찾는 조건은?
   ① -perm 222 ② -perm -222 ③ -perm /222 ④ -perm +w222
4. locate 명령이 검색에 쓰는 데이터베이스를 갱신하는 명령은?
   ① mandb ② locatedb ③ updatedb ④ ldconfig
5. 크기가 100MB 를 넘는 일반 파일을 전체에서 찾는 명령은?
   ① find / -type d -size +100M ② find / -type f -size 100M ③ find / -type f -size +100M ④ find / -type f -size -100M
6. 확장자가 log 이거나 tmp 인 파일을 찾는 올바른 명령은?
   ① find . -name "*.log" -name "*.tmp" ② find . -name "*.log,*.tmp" ③ find . \( -name "*.log" -o -name "*.tmp" \) ④ find . -name "*.log" ! -name "*.tmp"
7. find . -mtime +7 에 해당하는 파일은?
   ① 7번 수정한 파일 ② 정확히 7일 전에 수정한 파일 ③ 수정한 지 8일 이상 된 파일 ④ 7일 이내에 수정한 파일
8. 현재 디렉토리와 그 바로 아래 단계까지만 찾게 하는 옵션은?
   ① -level 2 ② -maxdepth 2 ③ -depth 2 ④ -mindepth 2
9. find 에서 찾은 파일을 모아 한 번에 명령에 넘기는 끝맺음은?
   ① -print {} ② -ok 명령 {} \; ③ -exec 명령 {} + ④ -exec 명령 {} \;
10. 명령이 셸 내장인지 외부 파일인지 알려 주는 명령은?
   ① whereis ② which ③ locate ④ type

## 외부 자료

- [find 예제 모음 (tldr)](https://tldr.inbrowser.app/pages/common/find)
- [명령 뜻 풀어 보기 (explainshell)](https://explainshell.com/explain?cmd=find+.+-type+f+-mtime+%2B7+-delete)
- [find 설명서](https://man7.org/linux/man-pages/man1/find.1.html)
- [locate 설명서](https://man7.org/linux/man-pages/man1/locate.1.html)
- [which 설명서](https://linux.die.net/man/1/which)
- [whereis 설명서](https://man7.org/linux/man-pages/man1/whereis.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20find%EB%A1%9C%20%ED%8C%8C%EC%9D%BC%20%EC%B0%BE%EA%B8%B0)

---

정답: 1 ④ 2 ① 3 ③ 4 ③ 5 ③ 6 ③ 7 ③ 8 ② 9 ③ 10 ④

1. -ok 는 -exec 와 같지만 실행 전에 확인을 받는다.
2. /etc/passwd 에 없는 UID 가 소유한 파일을 찾는다.
3. / 는 하나라도, - 는 전부 포함, 기호가 없으면 정확히 일치.
4. locate 는 DB 를 보므로 방금 만든 파일은 updatedb 후에 보인다.
5. + 는 초과, - 는 미만이다.
6. 조건을 나란히 쓰면 둘 다 만족해야 하므로 아무것도 나오지 않는다.
7. 24시간 단위로 버림해서 7보다 커야 한다.
8. 현재 위치가 0, 바로 안의 항목이 1 단계다.
9. 세미콜론은 파일마다 한 번씩, + 는 묶어서 실행한다.
10. cd 처럼 내장 명령은 which 로 나오지 않는다.
