# Day 24 · dpkg 와 apt

![같은 일, 다른 명령](img/l24.svg)

![dpkg -l 의 첫 두 글자](img/m24.svg)

## dpkg

| 명령 | 뜻 | rpm 비교 |
|---|---|---|
| dpkg -i a.deb | 설치 | rpm -i |
| dpkg -r 이름 | 삭제, 설정은 남김 | rpm -e |
| dpkg -P 이름 | 설정까지 삭제 | |
| dpkg -l | 설치 목록 | rpm -qa |
| dpkg -L 이름 | 설치한 파일 목록 | rpm -ql |
| dpkg -S 파일 | 파일이 속한 패키지 | rpm -qf |
| dpkg -s 이름 | 상태, 정보 | rpm -qi |
| dpkg -c a.deb | deb 안의 파일 목록 | rpm -qlp |

## apt

| 명령 | 뜻 |
|---|---|
| apt update | 목록만 갱신 |
| apt upgrade | 설치된 패키지 업그레이드 |
| apt install / remove | 설치 / 삭제 |
| apt purge | 설정까지 삭제 |
| apt autoremove | 필요 없어진 의존성 삭제 |
| apt-cache search | 검색 |
| apt clean | 받은 deb 파일 삭제 |
| apt -f install | 깨진 의존성 고치기 |

- 저장소 설정: /etc/apt/sources.list, /etc/apt/sources.list.d
- 받은 파일 위치: /var/cache/apt/archives

## 배포판별 도구

| 계열 | 형식 | 도구 |
|---|---|---|
| 레드햇, 페도라 | rpm | yum, dnf |
| 데비안, 우분투 | deb | apt, dpkg |
| 수세 | rpm | zypper, YaST |
| 아치 | pkg.tar | pacman |

## 풀어서 이해하기

- dpkg 는 rpm 처럼 파일 하나를 다루고, apt 는 dnf 처럼 저장소와 의존성을 다룬다.
- 대소문자가 뜻을 가른다. -l 은 패키지 목록, -L 은 한 패키지의 파일 목록, -s 는 상태, -S 는 파일의 소속.
- `dpkg -l` 첫 두 글자 ii 는 정상 설치, rc 는 지웠지만 설정 파일이 남은 상태다.
- apt 는 사람이 쓰기 좋게, apt-get 은 스크립트에서 쓰기 좋게 만든 도구다.

## dpkg -l 첫 글자 읽기

| 표시 | 뜻 |
|---|---|
| ii | 설치됨 |
| rc | 지웠지만 설정 파일이 남음 |
| un | 설치되지 않음 |
| iU | 풀었지만 설정이 끝나지 않음 |
| hi | 버전 고정(hold) |

rc 가 쌓이면 `dpkg -P 이름` 으로 설정까지 지운다. 중간에 끊긴 설치는 `dpkg --configure -a` 로 마무리한다.

## apt 세 가지 업그레이드

| 명령 | 새 패키지 설치 | 기존 패키지 삭제 |
|---|---|---|
| apt upgrade | 필요하면 함 | 안 함 |
| apt full-upgrade | 함 | 필요하면 함 |
| do-release-upgrade | 배포판 버전 자체를 올림 | |

## 저장소 한 줄 형식

`deb http://archive.ubuntu.com/ubuntu noble main universe`

| 부분 | 뜻 |
|---|---|
| deb / deb-src | 실행 파일 / 소스 |
| 주소 | 저장소 서버 |
| noble | 배포판 이름 (24.04) |
| main, restricted, universe, multiverse | 공식 자유, 제한적 드라이버, 커뮤니티, 비자유 |

## 버전 고정

`apt-mark hold linux-image-generic` 로 올라가지 않게 묶고 `apt-mark unhold` 로 푼다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 첫 두 글자 ii 가 정상 설치를 뜻한다

```
$ dpkg -l | head -7 | tail -2 | cut -c1-70
ii  apt                     2.8.4ubuntu0.1               amd64
ii  base-files              13ubuntu10.5                 amd64
```

**2.** 파일이 속한 패키지를 찾는다

```
$ dpkg -S '*bin/ls'
coreutils: /usr/bin/ls
```

**3.** 패키지가 설치한 파일 목록

```
$ dpkg -L bash | head -4
/.
/etc
/etc/bash.bashrc
/etc/skel
```

**4.** 상태와 정보

```
$ dpkg -s bash | head -4
Package: bash
Essential: yes
Status: install ok installed
Priority: required
```

**5.** 우분투 24.04 의 저장소 설정 형식

```
$ cat /etc/apt/sources.list.d/ubuntu.sources 2>/dev/null | grep -v '^#' | head -4

Types: deb
URIs: http://archive.ubuntu.com/ubuntu/
Suites: noble noble-updates noble-backports
```

**6.** 이 컴퓨터의 아키텍처 이름. rpm 의 x86_64 와 같다

```
$ dpkg --print-architecture
amd64
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 내려받은 deb 파일 설치하기
2. 설치된 패키지 목록 보기
3. bash 가 설치한 파일 목록 보기
4. /bin/ls 가 속한 패키지 찾기
5. 저장소 목록 새로 받기

<details><summary>답 보기</summary>

1. `dpkg -i a.deb`
2. `dpkg -l`
3. `dpkg -L bash`
4. `dpkg -S /bin/ls`
5. `apt update`

</details>

6. 설치된 것을 모두 올리기
7. 설정 파일까지 지우기
8. 남은 의존성 지우기
9. 깨진 의존성 고치기
10. 이름과 설명에서 검색하기

<details><summary>답 보기</summary>

6. `apt upgrade`
7. `apt purge nginx`
8. `apt autoremove`
9. `apt -f install`
10. `apt search nginx`

</details>

## 기출 스타일 10문제

1. 데비안 계열에서 설정 파일까지 모두 지우는 명령은?
   ① apt clean ② apt remove ③ dpkg -r ④ apt purge
2. rpm -qf 와 같은 일을 하는 dpkg 옵션은?
   ① -S ② -s ③ -L ④ -l
3. 수세 계열에서 쓰는 패키지 관리 명령은?
   ① emerge ② zypper ③ pacman ④ apt
4. 우분투의 저장소 주소가 적힌 파일은?
   ① /etc/dpkg.cfg ② /etc/apt/sources.list ③ /etc/yum.conf ④ /etc/apt/apt.list
5. 다른 패키지 때문에 설치됐다가 더는 필요 없는 것을 지우는 명령은?
   ① apt update ② apt search ③ apt autoremove ④ apt clean
6. dpkg -l 에서 rc 로 표시된 패키지는?
   ① 설치된 적이 없다 ② 설치 중이다 ③ 지웠지만 설정 파일이 남아 있다 ④ 정상 설치되었다
7. 설치가 중간에 끊긴 패키지의 설정을 마무리하는 명령은?
   ① dpkg --configure -a ② dpkg -l ③ apt clean ④ dpkg -c
8. 우분투 저장소 구성 중 커뮤니티가 관리하는 자유 소프트웨어는?
   ① restricted ② universe ③ main ④ multiverse
9. 특정 패키지가 업그레이드되지 않게 고정하는 명령은?
   ① apt-get clean ② dpkg -r ③ apt-mark hold ④ apt-cache policy
10. 내려받은 deb 파일이 저장되는 디렉토리는?
   ① /etc/apt ② /tmp/apt ③ /var/cache/apt/archives ④ /var/lib/dpkg

## 외부 자료

- [데비안 패키지 관리 안내](https://www.debian.org/doc/manuals/debian-reference/ch02.en.html)
- [dpkg 설명서](https://man7.org/linux/man-pages/man1/dpkg.1.html)
- [apt 설명서](https://linux.die.net/man/8/apt)
- [apt-get 설명서](https://linux.die.net/man/8/apt-get)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20dpkg%20%EC%99%80%20apt)

---

정답: 1 ④ 2 ① 3 ② 4 ② 5 ③ 6 ③ 7 ① 8 ② 9 ③ 10 ③

1. remove 와 dpkg -r 은 설정 파일을 남긴다.
2. 파일이 속한 패키지 찾기. -L 은 파일 목록, -s 는 상태.
3. 수세도 rpm 형식을 쓴다.
4. 고친 뒤 apt update 를 실행한다.
5. clean 은 내려받은 deb 파일만 지운다.
6. dpkg -P 로 완전히 지운다.
7. 전원이 꺼졌을 때 자주 쓴다.
8. multiverse 는 저작권 등의 제한이 있는 소프트웨어.
9. 푸는 것은 unhold.
10. apt clean 이 비우는 곳이다.
