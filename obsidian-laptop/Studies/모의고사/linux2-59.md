# Day 59 · 회독 5. 패키지와 압축

## 오늘 할 일

- 무료 CBT 1회분, 옵션 표를 안 보고 써 보기.

## 빈출 정리

| 묻는 것 | 답 |
|---|---|
| rpm 설치 | rpm -ivh |
| 파일의 소속 | rpm -qf, dpkg -S |
| 파일 목록 | rpm -ql, dpkg -L |
| 의존성 무시 삭제 | rpm -e --nodeps |
| 저장소 설정 | /etc/yum.repos.d, /etc/apt/sources.list |
| 소스 설치 순서 | configure, make, make install |
| 공유 라이브러리 보기 | ldd |
| gz, bz2, xz | z, j, J |
| 목록만 보기 | tar tvf |
| 푸는 위치 | tar -C |

## 말로 설명해 보기

- rpm -U 와 -F 의 차이
- apt remove 와 purge 의 차이
- 정적 라이브러리와 공유 라이브러리의 차이
- 증분 백업과 차등 백업의 차이

## 기출 스타일 5문제

1. rpm 패키지의 파일이 설치 후 바뀌었는지 검사하는 명령은?
   ① rpm -F httpd ② rpm -V httpd ③ rpm -qi httpd ④ rpm -v httpd
2. 공유 라이브러리의 확장자는?
   ① .ko ② .so ③ .o ④ .a
3. /home 을 /backup/home.tar.gz 로 백업하는 명령은?
   ① tar zxvf /backup/home.tar.gz /home ② tar zcvf /backup/home.tar.gz /home ③ tar jcvf /backup/home.tar.gz /home ④ tar zcvf /home /backup/home.tar.gz
4. 월요일 전체 백업 후 매일 증분 백업했다면 수요일 백업 뒤 복구에 필요한 것은?
   ① 월요일 전체, 화요일 증분, 수요일 증분 ② 수요일 증분만 ③ 월요일 전체와 수요일 증분만 ④ 월요일 전체만
5. 설치된 프로그램을 모두 최신으로 올리는 데비안 계열 순서는?
   ① apt update 후 apt upgrade ② apt upgrade 만 실행 ③ apt install 후 apt update ④ apt clean 후 apt search

---

정답: 1 ② 2 ② 3 ② 4 ① 5 ①

1. 대문자 V 는 verify. 바뀐 항목을 글자로 표시한다.
2. .a 정적 라이브러리, .o 오브젝트, .ko 커널 모듈.
3. 만들 파일 이름이 먼저, 대상이 나중이다.
4. 차등 백업이었다면 월요일 전체와 수요일 것이면 된다.
5. 목록을 먼저 갱신해야 새 버전을 알 수 있다.
