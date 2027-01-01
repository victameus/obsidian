# Day 22 · rpm

## 파일 이름 구조

`httpd-2.4.57-5.el9.x86_64.rpm` : 이름 - 버전 - 릴리스 . 아키텍처

| 아키텍처 | 뜻 |
|---|---|
| x86_64 | 64비트 인텔, AMD |
| i686 | 32비트 |
| aarch64 | 64비트 ARM |
| noarch | 모든 기종 공통 |
| src | 소스 패키지 |

## 설치와 삭제

| 명령 | 뜻 |
|---|---|
| rpm -ivh a.rpm | 설치 (i), 자세히 (v), 진행 표시 (h) |
| rpm -Uvh a.rpm | 업그레이드. 없으면 새로 설치 |
| rpm -Fvh a.rpm | 이미 설치된 경우에만 업그레이드 |
| rpm -e httpd | 삭제 |
| --nodeps | 의존성 무시 |
| --force | 강제 설치 |
| --test | 실제로 하지 않고 검사만 |

## 질의 -q

| 명령 | 뜻 |
|---|---|
| rpm -qa | 설치된 것 전부 |
| rpm -qi 이름 | 정보 |
| rpm -ql 이름 | 파일 목록 |
| rpm -qf /경로 | 이 파일이 속한 패키지 |
| rpm -qc 이름 | 설정 파일 |
| rpm -qd 이름 | 문서 파일 |
| rpm -qR 이름 | 필요한 의존성 |
| rpm -qip a.rpm | 설치 전 파일의 정보 (p) |
| rpm -V 이름 | 변조 여부 검사 |

- -V 결과 글자: S 크기, M 권한, 5 해시, T 시간이 달라짐.

## 기출 스타일 5문제

1. /etc/httpd/conf/httpd.conf 가 어느 패키지에 속하는지 찾는 명령은?
   ① rpm -qa /etc/httpd/conf/httpd.conf ② rpm -ql /etc/httpd/conf/httpd.conf ③ rpm -qf /etc/httpd/conf/httpd.conf ④ rpm -qi /etc/httpd/conf/httpd.conf
2. 이미 설치된 패키지만 업그레이드하고 없으면 설치하지 않는 옵션은?
   ① rpm -e ② rpm -U ③ rpm -i ④ rpm -F
3. 아직 설치하지 않은 rpm 파일의 정보를 보는 명령은?
   ① rpm -ivh a.rpm ② rpm -qa a.rpm ③ rpm -qip a.rpm ④ rpm -qi a.rpm
4. 의존성 검사를 무시하고 패키지를 지우는 명령은?
   ① rpm -r httpd ② rpm -d --nodeps httpd ③ rpm -e --nodeps httpd ④ rpm -e --force httpd
5. 모든 기종에서 설치할 수 있는 rpm 의 아키텍처 표시는?
   ① src ② x86_64 ③ i686 ④ noarch

---

정답: 1 ③ 2 ④ 3 ③ 4 ③ 5 ④

1. f 는 file, l 은 list.
2. F 는 freshen. U 는 없으면 새로 설치한다.
3. p 를 붙이면 설치된 DB 가 아니라 파일을 읽는다.
4. 다른 프로그램이 깨질 수 있어 주의한다.
5. 스크립트나 문서처럼 CPU 와 무관한 패키지다.
