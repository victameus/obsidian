# Day 62 · 파이널 1. 전체 요약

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

## 기출 스타일 5문제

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

---

정답: 1 ③ 2 ③ 3 ② 4 ③ 5 ④

1. 나머지는 모두 반대로 적혀 있다.
2. fstab 은 부팅 때 마운트할 설정이다.
3. 직접 고치지 않고 crontab -e 를 쓴다.
4. CD 는 iso9660, FAT32 는 vfat.
5. DHCP 는 UDP 67, 68 번을 쓴다.
