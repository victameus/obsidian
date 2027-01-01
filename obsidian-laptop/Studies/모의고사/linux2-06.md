# Day 6 · 파일 다루기와 내용 보기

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

## 기출 스타일 5문제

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

---

정답: 1 ③ 2 ③ 3 ③ 4 ② 5 ①

1. -t 구분자, -k 필드 번호, -n 숫자 비교.
2. -f 는 follow.
3. -p 는 parents. -m 은 권한 지정이다.
4. 떨어져 있는 같은 줄은 중복으로 보지 않는다.
5. -d 구분자, -f 필드. -t 와 -k 는 sort 옵션이다.
