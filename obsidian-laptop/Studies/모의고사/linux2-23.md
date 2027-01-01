# Day 23 · yum 과 dnf

## 명령

| 명령 | 뜻 |
|---|---|
| install / remove | 설치 / 삭제 |
| update, upgrade | 업데이트 |
| check-update | 업데이트할 것 보기 |
| search 단어 | 이름과 설명 검색 |
| info 이름 | 정보 |
| list installed | 설치된 목록 |
| provides 파일 | 그 파일을 제공하는 패키지 |
| groupinstall | 묶음 설치 |
| history | 작업 기록, undo 번호로 되돌리기 |
| clean all | 캐시 삭제 |
| repolist | 저장소 목록 |
| -y | 모든 질문에 예 |

## 설정

| 파일 | 내용 |
|---|---|
| /etc/yum.conf | yum 기본 설정 |
| /etc/dnf/dnf.conf | dnf 기본 설정 |
| /etc/yum.repos.d/*.repo | 저장소 설정 |

| repo 항목 | 뜻 |
|---|---|
| baseurl | 저장소 주소 |
| enabled=1 | 사용 |
| gpgcheck=1 | 서명 검사 |
| gpgkey | 공개키 위치 |

- rpm 과의 차이: yum, dnf 는 의존성을 자동으로 해결하고 저장소에서 내려받는다.
- CentOS 7 은 yum, RHEL 8 이후와 Fedora 는 dnf.

## 기출 스타일 5문제

1. rpm 과 비교한 yum, dnf 의 가장 큰 장점은?
   ① 소스를 직접 컴파일한다 ② 의존성 패키지를 자동으로 함께 설치한다 ③ 인터넷 없이만 동작한다 ④ 데비안 패키지를 설치한다
2. yum 저장소 설정 파일이 있는 디렉토리는?
   ① /etc/yum.repos.d ② /var/cache/yum ③ /etc/apt/sources.list.d ④ /etc/rpm
3. /usr/bin/vim 파일을 제공하는 패키지를 찾는 명령은?
   ① yum search /usr/bin/vim -f ② yum provides /usr/bin/vim ③ yum list /usr/bin/vim ④ yum info /usr/bin/vim
4. dnf 작업 기록을 보고 이전 작업을 되돌릴 수 있는 명령은?
   ① dnf undo-list ② dnf log ③ dnf history ④ dnf clean
5. .repo 파일에서 패키지 서명을 검사하게 하는 항목은?
   ① enabled=1 ② gpgcheck=1 ③ baseurl ④ priority=1

---

정답: 1 ② 2 ① 3 ② 4 ③ 5 ②

1. 저장소에서 필요한 패키지를 찾아 함께 받는다.
2. 확장자는 .repo 다.
3. 설치되지 않은 패키지까지 찾는다.
4. dnf history undo 번호 로 되돌린다.
5. enabled 는 저장소 사용 여부다.
