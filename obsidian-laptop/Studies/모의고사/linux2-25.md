# Day 25 · tar

## 옵션

| 옵션 | 뜻 |
|---|---|
| c / x / t | 묶기 / 풀기 / 목록 보기 |
| f | 파일 이름 지정 (바로 뒤에 이름) |
| v | 과정 표시 |
| z / j / J | gzip / bzip2 / xz |
| r | 기존 tar 뒤에 추가 |
| u | 더 새로운 파일만 추가 |
| p | 권한 유지 |
| -C 경로 | 그 디렉토리에서 작업 |
| --exclude=패턴 | 제외 |
| -g 파일 | 증분 백업 기록 |

## 확장자

| 확장자 | 옵션 |
|---|---|
| .tar | 압축 없음 |
| .tar.gz, .tgz | z |
| .tar.bz2 | j |
| .tar.xz | J |

## 예

| 명령 | 뜻 |
|---|---|
| tar cvf a.tar dir | 묶기 |
| tar xvf a.tar -C /data | /data 에 풀기 |
| tar tvf a.tar | 목록 |
| tar zxvf a.tgz | gzip 풀기 |
| tar Jcvf a.tar.xz dir | xz 로 묶기 |
| tar rvf a.tar b.txt | b.txt 추가 |

- r 과 u 는 압축된 tar 에는 쓸 수 없다.

## 기출 스타일 5문제

1. a.tar.xz 를 /data 에 푸는 명령은?
   ① tar zxvf a.tar.xz -C /data ② tar jxvf a.tar.xz -C /data ③ tar Jxvf a.tar.xz -C /data ④ tar Jcvf a.tar.xz -C /data
2. tar 파일을 풀지 않고 내용 목록만 보는 명령은?
   ① tar xvf a.tar ② tar tvf a.tar ③ tar cvf a.tar ④ tar rvf a.tar
3. 기존 a.tar 끝에 b.txt 를 추가하는 명령은?
   ① tar tvf a.tar b.txt ② tar avf a.tar b.txt ③ tar rvf a.tar b.txt ④ tar cvf a.tar b.txt
4. .tar.bz2 로 묶을 때 쓰는 압축 옵션은?
   ① z ② b ③ j ④ J
5. 특정 패턴의 파일을 빼고 묶는 tar 옵션은?
   ① -C ② --exclude ③ -p ④ --remove

---

정답: 1 ③ 2 ② 3 ③ 4 ③ 5 ②

1. J 가 xz, 소문자 j 는 bzip2.
2. t 는 list(목록).
3. c 를 쓰면 기존 파일을 덮어쓴다.
4. z gzip, j bzip2, J xz.
5. 예: --exclude=*.log
