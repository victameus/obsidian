# Day 6 · 파일 다루기와 내용 보기

![로그에서 가장 많은 항목 찾기: 파이프로 이어 붙이는 기본형](img/l06.svg)

![sort 로 모아야 uniq 가 셀 수 있다](img/m06.svg)

## 기본 명령

| 명령 | 옵션 |
|---|---|
| cp | -r 디렉토리, -p 권한과 시간 유지, -i 확인, -a 전부 유지 |
| mv | 이동과 이름 바꾸기 |
| rm | -r 디렉토리, -f 묻지 않음, -i 확인 |
| mkdir | -p 상위까지, -m 700 권한 지정 |
| rmdir | 빈 디렉토리만 삭제 |
| touch | 빈 파일 생성, 시간 변경 (-t 202701061200) |
| file | 파일 형식 판별 |

## 내용 보기

| 명령 | 옵션 |
|---|---|
| cat | -n 줄 번호, -b 빈 줄 빼고 번호 |
| head / tail | -n 20, tail -f 는 추가되는 내용을 계속 표시 |
| more / less | less 는 뒤로 이동 가능 |
| wc | -l 줄, -w 단어, -c 바이트 |
| sort | -n 숫자, -r 역순, -k 필드, -t 구분자, -u 중복 제거 |
| uniq | -c 개수, -d 중복만. 정렬된 입력에만 제대로 동작 |
| cut | -d 구분자, -f 필드, -c 글자 위치 |
| paste / join | 줄끼리 붙이기 / 공통 필드로 합치기 |
| split | -l 100 (100줄씩), -b 10M (크기로) |
| diff / cmp | 줄 단위 비교 / 바이트 단위 비교 |

## 표준 예

- `sort -t: -k3 -n /etc/passwd` : UID 순 정렬
- `cut -d: -f1,7 /etc/passwd` : 계정과 셸

## 풀어서 이해하기

- 파이프를 쓰는 명령은 저마다 한 가지 일만 한다. 여러 개를 이어 붙여 원하는 결과를 만드는 것이 유닉스 방식이다.
- sort 는 기본이 글자 순서라 10 이 9 보다 앞에 온다. 숫자는 꼭 -n 을 붙인다.
- cp 는 기본으로 권한과 시간을 새로 정한다. 백업할 때는 -p 나 -a 를 쓴다.
- less 는 파일을 통째로 읽지 않아 큰 로그도 바로 열린다. /단어 로 검색하고 q 로 나간다.

## 실전: 접속 기록에서 상위 IP 뽑기

웹 서버 기록의 첫 칸이 IP 라면 이렇게 이어 붙인다.

`cut -d' ' -f1 access_log | sort | uniq -c | sort -rn | head -5`

| 단계 | 하는 일 |
|---|---|
| cut -d' ' -f1 | IP 만 남긴다 |
| sort | 같은 IP 를 이웃하게 모은다 |
| uniq -c | 이웃한 같은 줄을 세어 개수를 붙인다 |
| sort -rn | 개수가 큰 것부터 |
| head -5 | 다섯 줄만 |

sort 를 빼면 uniq 가 떨어져 있는 같은 IP 를 따로 센다. 이 순서를 묻는 문제가 자주 나온다.

## sort 옵션 더 보기

| 명령 | 뜻 |
|---|---|
| sort -t: -k3,3n | 세 번째 필드만 숫자로 |
| sort -k2,2 -k3,3nr | 두 번째로 묶고 그 안에서 세 번째를 큰 순으로 |
| sort -h | 1K, 2M 같은 단위를 이해해 정렬 |
| sort -u | 정렬하며 중복 제거 |
| sort -R | 무작위 |

## cp 와 mv 의 안전 옵션

- `-i` 는 덮어쓰기 전에 묻고, `-n` 은 덮어쓰지 않고, `-b` 는 기존 파일을 a~ 로 남긴다.
- `cp -u` 는 원본이 더 새로울 때만 복사한다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 이름, 도시, 점수 세 칸짜리 표를 만든다

```
$ printf 'kim seoul 9\nlee busan 10\npark seoul 2\nchoi daegu 10\n' > p.txt; cat -n p.txt
     1  kim seoul 9
     2  lee busan 10
     3  park seoul 2
     4  choi daegu 10
```

**2.** 글자 순서라 10 이 2 보다 앞에 온다

```
$ sort -k3 p.txt
choi daegu 10
lee busan 10
park seoul 2
kim seoul 9
```

**3.** -n 으로 숫자 비교, -r 로 큰 것부터

```
$ sort -k3 -n -r p.txt
lee busan 10
choi daegu 10
kim seoul 9
park seoul 2
```

**4.** 도시별 사람 수 세기

```
$ cut -d' ' -f2 p.txt | sort | uniq -c | sort -rn
      2 seoul
      1 daegu
      1 busan
```

**5.** 줄 수, 그리고 줄과 단어와 바이트

```
$ wc -l p.txt; wc -lwc /etc/passwd
4 p.txt
 18  30 838 /etc/passwd
```

**6.** 앞 두 줄과 세 번째 줄부터 끝까지

```
$ head -2 p.txt; echo ---; tail -n +3 p.txt
kim seoul 9
lee busan 10
---
park seoul 2
choi daegu 10
```

**7.** 두 줄씩 나눴다가 옆으로 붙이기

```
$ split -l 2 p.txt part_; ls part_*; paste -d, part_aa part_ab
part_aa
part_ab
kim seoul 9,park seoul 2
lee busan 10,choi daegu 10
```

**8.** 셸별 계정 수를 많은 순서로

```
$ cut -d: -f7 /etc/passwd | sort | uniq -c | sort -rn | head -3
     11 /sbin/nologin
      3 /usr/sbin/nologin
      1 /sbin/shutdown
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 줄 수만 세기
2. 마지막 20줄 보기
3. 연속으로 중복된 줄의 개수 세기
4. 숫자 크기 순으로 정렬하기
5. 콜론으로 나눈 세 번째 필드만 보기

<details><summary>답 보기</summary>

1. `wc -l a.txt`
2. `tail -n 20 a.txt`
3. `uniq -c a.txt`
4. `sort -n a.txt`
5. `cut -d: -f3 a.txt`

</details>

6. 권한과 시간을 유지하며 디렉토리 복사하기
7. 상위 디렉토리까지 한 번에 만들기
8. 두 파일의 다른 줄 비교하기
9. 100줄씩 나누어 저장하기
10. 파일의 수정 시간을 지금으로 바꾸기

<details><summary>답 보기</summary>

6. `cp -a src dst`
7. `mkdir -p a/b/c`
8. `diff a.txt b.txt`
9. `split -l 100 a.txt`
10. `touch a.txt`

</details>

## 기출 스타일 10문제

1. /etc/passwd 를 UID 숫자 순서로 정렬하는 명령은?
   ① sort -t3 -k: /etc/passwd ② sort -k3 /etc/passwd ③ sort -t: -k3 -n /etc/passwd ④ sort -d: -f3 /etc/passwd
2. 로그 파일에 새로 추가되는 내용을 실시간으로 보는 명령은?
   ① head -f ② cat -n ③ tail -f ④ less -N
3. 중간 디렉토리가 없어도 a/b/c 를 한 번에 만드는 명령은?
   ① mkdir -a a/b/c ② mkdir -m a/b/c ③ mkdir -p a/b/c ④ mkdir -r a/b/c
4. uniq 를 쓰기 전에 보통 sort 를 먼저 하는 이유는?
   ① uniq 가 줄을 뒤집기 때문 ② uniq 는 이웃한 줄끼리만 비교하기 때문 ③ uniq 는 파일을 직접 읽지 못하기 때문 ④ uniq 는 숫자만 처리하기 때문
5. /etc/passwd 에서 계정 이름만 뽑는 명령은?
   ① cut -d: -f1 /etc/passwd ② cut -t: -k1 /etc/passwd ③ cut -f: -d1 /etc/passwd ④ cut -c1 /etc/passwd
6. du -h 의 결과를 크기 순으로 정렬하기에 알맞은 명령은?
   ① sort -d ② sort -k1 ③ sort -n ④ sort -h
7. 로그에서 IP 별 접속 수를 세는 순서로 옳은 것은?
   ① cut, uniq -c, sort -u ② uniq -c, sort, cut ③ sort, cut, head, uniq ④ cut, sort, uniq -c, sort -rn
8. tail -n +3 a.txt 의 뜻은?
   ① 세 줄을 더한 뒤 출력 ② 마지막 세 줄 출력 ③ 앞의 세 줄 출력 ④ 세 번째 줄부터 끝까지 출력
9. 원본이 더 새로울 때만 복사하는 cp 옵션은?
   ① -f ② -u ③ -i ④ -p
10. 두 파일의 같은 번째 줄을 옆으로 이어 붙이는 명령은?
   ① paste ② split ③ join ④ cat

## 외부 자료

- [텍스트 처리 명령 정리 (TLDP)](https://tldp.org/LDP/abs/html/textproc.html)
- [cp 설명서](https://man7.org/linux/man-pages/man1/cp.1.html)
- [sort 설명서](https://man7.org/linux/man-pages/man1/sort.1.html)
- [uniq 설명서](https://man7.org/linux/man-pages/man1/uniq.1.html)
- [cut 설명서](https://man7.org/linux/man-pages/man1/cut.1.html)
- [wc 설명서](https://man7.org/linux/man-pages/man1/wc.1.html)
- [tail 설명서](https://man7.org/linux/man-pages/man1/tail.1.html)
- [split 설명서](https://man7.org/linux/man-pages/man1/split.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%ED%8C%8C%EC%9D%BC%20%EB%8B%A4%EB%A3%A8%EA%B8%B0%EC%99%80%20%EB%82%B4%EC%9A%A9%20%EB%B3%B4%EA%B8%B0)

---

정답: 1 ③ 2 ③ 3 ③ 4 ② 5 ① 6 ④ 7 ④ 8 ④ 9 ② 10 ①

1. -t 구분자, -k 필드 번호, -n 숫자 비교.
2. -f 는 follow.
3. -p 는 parents. -m 은 권한 지정이다.
4. 떨어져 있는 같은 줄은 중복으로 보지 않는다.
5. -d 구분자, -f 필드. -t 와 -k 는 sort 옵션이다.
6. 900K 와 1.2G 같은 단위를 이해한다. -n 은 숫자만 본다.
7. uniq 앞에 반드시 sort 가 와야 한다.
8. + 가 없으면 마지막 3줄이다.
9. update 의 줄임. -p 는 권한과 시간을 유지한다.
10. join 은 공통 필드의 값이 같은 줄끼리 합친다.
