# Day 5 · 링크와 inode

![하드 링크는 같은 inode, 심볼릭 링크는 경로만 기억](img/l05.svg)

![명령마다 inode 가 어떻게 되나](img/m05.svg)

## 하드 링크와 심볼릭 링크

| 항목 | 하드 링크 | 심볼릭 링크 |
|---|---|---|
| 명령 | ln a b | ln -s a b |
| inode | 원본과 같음 | 다름 |
| 원본 삭제 후 | 그대로 읽힘 | 끊어짐 |
| 다른 파일시스템 | 불가 | 가능 |
| 디렉토리 | 불가 | 가능 |
| ls -l 표시 | 링크 수 증가 | l, 이름 -> 원본 |

## inode 에 있는 것과 없는 것

| 있음 | 없음 |
|---|---|
| 종류, 권한, 소유자, 크기 | 파일 이름 |
| 시간 세 가지, 링크 수 | |
| 데이터 블록 위치 | |

- 파일 이름은 디렉토리가 이름과 inode 번호의 짝으로 갖고 있다.
- 링크 수가 0 이 되면 데이터가 지워진다.
- 빈 디렉토리의 링크 수는 2 (자기 이름과 . ).

## 시간 세 가지

| 이름 | 바뀌는 때 | ls 옵션 |
|---|---|---|
| mtime | 내용 수정 | ls -l |
| atime | 읽기 | ls -lu |
| ctime | 권한, 소유자 등 inode 변경 | ls -lc |

- stat file 은 세 시간과 inode 번호를 한 번에 보여 준다.

## 풀어서 이해하기

- 파일의 실체는 inode 이고 이름은 디렉토리에 적힌 꼬리표다. 하드 링크는 같은 실체에 꼬리표를 하나 더 붙이는 것이다.
- rm 은 파일을 지우는 게 아니라 꼬리표를 하나 떼는 일이다. 링크 수가 0 이 되고 연 프로세스도 없을 때 공간이 비워진다.
- inode 번호는 파일시스템마다 따로 매긴다. 그래서 하드 링크는 다른 파티션으로 만들 수 없다.
- 심볼릭 링크의 권한은 항상 rwxrwxrwx 로 보이지만, 실제로 적용되는 것은 원본의 권한이다.

## 링크 수가 늘고 주는 과정

| 명령 | a 의 inode 링크 수 |
|---|---|
| touch a | 1 |
| ln a b | 2 |
| ln -s a c | 2 (심볼릭은 세지 않음) |
| rm a | 1 (b 가 남음) |
| rm b | 0, 데이터 삭제 |

디렉토리의 링크 수는 2 + 하위 디렉토리 개수다. 부모에 적힌 이름 하나, 자기 안의 `.` 하나, 그리고 하위마다 있는 `..` 가 하나씩 더해진다.

## cp, mv, ln 이 inode 에 하는 일

| 명령 | inode |
|---|---|
| cp a b | 새 inode 를 만든다 |
| mv a b (같은 파일시스템) | 그대로, 이름만 바뀐다 |
| mv a /다른파티션 | 복사 후 삭제라 새 inode |
| ln a b | 같은 inode |
| ln -s a b | 링크 파일용 새 inode |

## 상대 경로 심볼릭 링크의 함정

`ln -s data/a.txt /tmp/link` 로 만들면 링크는 /tmp/data/a.txt 를 찾는다. 만든 사람의 위치가 아니라 **링크가 있는 위치**를 기준으로 해석하기 때문이다. 헷갈리면 절대 경로를 쓴다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 원본 하나에 두 가지 링크를 만든다

```
$ echo hello > a; ln a hard; ln -s a soft
```

**2.** a 와 hard 의 inode 번호가 같고 링크 수가 2 다

```
$ ls -li a hard soft
57171587 -rw-r--r-- 2 root root 6 Jan  1 16:22 a
57171587 -rw-r--r-- 2 root root 6 Jan  1 16:22 hard
57171588 lrwxrwxrwx 1 root root 1 Jan  1 16:22 soft -> a
```

**3.** 원본을 지워도 hard 는 읽히고 soft 는 끊어진다

```
$ rm a; cat hard; cat soft
hello
cat: soft: No such file or directory
```

**4.** 같은 이름으로 새로 만들면 soft 는 새 파일을 가리킨다. inode 는 달라졌다

```
$ echo new > a; cat soft; ls -li a hard
new
57171589 -rw-r--r-- 1 root root 4 Jan  1 16:22 a
57171587 -rw-r--r-- 1 root root 6 Jan  1 16:22 hard
```

**5.** 빈 디렉토리는 2, 하위 디렉토리가 생기면 1 늘어난다

```
$ mkdir e; stat -c '링크 수 %h' e; mkdir e/sub; stat -c '링크 수 %h' e
링크 수 2
링크 수 3
```

**6.** 세 시간과 inode 를 한 번에 본다

```
$ stat hard | head -7
  File: hard
  Size: 6               Blocks: 8          IO Block: 4096   regular file
Device: 300044h/3145796d        Inode: 57171587    Links: 1
Access: (0644/-rw-r--r--)  Uid: (    0/    root)   Gid: (    0/    root)
Access: 2027-01-01 16:22:56.421252154 +0000
Modify: 2027-01-01 16:22:56.418252115 +0000
Change: 2027-01-01 16:22:56.420252141 +0000
```

**7.** 링크가 가리키는 곳과 최종 경로

```
$ ln -s /etc/hosts h; readlink h; readlink -f soft
/etc/hosts
/root/w/a
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. a 의 하드 링크 b 만들기
2. a 의 심볼릭 링크 b 만들기
3. inode 번호와 함께 목록 보기
4. 심볼릭 링크가 가리키는 경로 보기
5. 접근 시간을 기준으로 목록 보기

<details><summary>답 보기</summary>

1. `ln a b`
2. `ln -s a b`
3. `ls -li`
4. `readlink b`
5. `ls -lu`

</details>

6. inode 변경 시간을 기준으로 목록 보기
7. inode 번호 1234 인 파일 찾기
8. 세 가지 시간을 한 번에 보기

<details><summary>답 보기</summary>

6. `ls -lc`
7. `find . -inum 1234`
8. `stat a`

</details>

## 기출 스타일 10문제

1. 파일의 inode 에 들어 있지 않은 정보는?
   ① 파일 이름 ② 파일 크기 ③ 권한 ④ 소유자
2. 하드 링크에 대한 설명으로 옳은 것은?
   ① 원본을 지우면 끊어진다 ② 다른 파일시스템에도 만들 수 있다 ③ 원본과 inode 번호가 같다 ④ 디렉토리에 만들 수 있다
3. 파일의 권한만 바꾸었을 때 달라지는 시간은?
   ① atime ② mtime ③ ctime ④ btime
4. 파일 a 에 하드 링크 b 를 만든 뒤 a 를 지우면?
   ① b 로 내용을 계속 읽을 수 있다 ② b 도 함께 지워진다 ③ b 가 끊어진 링크가 된다 ④ b 의 크기가 0 이 된다
5. inode 번호와 세 가지 시간을 한 번에 보여 주는 명령은?
   ① touch ② stat ③ wc ④ file
6. 같은 파일시스템 안에서 mv 로 이름을 바꾸면 inode 번호는?
   ① 새로 만들어진다 ② 두 배가 된다 ③ 바뀌지 않는다 ④ 0 이 된다
7. 하위 디렉토리가 3개 있는 디렉토리의 링크 수는?
   ① 2 ② 4 ③ 3 ④ 5
8. 상대 경로로 만든 심볼릭 링크는 무엇을 기준으로 해석되는가?
   ① 현재 작업 디렉토리 ② 링크를 만든 사람의 홈 ③ 루트 디렉토리 ④ 링크 파일이 있는 디렉토리
9. 어떤 파일의 다른 하드 링크를 모두 찾는 방법은?
   ① ls -a 로 본다 ② readlink 로 본다 ③ file 로 형식을 본다 ④ find 로 같은 inode 번호(-inum)를 찾는다
10. cp a b 를 실행한 뒤 a 를 고치면 b 는?
   ① 함께 바뀐다 ② 링크가 끊어진다 ③ 바뀌지 않는다 ④ 삭제된다

## 외부 자료

- [위키백과: 아이노드](https://ko.wikipedia.org/wiki/%EC%95%84%EC%9D%B4%EB%85%B8%EB%93%9C)
- [ln 설명서](https://man7.org/linux/man-pages/man1/ln.1.html)
- [stat 설명서](https://man7.org/linux/man-pages/man1/stat.1.html)
- [readlink 설명서](https://man7.org/linux/man-pages/man1/readlink.1.html)
- [inode 설명서](https://man7.org/linux/man-pages/man7/inode.7.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EB%A7%81%ED%81%AC%EC%99%80%20inode)

---

정답: 1 ① 2 ③ 3 ③ 4 ① 5 ② 6 ③ 7 ④ 8 ④ 9 ④ 10 ③

1. 이름은 디렉토리에 저장된다.
2. 같은 inode 를 가리키는 이름이 하나 더 생기는 것이다.
3. ctime 은 내용이 아니라 inode 가 바뀐 시간이다.
4. 링크 수가 2 에서 1 로 줄 뿐 데이터는 남는다.
5. file 은 파일 형식을 판별한다.
6. 디렉토리에 적힌 이름만 바뀐다. 다른 파티션으로 옮기면 새로 만들어진다.
7. 2 + 하위 디렉토리 수. 하위마다 .. 이 하나씩 가리킨다.
8. 링크를 옮기면 끊어질 수 있다.
9. find 의 -samefile 옵션도 같은 일을 한다.
10. cp 는 새 inode 와 데이터를 만든다. 하드 링크였다면 함께 바뀐다.
