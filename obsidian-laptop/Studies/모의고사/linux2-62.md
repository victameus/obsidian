# Day 62 · 파이널 1. 전체 요약

![외울 숫자 모음](img/l40.svg)

![1회독을 마무리하는 순서](img/m40.svg)

## 오늘 할 일

- 이 앱의 모의고사 1회 (80문항 100분). 끝나면 틀린 과목의 Day 를 다시 읽는다.

## 경로 총정리

| 경로 | 내용 |
|---|---|
| /etc/passwd, shadow, group | 계정 |
| /etc/fstab, /etc/mtab | 마운트 설정, 현재 상태 |
| /etc/crontab, /var/spool/cron | 예약 작업 |
| /etc/profile, ~/.bashrc | 셸 설정 |
| /etc/yum.repos.d | 저장소 |
| /var/log/messages, secure | 로그 |
| /etc/exports, smb.conf | 파일 공유 |
| /etc/hosts, resolv.conf | 이름 찾기 |
| /etc/httpd/conf/httpd.conf | 웹 서버 |
| /etc/cups | 프린터 |

## 옵션 대소문자

| 명령 | 소문자 | 대문자 |
|---|---|---|
| usermod -l / -L | 이름 변경 | 잠금 |
| chage -m / -M | 최소 일수 | 최대 일수 |
| tar -j / -J | bzip2 | xz |
| ssh -p, scp -P | 포트 | 포트 |
| dpkg -l / -L | 설치 목록 | 파일 목록 |
| vi o / O | 아랫줄 | 윗줄 |
| vi p / P | 아래에 붙이기 | 위에 붙이기 |

## 마지막 점검: 틀리기 쉬운 20문장

맞으면 O, 틀리면 X 로 답하고 아래에서 확인하자.

| 번호 | 문장 |
|---|---|
| 1 | 하드 링크는 다른 파티션에도 만들 수 있다 |
| 2 | umask 027 이면 새 파일은 640 이다 |
| 3 | usermod -G 는 기존 그룹을 유지한다 |
| 4 | fstab 의 여섯 번째 칸은 dump 여부다 |
| 5 | soft 한도는 잠깐 넘을 수 있다 |
| 6 | RAID 5 는 최소 3개가 필요하다 |
| 7 | nice 값이 클수록 먼저 실행된다 |
| 8 | SIGKILL 은 무시할 수 있다 |
| 9 | crontab 의 첫 칸은 시다 |
| 10 | rpm -F 는 없으면 설치하지 않는다 |

<details><summary>답 보기</summary>

1. X. inode 는 파일시스템마다 따로다
2. O. 666 에서 027 을 뺀다
3. X. -a 를 함께 써야 한다
4. X. 여섯 번째는 fsck 순서, 다섯 번째가 dump
5. O. 유예 기간 안에 줄여야 한다
6. O
7. X. 작을수록 먼저
8. X. 9 와 19 는 막을 수 없다
9. X. 분이 먼저
10. O. 없으면 설치하는 것은 -U

</details>

| 번호 | 문장 |
|---|---|
| 11 | apt update 는 패키지를 올린다 |
| 12 | 2>&1 은 에러를 출력과 같은 곳으로 보낸다 |
| 13 | vi 의 G 는 첫 줄로 간다 |
| 14 | 정규식 a* 는 a 가 없어도 맞는다 |
| 15 | wtmp 는 cat 으로 읽을 수 있다 |
| 16 | 런레벨 3 은 그래픽 모드다 |
| 17 | insmod 는 의존 모듈을 함께 올린다 |
| 18 | IMAP 은 143 번이다 |
| 19 | X 서버는 화면이 있는 쪽이다 |
| 20 | lpq 는 System V 명령이다 |

<details><summary>답 보기</summary>

11. X. 목록만 받는다
12. O
13. X. 마지막 줄. 첫 줄은 gg
14. O. 0번 이상
15. X. last 로 본다
16. X. 텍스트. 그래픽은 5
17. X. modprobe 가 한다
18. O
19. O
20. X. BSD. System V 는 lpstat

</details>

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. DNS 서버를 적는 파일
2. 이름과 IP 를 직접 적는 파일
3. 이름 찾는 순서를 정하는 파일
4. 자동 마운트를 적는 파일
5. 암호 해시를 담은 파일

<details><summary>답 보기</summary>

1. `/etc/resolv.conf`
2. `/etc/hosts`
3. `/etc/nsswitch.conf`
4. `/etc/fstab`
5. `/etc/shadow`

</details>

6. 계정 기본값을 정하는 파일
7. 쓸 수 있는 셸 목록 파일
8. NFS 공유를 적는 파일
9. 커널 변수를 계속 유지하는 파일
10. 라이브러리 경로를 적는 파일

<details><summary>답 보기</summary>

6. `/etc/login.defs`
7. `/etc/shells`
8. `/etc/exports`
9. `/etc/sysctl.conf`
10. `/etc/ld.so.conf`

</details>

## 기출 스타일 7문제

1. 대소문자를 바꾸면 뜻이 달라지는 예로 옳은 것은?
   ① dpkg -l 은 파일 목록, -L 은 설치 목록 ② tar -j 는 xz, -J 는 bzip2 ③ usermod -l 은 이름 변경, -L 은 계정 잠금 ④ chage -m 은 최대, -M 은 최소
2. 현재 마운트된 파일시스템 정보가 담긴 파일은?
   ① /etc/exports ② /etc/fstab ③ /etc/mtab ④ /etc/group
3. 특정 사용자의 crontab 내용이 저장되는 위치는?
   ① /etc/crontab ② /var/spool/cron ③ /var/log/cron ④ /etc/cron.daily
4. 마운트할 때 쓰는 파일시스템 종류 이름이 바른 것은?
   ① CD-ROM 은 xfs ② USB 메모리 FAT32 는 ext4 ③ 윈도우 공유 폴더는 cifs ④ 윈도우 공유 폴더는 nfs
5. 다음 중 TCP 가 아니라 UDP 를 쓰는 서비스는?
   ① HTTP ② SMTP ③ SSH ④ DHCP
6. 다음 설명 중 옳은 것은?
   ① nice 값 -20 이 가장 늦게 실행된다 ② SIGSTOP 은 프로세스가 무시할 수 없다 ③ fstab 의 다섯 번째 칸은 fsck 순서다 ④ 하드 링크는 디렉토리에 만들 수 있다
7. 다음 설명 중 틀린 것은?
   ① POP3 는 143번 포트를 쓴다 ② DNS 는 53번 포트를 쓴다 ③ SSH 는 22번 포트를 쓴다 ④ HTTPS 는 443번 포트를 쓴다

## 외부 자료

- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%A0%84%EC%B2%B4%20%EC%9A%94%EC%95%BD)

---

정답: 1 ③ 2 ③ 3 ② 4 ③ 5 ④ 6 ② 7 ①

1. 나머지는 모두 반대로 적혀 있다.
2. fstab 은 부팅 때 마운트할 설정이다.
3. 직접 고치지 않고 crontab -e 를 쓴다.
4. CD 는 iso9660, FAT32 는 vfat.
5. DHCP 는 UDP 67, 68 번을 쓴다.
6. 다섯 번째는 dump, 여섯 번째가 fsck 순서다.
7. POP3 는 110, IMAP 이 143.
