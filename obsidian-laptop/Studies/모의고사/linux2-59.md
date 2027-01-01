# Day 59 · 회독 5. 패키지와 압축

![증분 백업과 차등 백업 (월요일은 전체)](img/l26.svg)

![압축 도구별 결과 (위 실습, 원본 1,289 KB)](img/m26.svg)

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

## 모의 시나리오

**상황 1.** 업데이트 후 프로그램이 이상하다. 되돌리고 싶다.

레드햇: `dnf history` 로 번호를 찾아 `dnf history undo 번호`. 데비안: /var/log/apt/history.log 에서 이전 버전을 찾아 `apt install 이름=버전`.

**상황 2.** 인터넷이 없는 서버에 패키지를 깔아야 한다.

| 방법 | 명령 |
|---|---|
| 의존성까지 내려받기 | dnf download --resolve httpd |
| 옮겨서 설치 | dnf install ./*.rpm |
| ISO 를 저장소로 | baseurl=file:///mnt/iso/BaseOS |

**상황 3.** 매일 밤 /etc 를 날짜 이름으로 백업하고 7일 지난 것은 지운다.

```
tar czf /backup/etc-$(date +%F).tgz -C / etc
find /backup -name "etc-*.tgz" -mtime +7 -delete
```

crontab 에 직접 적는다면 퍼센트 앞에 역슬래시를 붙인다.

## 압축 확장자와 도구 속도

| 도구 | 속도 | 압축률 | 쓰기 좋은 때 |
|---|---|---|---|
| gzip | 빠름 | 보통 | 로그, 매일 백업 |
| bzip2 | 느림 | 좋음 | 예전 배포 파일 |
| xz | 가장 느림 | 가장 좋음 | 배포용, 장기 보관 |
| zstd | 매우 빠름 | 좋음 | 최근 배포판의 기본 |

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 묶고, 지우고, 되살린다

```
$ mkdir h; echo 1 > h/a; tar zcf home.tar.gz h; rm -r h; tar zxf home.tar.gz; cat h/a
1
```

**2.** 바뀐 것이 없으면 아무것도 출력하지 않는다

```
$ rpm -V tzdata && echo 'tzdata 변경 없음'
tzdata 변경 없음
```

**3.** 용량을 많이 차지하는 패키지 상위 세 개

```
$ rpm -qa --qf '%{SIZE} %{NAME}\n' | sort -rn | head -3
89925497 gcc
62712603 geolite2-city
33041937 python3-libs
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 공유 라이브러리 확장자
2. 정적 라이브러리 확장자
3. 오브젝트 파일 확장자
4. 커널 모듈 확장자
5. xz 압축 확장자

<details><summary>답 보기</summary>

1. `.so`
2. `.a`
3. `.o`
4. `.ko`
5. `.xz`

</details>

6. bzip2 압축 확장자
7. compress 압축 확장자

<details><summary>답 보기</summary>

6. `.bz2`
7. `.Z`

</details>

## 기출 스타일 8문제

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
6. 설치하지 않고 의존성까지 rpm 파일을 내려받기만 하는 명령은?
   ① dnf search ② rpm -ivh --download ③ dnf download --resolve ④ dnf install --test
7. 오늘 날짜가 붙은 백업 파일 이름을 만드는 표현은?
   ① etc-%F.tgz ② etc-date.tgz ③ etc-$(date +%F).tgz ④ etc-$DATE.tgz
8. 데비안 계열에서 특정 버전을 지정해 설치하는 형식은?
   ① apt install 이름-버전 ② apt install 이름@버전 ③ apt install 이름=버전 ④ apt get 이름:버전

## 외부 자료

- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%ED%8C%A8%ED%82%A4%EC%A7%80%EC%99%80%20%EC%95%95%EC%B6%95)

---

정답: 1 ② 2 ② 3 ② 4 ① 5 ① 6 ③ 7 ③ 8 ③

1. 대문자 V 는 verify. 바뀐 항목을 글자로 표시한다.
2. .a 정적 라이브러리, .o 오브젝트, .ko 커널 모듈.
3. 만들 파일 이름이 먼저, 대상이 나중이다.
4. 차등 백업이었다면 월요일 전체와 수요일 것이면 된다.
5. 목록을 먼저 갱신해야 새 버전을 알 수 있다.
6. 인터넷이 없는 서버로 옮길 때 쓴다.
7. %F 는 2027-01-02 형식.
8. apt-cache policy 로 가능한 버전을 본다.
