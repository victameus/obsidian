# Day 53 · 웹 서버 httpd

![웹 페이지가 열리기까지](img/l53.svg)

![403 이 나올 때 보는 순서](img/m53.svg)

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

## 풀어서 이해하기

- 403 은 파일은 있는데 못 읽는 것, 404 는 파일이 없는 것이다. 403 이면 파일 권한, 상위 디렉토리의 x 권한, Require 설정, SELinux 를 차례로 본다.
- 고친 뒤에는 반드시 `apachectl configtest` 로 검사하고 graceful 로 적용한다. 문법이 틀린 채 재시작하면 서비스가 멈춘다.
- 1024 아래 포트는 root 만 열 수 있다. httpd 는 root 로 시작해 포트를 연 뒤 apache 계정으로 바꿔 일한다.
- VirtualHost 를 쓰면 서버 한 대로 여러 도메인을 운영한다. 요청에 적힌 이름으로 어느 사이트인지 가른다.

## 가상 호스트

```
<VirtualHost *:80>
  ServerName a.example.com
  DocumentRoot /var/www/a
  ErrorLog logs/a_error.log
  CustomLog logs/a_access.log combined
</VirtualHost>
```

| 방식 | 구분하는 기준 |
|---|---|
| 이름 기반 | 요청의 Host 헤더 (ServerName) |
| IP 기반 | 접속한 IP 주소 |
| 포트 기반 | 접속한 포트 |

## 디렉토리 접근 제어

```
<Directory /var/www/html/secret>
  AuthType Basic
  AuthName "Members"
  AuthUserFile /etc/httpd/passwd
  Require valid-user
</Directory>
```

| Require | 뜻 |
|---|---|
| all granted | 모두 허용 |
| all denied | 모두 거부 |
| ip 192.168.0.0/24 | 이 대역만 |
| valid-user | 암호를 아는 사용자 |

AllowOverride All 이면 디렉토리 안의 .htaccess 파일로도 설정할 수 있다.

## 접속 기록 한 줄 읽기

`1.2.3.4 - kim [02/Jan/2027:10:00:00 +0900] "GET /a.html HTTP/1.1" 200 512 "https://x.com" "Mozilla/5.0"`

| 칸 | 뜻 |
|---|---|
| 1.2.3.4 | 접속한 IP |
| kim | 인증한 사용자 |
| [시각] | 요청 시각 |
| "GET /a.html ..." | 요청 |
| 200 | 응답 코드 |
| 512 | 보낸 바이트 |
| "https://x.com" | 어디서 눌러 왔는지 |
| "Mozilla..." | 브라우저 |

## 403 이 나올 때 순서

파일 권한 → 상위 디렉토리의 x → Require 설정 → DirectoryIndex 파일이 없고 Options Indexes 도 없음 → SELinux (`restorecon -R /var/www`)

## 동시 접속 방식 (MPM)

| 방식 | 구조 |
|---|---|
| prefork | 접속 하나에 프로세스 하나 |
| worker | 프로세스 안에 여러 스레드 |
| event | worker 에 연결 유지 처리를 따로 한 것. 지금 기본 |

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 기본 설정의 핵심 줄

```
$ grep -E '^(Listen|ServerRoot|User|Group|DocumentRoot|ErrorLog|ServerAdmin)' /etc/httpd/conf/httpd.conf
ServerRoot "/etc/httpd"
Listen 80
User apache
Group apache
ServerAdmin root@localhost
DocumentRoot "/var/www/html"
ErrorLog "logs/error_log"
```

**2.** 주소만 입력했을 때 보여 줄 파일

```
$ grep -A1 'IfModule dir_module' /etc/httpd/conf/httpd.conf
<IfModule dir_module>
    DirectoryIndex index.html
```

**3.** 문법 검사 후 서버를 켜고 첫 페이지를 만든다

```
$ echo 'ServerName localhost' >> /etc/httpd/conf/httpd.conf; apachectl configtest 2>&1; httpd 2>/dev/null; sleep 1; echo '<h1>study</h1>' > /var/www/html/index.html
Syntax OK
```

**4.** 정상 응답과 없는 페이지(404)

```
$ curl -s localhost; curl -s -o /dev/null -w '%{http_code}\n' localhost/none
<h1>study</h1>
404
```

**5.** 읽을 수 없는 파일은 403

```
$ echo x > /var/www/html/p.html; chmod 000 /var/www/html/p.html; curl -s -o /dev/null -w '%{http_code}\n' localhost/p.html
403
```

**6.** 시작은 root, 일은 apache 계정이 한다

```
$ ps -eo user,comm | grep httpd | sort | uniq -c
      4 apache   httpd
      1 root     httpd
```

**7.** 요청한 주소와 응답 코드가 기록된다

```
$ awk '{print $7, $9}' /var/log/httpd/access_log
/ 200
/none 404
/p.html 403
```

**8.** 두 번째 사용자는 -c 없이 추가한다

```
$ htpasswd -bc pw kim Test-pass1; htpasswd -b pw lee Test-pass2; cut -d: -f1 pw
Adding password for user kim
Adding password for user lee
kim
lee
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 웹 문서 위치를 정하는 항목
2. 듣는 포트를 정하는 항목
3. 기본으로 보여 줄 파일을 정하는 항목
4. 오류 기록 위치를 정하는 항목
5. 접속 기록 위치를 정하는 항목

<details><summary>답 보기</summary>

1. `DocumentRoot`
2. `Listen`
3. `DirectoryIndex`
4. `ErrorLog`
5. `CustomLog`

</details>

6. 서버 이름을 정하는 항목
7. 설정 기준 디렉토리를 정하는 항목
8. 문법 검사하기
9. 연결을 끊지 않고 다시 읽기

<details><summary>답 보기</summary>

6. `ServerName`
7. `ServerRoot`
8. `apachectl configtest`
9. `apachectl graceful`

</details>

## 기출 스타일 10문제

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
6. 이름 기반 가상 호스트가 사이트를 구분하는 기준은?
   ① 요청에 담긴 Host 이름 ② 파일의 확장자 ③ 접속한 사람의 IP ④ 서버의 MAC 주소
7. 디렉토리마다 .htaccess 로 설정을 바꿀 수 있게 하는 항목은?
   ① Require ② AllowOverride ③ DirectoryIndex ④ Options
8. 접속 기록에서 응답 코드 다음에 나오는 숫자는?
   ① 보낸 데이터 크기(바이트) ② 접속 횟수 ③ 접속 시간(초) ④ 포트 번호
9. 접속 하나를 프로세스 하나가 맡는 아파치 동작 방식은?
   ① prefork ② threaded ③ event ④ worker
10. DirectoryIndex 파일이 없고 목록 표시도 꺼져 있는 디렉토리를 열면 나오는 코드는?
   ① 200 ② 500 ③ 404 ④ 403

## 외부 자료

- [아파치 2.4 한국어 문서](https://httpd.apache.org/docs/2.4/ko/)
- [위키백과: 아파치 HTTP 서버](https://ko.wikipedia.org/wiki/%EC%95%84%ED%8C%8C%EC%B9%98_HTTP_%EC%84%9C%EB%B2%84)
- [위키백과: HTTP 상태 코드](https://ko.wikipedia.org/wiki/HTTP_%EC%83%81%ED%83%9C_%EC%BD%94%EB%93%9C)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%9B%B9%20%EC%84%9C%EB%B2%84%20httpd)

---

정답: 1 ④ 2 ① 3 ② 4 ② 5 ③ 6 ① 7 ② 8 ① 9 ① 10 ④

1. ServerRoot 는 설정과 로그 경로의 기준.
2. httpd -t 와 같다.
3. 403 은 권한 없음.
4. 여러 파일을 적으면 앞에서부터 찾는다.
5. -c 는 파일을 새로 만드는 옵션이다.
6. ServerName 과 비교한다.
7. None 이면 .htaccess 를 무시한다.
8. 기록 형식은 LogFormat 에서 정한다.
9. 메모리를 많이 쓰지만 안정적이다.
10. 디렉토리는 있지만 보여 줄 수 없다는 뜻이다.
