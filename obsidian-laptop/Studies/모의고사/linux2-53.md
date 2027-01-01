# Day 53 · 웹 서버 httpd

## 구조

| 항목 | 레드햇 계열 | 우분투 |
|---|---|---|
| 패키지, 서비스 | httpd | apache2 |
| 설정 파일 | /etc/httpd/conf/httpd.conf | /etc/apache2/apache2.conf |
| 추가 설정 | /etc/httpd/conf.d | sites-available, sites-enabled |
| 문서 위치 | /var/www/html | /var/www/html |
| 로그 | /var/log/httpd | /var/log/apache2 |

## httpd.conf 항목

| 항목 | 뜻 |
|---|---|
| Listen 80 | 포트 |
| ServerRoot | 서버 설정 기준 디렉토리 |
| ServerName | 서버 이름 |
| ServerAdmin | 관리자 메일 |
| DocumentRoot | 웹 문서 위치 |
| DirectoryIndex | 기본으로 보여 줄 파일 |
| ErrorLog / CustomLog | 오류 기록 / 접속 기록 |
| User, Group | 실행 계정 |
| KeepAlive | 연결 유지 여부 |
| Options Indexes | 목록 화면 허용 |
| Require all granted | 접근 허용 |

## 명령

| 명령 | 뜻 |
|---|---|
| apachectl configtest, httpd -t | 문법 검사 |
| apachectl graceful | 연결을 끊지 않고 재시작 |
| httpd -l | 포함된 모듈 목록 |
| htpasswd -c 파일 kim | 접속 암호 파일 새로 만들기 |

## 응답 코드

| 코드 | 뜻 |
|---|---|
| 200 | 정상 |
| 301, 302 | 주소 이동 |
| 403 | 권한 없음 |
| 404 | 없는 페이지 |
| 500 | 서버 내부 오류 |
| 503 | 서비스 이용 불가 |

- LAMP 는 Linux, Apache, MySQL, PHP.

## 기출 스타일 5문제

1. httpd.conf 에서 웹 문서가 있는 디렉토리를 정하는 항목은?
   ① ServerName ② ServerRoot ③ DirectoryIndex ④ DocumentRoot
2. 아파치 설정 파일의 문법을 검사하는 명령은?
   ① apachectl configtest ② htpasswd -c ③ apachectl graceful ④ httpd -l
3. 요청한 파일이 서버에 없을 때의 응답 코드는?
   ① 500 ② 404 ③ 302 ④ 403
4. 주소만 입력했을 때 index.html 을 보여 주도록 정하는 항목은?
   ① DocumentRoot ② DirectoryIndex ③ Listen ④ CustomLog
5. 아파치 접속 암호 파일에 사용자를 두 번째로 추가할 때 주의할 점은?
   ① -c 를 꼭 붙여야 한다 ② root 계정으로만 추가된다 ③ -c 를 빼야 기존 파일이 지워지지 않는다 ④ 서버를 삭제해야 한다

---

정답: 1 ④ 2 ① 3 ② 4 ② 5 ③

1. ServerRoot 는 설정과 로그 경로의 기준.
2. httpd -t 와 같다.
3. 403 은 권한 없음.
4. 여러 파일을 적으면 앞에서부터 찾는다.
5. -c 는 파일을 새로 만드는 옵션이다.
