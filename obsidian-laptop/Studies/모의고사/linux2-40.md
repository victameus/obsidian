# Day 40 · 1회독 종합 점검

## 꼭 외울 숫자

| 항목 | 값 |
|---|---|
| SetUID, SetGID, Sticky | 4000, 2000, 1000 |
| 새 파일, 새 디렉토리 기준 | 666, 777 |
| nice 범위 | -20 ~ 19 |
| SIGHUP, INT, KILL, TERM, STOP | 1, 2, 9, 15, 19 |
| passwd, shadow, group 필드 수 | 7, 9, 4 |
| fstab 필드 수 | 6 |
| 파티션 코드 | 82 스왑, 83 리눅스, 8e LVM, fd RAID |
| RAID 최소 디스크 | 0 과 1 은 2개, 5 는 3개, 6 과 10 은 4개 |

## 설정 파일

| 파일 | 내용 |
|---|---|
| /etc/fstab | 자동 마운트 |
| /etc/login.defs | 계정 기본값 |
| /etc/crontab | 시스템 cron |
| /etc/rsyslog.conf | 로그 규칙 |
| /etc/default/grub | 부트로더 |
| /etc/sysctl.conf | 커널 변수 |
| /etc/ld.so.conf | 라이브러리 경로 |
| /etc/sudoers | sudo 권한 |

## 여행 중 (2/10~2/17)

- 폰으로 위 두 표와 오답노트만 본다.
- 돌아오면 2/18 부터 네트워크를 시작한다.

## 기출 스타일 5문제

1. 필드가 9개인 파일은?
   ① /etc/group ② /etc/fstab ③ /etc/shadow ④ /etc/passwd
2. 디스크가 최소 3개 필요한 RAID 는?
   ① RAID 0 ② RAID 10 ③ RAID 1 ④ RAID 5
3. 다음 중 파일과 용도가 잘못 짝지어진 것은?
   ① /etc/sudoers, 관리자 권한 위임 ② /etc/ld.so.conf, 로그 규칙 ③ /etc/fstab, 자동 마운트 ④ /etc/sysctl.conf, 커널 변수
4. 시그널 번호가 옳게 짝지어진 것은?
   ① SIGKILL 9 ② SIGTERM 1 ③ SIGINT 19 ④ SIGHUP 15
5. umask 가 002 일 때 새 파일의 권한은?
   ① 775 ② 664 ③ 662 ④ 644

---

정답: 1 ③ 2 ④ 3 ② 4 ① 5 ②

1. passwd 7, group 4, fstab 6.
2. RAID 6 과 10 은 4개.
3. ld.so.conf 는 공유 라이브러리 경로, 로그 규칙은 rsyslog.conf.
4. HUP 1, INT 2, KILL 9, TERM 15, STOP 19.
5. 666 에서 002 를 뺀다. 디렉토리는 775.
