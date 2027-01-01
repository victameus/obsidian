# Day 24 · dpkg 와 apt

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

## 기출 스타일 5문제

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

---

정답: 1 ④ 2 ① 3 ② 4 ② 5 ③

1. remove 와 dpkg -r 은 설정 파일을 남긴다.
2. 파일이 속한 패키지 찾기. -L 은 파일 목록, -s 는 상태.
3. 수세도 rpm 형식을 쓴다.
4. 고친 뒤 apt update 를 실행한다.
5. clean 은 내려받은 deb 파일만 지운다.
