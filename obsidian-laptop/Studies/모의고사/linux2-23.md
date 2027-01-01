# Day 23 · yum 과 dnf

![dnf install httpd 가 하는 일](img/l23.svg)

![rpm 과 dnf 의 역할](img/m23.svg)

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

## 풀어서 이해하기

- dnf 는 yum 의 다음 버전이다. 명령이 거의 같아서 RHEL 9 에서 yum 을 쳐도 dnf 가 실행된다.
- update 는 설치된 것 전부를 올린다. 하나만 올리려면 이름을 붙인다.
- provides 는 명령이 없을 때 유용하다. `dnf provides '*/ifconfig'` 로 어떤 패키지를 깔아야 하는지 찾는다.
- 저장소 파일의 enabled=0 은 평소에 쓰지 않는 저장소다. 한 번만 쓰려면 `--enablerepo=이름` 을 붙인다.

## 저장소 직접 추가하기

/etc/yum.repos.d/local.repo

```
[local]
name=Local repo
baseurl=file:///mnt/iso/BaseOS
enabled=1
gpgcheck=0
```

인터넷이 없는 서버에서는 설치 ISO 를 마운트하고 이렇게 등록한다. rpm 을 모은 디렉토리는 `createrepo 디렉토리` 로 저장소로 만든다.

## update 와 관련된 명령 구분

| 명령 | 뜻 |
|---|---|
| dnf check-update | 무엇이 있는지만 본다 |
| dnf update | 모두 올린다 |
| dnf update httpd | 하나만 올린다 |
| dnf downgrade httpd | 이전 버전으로 |
| dnf reinstall httpd | 같은 버전으로 다시 |
| dnf update --security | 보안 업데이트만 |
| dnf module list | 버전을 고를 수 있는 모듈 (nodejs 등) |

## 되돌리기

`dnf history` 의 번호로 `dnf history info 12` 를 보고 `dnf history undo 12` 로 되돌린다. rpm 에는 없는 기능이라 비교 문제로 나온다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** yum 은 dnf 로 연결된 이름일 뿐이다

```
$ ls -l /usr/bin/yum | sed 's/.*yum/yum/'
yum -> dnf-3
```

**2.** 저장소 파일과 설정 일부

```
$ ls /etc/yum.repos.d; grep -E '^\[|^enabled|^gpgcheck' /etc/yum.repos.d/rocky.repo | head -3
epel-cisco-openh264.repo
epel-testing.repo
epel.repo
rocky-addons.repo
rocky-devel.repo
rocky-extras.repo
rocky-security.repo
rocky.repo
[baseos]
gpgcheck=1
enabled=1
```

**3.** 쓸 수 있는 저장소

```
$ dnf -q repolist
repo id             repo name
appstream           Rocky Linux 9 - AppStream
baseos              Rocky Linux 9 - BaseOS
epel                Extra Packages for Enterprise Linux 9 - x86_64
epel-cisco-openh264 Extra Packages for Enterprise Linux 9 openh264 (From Cisco) - x86_64
extras              Rocky Linux 9 - Extras
```

**4.** 파일 이름으로 패키지를 찾는다

```
$ dnf -q provides /usr/bin/tree | head -2
tree-1.8.0-10.el9.x86_64 : File system tree viewer
Repo        : baseos
```

**5.** 설치하기 전에 정보를 본다

```
$ dnf -q info tree | head -5
Available Packages
Name         : tree
Version      : 1.8.0
Release      : 10.el9
Architecture : x86_64
```

**6.** 의존성까지 한 번에 설치한다

```
$ dnf -q -y install tree; rpm -q tree

Installed:
  tree-1.8.0-10.el9.x86_64

tree-1.8.0-10.el9.x86_64
```

**7.** 누가 언제 무엇을 했는지 남는다

```
$ dnf history | head -4 | cut -c1-76
ID     | Command line             | Date and time    | Action(s)      | Alte
----------------------------------------------------------------------------
     5 | -q -y install tree       | 2027-01-01 16:26 | Install        |    1
     4 | -y -q swap coreutils-sin | 2027-01-01 16:21 | E, I           |    3
```

**8.** 지우면 목록에서 사라진다

```
$ dnf -q -y remove tree; rpm -q tree

Removed:
  tree-1.8.0-10.el9.x86_64

package tree is not installed
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 업데이트할 것이 있는지만 보기
2. ifconfig 를 담고 있는 패키지 찾기
3. 이름과 설명에서 web server 검색하기
4. 저장소 목록 보기
5. 마지막 작업을 되돌리기

<details><summary>답 보기</summary>

1. `dnf check-update`
2. `dnf provides "*/ifconfig"`
3. `dnf search "web server"`
4. `dnf repolist`
5. `dnf history undo last`

</details>

6. 받아 둔 캐시 지우기
7. 설치된 패키지 목록 보기
8. 질문 없이 httpd 설치하기
9. httpd 설명과 버전 보기

<details><summary>답 보기</summary>

6. `dnf clean all`
7. `dnf list installed`
8. `dnf -y install httpd`
9. `dnf info httpd`

</details>

## 기출 스타일 10문제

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
6. rpm 파일을 모아 둔 디렉토리를 저장소로 만드는 명령은?
   ① dnf makecache ② repolist ③ rpmbuild ④ createrepo
7. 로컬 ISO 를 저장소로 쓸 때 baseurl 에 적는 형식은?
   ① iso://BaseOS ② http:/mnt/iso ③ file:///mnt/iso/BaseOS ④ /dev/sr0
8. 설치된 패키지를 이전 버전으로 내리는 명령은?
   ① dnf history ② dnf remove ③ dnf reinstall ④ dnf downgrade
9. 평소에는 꺼 둔 저장소를 한 번만 쓰는 옵션은?
   ① --enablerepo=이름 ② --allowerasing ③ --repofrompath ④ --nogpgcheck
10. dnf update httpd 가 하는 일은?
   ① httpd 설정을 초기화한다 ② httpd 와 필요한 의존성만 올린다 ③ 저장소 목록만 갱신한다 ④ 모든 패키지를 올린다

## 외부 자료

- [DNF 명령 설명서](https://dnf.readthedocs.io/en/latest/command_ref.html)
- [dnf 설명서](https://man7.org/linux/man-pages/man8/dnf.8.html)
- [yum.conf 설명서](https://man7.org/linux/man-pages/man5/yum.conf.5.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20yum%20%EA%B3%BC%20dnf)

---

정답: 1 ② 2 ① 3 ② 4 ③ 5 ② 6 ④ 7 ③ 8 ④ 9 ① 10 ②

1. 저장소에서 필요한 패키지를 찾아 함께 받는다.
2. 확장자는 .repo 다.
3. 설치되지 않은 패키지까지 찾는다.
4. dnf history undo 번호 로 되돌린다.
5. enabled 는 저장소 사용 여부다.
6. repodata 디렉토리가 만들어진다.
7. file:// 다음에 절대 경로가 오므로 슬래시가 세 개다.
8. 같은 버전을 다시 까는 것은 reinstall.
9. 반대는 --disablerepo.
10. 이름이 없으면 전체를 올린다.
