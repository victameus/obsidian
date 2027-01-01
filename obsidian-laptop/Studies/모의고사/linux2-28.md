# Day 28 · 4주차 정리

## rpm 과 dpkg 대응

| 하는 일 | rpm | dpkg |
|---|---|---|
| 설치 | -ivh | -i |
| 삭제 | -e | -r, -P |
| 전체 목록 | -qa | -l |
| 파일 목록 | -ql | -L |
| 파일의 소속 | -qf | -S |
| 정보 | -qi | -s |

## 압축 확장자 대응

| 확장자 | 푸는 명령 |
|---|---|
| .tar.gz | tar zxvf |
| .tar.bz2 | tar jxvf |
| .tar.xz | tar Jxvf |
| .Z | uncompress |
| .zip | unzip |
| .rpm | rpm -ivh |
| .src.rpm | rpmbuild --rebuild |

## 자주 틀리는 것

| 함정 | 바른 내용 |
|---|---|
| tar fxv a.tar | f 바로 뒤에 파일 이름이 와야 한다 |
| apt update | 목록 갱신일 뿐 업그레이드가 아니다 |
| rpm -U | 없으면 새로 설치한다 |
| rpm -F | 없으면 아무것도 안 한다 |
| gzip a | 원본 a 가 사라지고 a.gz 만 남는다 |

- 커널 패키지는 -U 대신 -i 로 설치해 옛 커널을 남겨 둔다.

## 기출 스타일 5문제

1. 커널 패키지를 rpm -U 대신 -i 로 설치하는 이유는?
   ① 문제가 생기면 옛 커널로 부팅할 수 있게 하려고 ② -U 는 커널에 쓸 수 없기 때문 ③ 의존성을 무시하려고 ④ 설치가 더 빠르기 때문
2. 다음 중 옵션 순서가 잘못되어 동작하지 않는 것은?
   ① tar -c -v -f a.tar dir ② tar cvf a.tar dir ③ tar -cfv a.tar dir ④ tar -cvf a.tar dir
3. 설치된 httpd 패키지의 설정 파일만 보는 명령은?
   ① rpm -qc httpd ② rpm -qa httpd ③ rpm -qd httpd ④ rpm -qR httpd
4. .Z 확장자 파일을 푸는 명령은?
   ① unzip ② bunzip2 ③ unxz ④ uncompress
5. gzip 으로 압축하면서 원본도 남기는 옵션은?
   ① -l ② -9 ③ -k ④ -d

---

정답: 1 ① 2 ③ 3 ① 4 ④ 5 ③

1. -U 는 이전 버전을 지운다.
2. f 바로 뒤가 파일 이름이라 이름이 v 인 파일을 만들고 a.tar 를 찾는다.
3. c 는 config, d 는 문서, R 은 의존성.
4. compress 로 만든 파일이다. gunzip 으로도 풀 수 있다.
5. k 는 keep. -d 는 풀기다.
