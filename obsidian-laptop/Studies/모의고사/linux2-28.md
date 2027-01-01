# Day 28 · 4주차 정리

![tar 의 f 는 마지막에](img/l28.svg)

![배포판 계열과 패키지 도구](img/m28.svg)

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

## 풀어서 이해하기

- 패키지 문제는 "무엇을 묻는가" 를 먼저 가른다. 파일로 패키지를 찾으면 f 또는 S, 패키지로 파일을 찾으면 l 또는 L.
- 압축 문제는 확장자를 먼저 본다. gz 는 z, bz2 는 j, xz 는 J. 대소문자를 바꾼 보기가 단골 함정이다.
- 설치 도구 문제는 배포판을 먼저 본다. 레드햇은 rpm 과 dnf, 데비안은 dpkg 와 apt, 수세는 zypper.

## 4주차 종합 문제

**상황 1.** `ifconfig: command not found` 가 나왔다. 레드햇 계열에서 어떻게 해결할까?

`dnf provides "*/ifconfig"` 로 net-tools 패키지임을 찾고 `dnf install net-tools` 로 설치한다.

**상황 2.** nginx 를 소스로 설치했는데 rpm -qa 에 보이지 않는다.

정상이다. rpm DB 는 rpm 으로 설치한 것만 기록한다. 지우려면 소스 디렉토리에서 make uninstall 을 하거나 --prefix 로 지정한 디렉토리를 지운다.

**상황 3.** a.src.rpm 을 받았다. 바로 설치해도 될까?

소스 패키지라 `rpm -ivh` 를 하면 ~/rpmbuild 에 소스만 풀린다. `rpmbuild --rebuild a.src.rpm` 으로 바이너리 rpm 을 만든 뒤 설치한다.

**상황 4.** tar.gz 를 풀었더니 현재 디렉토리에 파일이 쏟아졌다.

풀기 전에 `tar tzf` 로 확인하지 않아서다. `tar tzf a.tgz` 의 목록을 `xargs rm` 에 넘기면 정리할 수 있지만, 같은 이름의 원래 파일까지 지우지 않게 주의한다.

## 배포판 계열표

| 계열 | 배포판 | 패키지 |
|---|---|---|
| 레드햇 | RHEL, CentOS, Rocky, Alma, 페도라, 오라클 | rpm |
| 데비안 | 데비안, 우분투, 민트, 칼리 | deb |
| 수세 | SLES, openSUSE | rpm |
| 슬랙웨어 | 슬랙웨어 | tgz |
| 아치 | 아치, 만자로 | pkg.tar.zst |
| 젠투 | 젠투 | 소스 (emerge) |

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** f 바로 뒤의 v 를 파일 이름으로 받아들여 v 가 생겼다

```
$ touch x; tar -cfv b.tar x; ls
tar: b.tar: Cannot stat: No such file or directory
tar: Exiting with failure status due to previous errors
v
x
```

**2.** 이름순 목록과 최근 설치순 목록

```
$ rpm -qa | sort | head -3; rpm -qa --last | head -2 | awk '{print $1}'
acl-2.4.0-2.el9.x86_64
alternatives-1.24-2.el9.x86_64
apr-1.7.0-12.el9_3.x86_64
coreutils-common-8.32-43.el9.x86_64
coreutils-8.32-43.el9.x86_64
```

**3.** 명령 파일에서 패키지를 거꾸로 찾는다

```
$ rpm -qf $(which tar) $(which gzip)
tar-1.34-13.el9_8.x86_64
gzip-1.12-2.el9_8.x86_64
```

**4.** 실행 파일과 문서만 골라 본다

```
$ rpm -ql tar | grep bin; rpm -qd tar | head -2
/usr/bin/gtar
/usr/bin/tar
/usr/share/doc/tar/AUTHORS
/usr/share/doc/tar/ChangeLog
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 파일의 소속 패키지 찾기 (데비안)
2. 파일의 소속 패키지 찾기 (레드햇)
3. 패키지의 파일 목록 (데비안)
4. 패키지의 파일 목록 (레드햇)
5. .tar.xz 풀기

<details><summary>답 보기</summary>

1. `dpkg -S /bin/ls`
2. `rpm -qf /bin/ls`
3. `dpkg -L tar`
4. `rpm -ql tar`
5. `tar Jxvf a.tar.xz`

</details>

6. .tar.bz2 풀기
7. .Z 풀기
8. src.rpm 으로 바이너리 만들기
9. 수세에서 패키지 설치하기

<details><summary>답 보기</summary>

6. `tar jxvf a.tar.bz2`
7. `uncompress a.Z`
8. `rpmbuild --rebuild a.src.rpm`
9. `zypper install httpd`

</details>

## 기출 스타일 10문제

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
6. 소스로 설치한 프로그램이 rpm -qa 목록에 나오지 않는 이유는?
   ① 설치에 실패했기 때문 ② rpm DB 는 rpm 으로 설치한 것만 기록하기 때문 ③ 재부팅하지 않았기 때문 ④ root 로 설치했기 때문
7. 다음 중 deb 패키지를 쓰는 배포판은?
   ① 록키 리눅스 ② openSUSE ③ 페도라 ④ 리눅스 민트
8. 젠투 리눅스의 패키지 관리 명령은?
   ① zypper ② emerge ③ apt ④ pacman
9. src.rpm 을 바이너리 rpm 으로 만드는 명령은?
   ① rpm2cpio ② rpm -ivh ③ createrepo ④ rpmbuild --rebuild
10. 명령을 찾을 수 없다는 오류가 날 때 그 명령을 가진 패키지를 찾는 방법은?
   ① dnf list 명령 ② rpm -ql 명령 ③ dnf provides "*/명령" ④ rpm -qf 명령

## 외부 자료

- [rpm 설명서](https://man7.org/linux/man-pages/man8/rpm.8.html)
- [dpkg 설명서](https://man7.org/linux/man-pages/man1/dpkg.1.html)
- [tar 설명서](https://man7.org/linux/man-pages/man1/tar.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%204%EC%A3%BC%EC%B0%A8%20%EC%A0%95%EB%A6%AC)

---

정답: 1 ① 2 ③ 3 ① 4 ④ 5 ③ 6 ② 7 ④ 8 ② 9 ④ 10 ③

1. -U 는 이전 버전을 지운다.
2. f 바로 뒤가 파일 이름이라 이름이 v 인 파일을 만들고 a.tar 를 찾는다.
3. c 는 config, d 는 문서, R 은 의존성.
4. compress 로 만든 파일이다. gunzip 으로도 풀 수 있다.
5. k 는 keep. -d 는 풀기다.
6. 그래서 관리하려면 --prefix 로 한곳에 모은다.
7. 민트는 우분투를 바탕으로 한다.
8. 소스를 받아 컴파일해 설치한다.
9. -ivh 는 소스만 풀어 놓는다.
10. rpm -qf 는 이미 설치된 파일에만 쓸 수 있다.
