# Day 22 · rpm

![rpm 파일 이름 읽기](img/l22.svg)

![rpm -q 뒤에 붙는 글자](img/m22.svg)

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

## 풀어서 이해하기

- 질의 옵션은 항상 -q 로 시작하고 뒤에 무엇을 볼지를 붙인다. a 전부, i 정보, l 파일 목록, f 파일의 소속, c 설정, d 문서, R 의존성.
- 설치된 패키지는 이름만, 아직 설치 안 한 파일은 p 를 붙이고 파일 경로를 적는다.
- rpm 은 의존성을 해결해 주지 않는다. 필요한 것이 없다고 알려 주고 멈출 뿐이다.
- -V 결과가 비어 있으면 설치 때와 같다는 뜻이다. 설정 파일(c)이 바뀐 것은 정상이다.

## 상황별 rpm

| 상황 | 명령 |
|---|---|
| ls 명령을 실수로 지웠다 | rpm -qf /usr/bin/ls 로 패키지를 찾아 dnf reinstall coreutils |
| 설정 파일이 어디 있는지 모르겠다 | rpm -qc 이름 |
| 사용법 문서를 찾고 싶다 | rpm -qd 이름 |
| 받은 파일이 안전한지 확인 | rpm -K a.rpm (서명 검사) |
| 최근에 무엇이 설치됐나 | rpm -qa --last 의 앞부분 |
| 패키지 파일 안만 꺼내고 싶다 | rpm2cpio a.rpm 을 cpio -idv 로 넘긴다 |

## 검증 결과 글자

| 글자 | 달라진 것 |
|---|---|
| S | 크기 |
| M | 권한, 종류 |
| 5 | 해시 (내용) |
| D | 장치 번호 |
| L | 링크 대상 |
| U, G | 소유자, 그룹 |
| T | 수정 시간 |
| c, d | 설정 파일, 문서 파일 표시 |

/usr/bin 의 실행 파일에서 5 가 나오면 누군가 바꿔치기했을 가능성이 있어 조사해야 한다.

## rpm 데이터베이스

설치 기록은 /var/lib/rpm 에 있다. 깨지면 `rpm --rebuilddb` 로 다시 만든다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 설치된 버전과 전체 개수

```
$ rpm -q bash; rpm -qa | wc -l
bash-5.1.8-9.el9.x86_64
299
```

**2.** 파일이 어느 패키지 것인지 찾는다

```
$ rpm -qf /etc/crontab /usr/bin/ls
crontabs-1.11-27.20190603git.el9.noarch
coreutils-8.32-43.el9.x86_64
```

**3.** 패키지 정보의 앞부분

```
$ rpm -qi bash | head -6
Name        : bash
Version     : 5.1.8
Release     : 9.el9
Architecture: x86_64
Install Date: Fri Nov 13 00:29:43 2026
Group       : Unspecified
```

**4.** 설치된 파일들

```
$ rpm -ql httpd-core | head -4
/etc/httpd/conf
/etc/httpd/conf.d/autoindex.conf
/etc/httpd/conf.d/userdir.conf
/etc/httpd/conf.d/welcome.conf
```

**5.** 그중 설정 파일만

```
$ rpm -qc httpd-core | head -4
/etc/httpd/conf.d/autoindex.conf
/etc/httpd/conf.d/userdir.conf
/etc/httpd/conf.d/welcome.conf
/etc/httpd/conf.modules.d/00-base.conf
```

**6.** 필요한 의존성

```
$ rpm -qR bash | head -3
/usr/bin/sh
config(bash) = 5.1.8-9.el9
filesystem >= 3
```

**7.** 설정을 고친 뒤 검사하면 S(크기) 5(해시) T(시간)가 바뀌었다고 나온다

```
$ echo '# test' >> /etc/httpd/conf/httpd.conf; rpm -V httpd-core | grep httpd.conf
S.5....T.  c /etc/httpd/conf/httpd.conf
```

**8.** 다른 패키지가 쓰고 있으면 지울 수 없다

```
$ rpm -e httpd-core 2>&1 | head -3
error: Failed dependencies:
        httpd-core = 0:2.4.62-18.el9_9.1 is needed by (installed) mod_lua-2.4.62-18.el9_9.1.
        httpd-core = 0:2.4.62-18.el9_9.1 is needed by (installed) httpd-2.4.62-18.el9_9.1.x8
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 자세히, 진행 표시와 함께 설치하기
2. 없으면 설치, 있으면 올리기
3. 이미 있을 때만 올리기
4. 설치된 패키지 전부 보기
5. /usr/bin/ls 가 속한 패키지 찾기

<details><summary>답 보기</summary>

1. `rpm -ivh a.rpm`
2. `rpm -Uvh a.rpm`
3. `rpm -Fvh a.rpm`
4. `rpm -qa`
5. `rpm -qf /usr/bin/ls`

</details>

6. 설치된 파일 목록 보기
7. 설정 파일만 보기
8. 필요한 의존성 보기
9. 변조 여부 검사하기
10. 의존성을 무시하고 지우기

<details><summary>답 보기</summary>

6. `rpm -ql bash`
7. `rpm -qc httpd`
8. `rpm -qR httpd`
9. `rpm -V httpd`
10. `rpm -e --nodeps httpd`

</details>

## 기출 스타일 10문제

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
6. rpm 패키지 파일의 서명과 무결성을 검사하는 명령은?
   ① rpm -qc a.rpm ② rpm -K a.rpm ③ rpm -V a.rpm ④ rpm -F a.rpm
7. rpm -V 결과에 5 가 나왔다면 달라진 것은?
   ① 링크 대상 ② 수정 시간만 ③ 파일 내용(해시) ④ 소유자
8. rpm 데이터베이스가 손상되었을 때 다시 만드는 명령은?
   ① rpm --initdb -e ② rpm -qa --fix ③ rpm --rebuilddb ④ dnf clean
9. 실수로 지운 명령 파일을 되살리는 알맞은 방법은?
   ① 커널을 업데이트한다 ② rpm -qf 로 패키지를 찾아 다시 설치한다 ③ ldconfig 를 실행한다 ④ fsck 를 실행한다
10. rpm -Uvh 와 rpm -ivh 의 차이로 옳은 것은?
   ① -i 는 이전 버전을 지운다 ② 둘은 완전히 같다 ③ -U 는 설치된 것이 없으면 실패한다 ④ -U 는 이전 버전을 지우고 올린다

## 외부 자료

- [rpm 공식 문서](https://rpm.org/documentation.html)
- [rpm 설명서](https://man7.org/linux/man-pages/man8/rpm.8.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20rpm)

---

정답: 1 ③ 2 ④ 3 ③ 4 ③ 5 ④ 6 ② 7 ③ 8 ③ 9 ② 10 ④

1. f 는 file, l 은 list.
2. F 는 freshen. U 는 없으면 새로 설치한다.
3. p 를 붙이면 설치된 DB 가 아니라 파일을 읽는다.
4. 다른 프로그램이 깨질 수 있어 주의한다.
5. 스크립트나 문서처럼 CPU 와 무관한 패키지다.
6. --checksig 와 같다. -V 는 설치된 파일을 검사한다.
7. S 크기, M 권한, U 소유자, T 시간.
8. 기록 위치는 /var/lib/rpm.
9. 파일이 지워져도 DB 에는 기록이 남아 있다.
10. 없을 때는 -U 도 새로 설치한다. 없으면 건너뛰는 것은 -F.
