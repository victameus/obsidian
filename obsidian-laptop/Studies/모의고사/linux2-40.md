# Day 40 · 1회독 종합 점검

![외울 숫자 모음](img/l40.svg)

![1회독을 마무리하는 순서](img/m40.svg)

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

## 풀어서 이해하기

- 여기까지가 운영 과목 50문항의 범위다. 20개 미만이면 과락이니 먼저 이쪽을 단단히 한다.
- 헷갈린 항목은 그날 Day 로 돌아가 "터미널에서 해 보기" 만 다시 본다. 표를 다시 읽는 것보다 오래 남는다.
- 여행 중에는 바로 답하기를 접어 둔 채 머릿속으로 답해 보는 것만으로 충분하다.

## 1회독 자가 진단표

아래를 보지 않고 말할 수 있으면 표시하고, 아니면 그 Day 로 돌아간다.

| 질문 | Day |
|---|---|
| 2770 디렉토리에서 새 파일의 그룹은 | 4 |
| mv 하면 inode 가 바뀌는 경우는 | 5 |
| usermod -G 만 쓰면 생기는 일은 | 8 |
| shadow 의 9필드 순서는 | 9 |
| df 와 du 가 다르게 나오는 이유는 | 13 |
| LV 를 늘리는 네 단계는 | 14 |
| 좀비를 없애는 방법은 | 15 |
| 평일 9시 30분의 crontab 은 | 19 |
| rpm -U 와 -F 의 차이는 | 22 |
| cmd > a 2>&1 에서 순서가 바뀌면 | 31 |
| vi 에서 현재 줄부터 끝까지 치환은 | 33 |
| mail.none 의 뜻은 | 36 |
| 기본 타겟을 바꾸는 명령은 | 38 |

## 여행 전 마지막 오답 정리법

1. 앱의 오답노트를 한 번 끝까지 푼다.
2. 또 틀린 문제만 종이에 한 줄로 적는다 (문제가 아니라 **헷갈린 이유**를 적는다).
3. 그 종이를 사진으로 찍어 여행 중에 본다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 파일마다 필드 수를 세어 확인한다

```
$ awk -F: '{print FILENAME, NF; nextfile}' /etc/passwd /etc/shadow /etc/group
/etc/passwd 7
/etc/shadow 9
/etc/group 4
```

**2.** 시그널 이름을 번호로 바꿔 본다

```
$ for s in HUP INT KILL TERM CONT STOP TSTP; do printf '%s=%s ' $s $(kill -l $s); done; echo
HUP=1 INT=2 KILL=9 TERM=15 CONT=18 STOP=19 TSTP=20
```

**3.** umask 022 의 결과를 다시 확인한다

```
$ umask 022; touch a; mkdir b; stat -c '%a %n' a b
644 a
755 b
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 소유자만 모두 가능, 나머지는 읽기와 실행
2. SetUID 에 rwxr-xr-x
3. SetGID 에 rwxrwxr-x
4. Sticky 에 rwxrwxrwx
5. 리눅스 스왑 파티션 코드

<details><summary>답 보기</summary>

1. `755`
2. `4755`
3. `2775`
4. `1777`
5. `82`

</details>

6. 리눅스 일반 파티션 코드
7. LVM 파티션 코드
8. 강제 종료 시그널 번호
9. 설정 다시 읽기 시그널 번호

<details><summary>답 보기</summary>

6. `83`
7. `8e`
8. `9`
9. `1`

</details>

## 기출 스타일 9문제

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
6. 2770 권한인 디렉토리(그룹 dev)에 kim 이 새 파일을 만들면 파일의 그룹은?
   ① dev ② root ③ users ④ kim
7. df 에서는 꽉 찼는데 du 로 더하면 훨씬 작게 나오는 원인은?
   ① 지운 파일을 프로세스가 아직 열고 있다 ② inode 가 부족하다 ③ 파티션이 마운트되지 않았다 ④ 쿼터가 켜져 있다
8. 좀비 프로세스를 없애는 방법은?
   ① 부모 프로세스를 정리하거나 재시작한다 ② 메모리를 늘린다 ③ renice 로 우선순위를 낮춘다 ④ 좀비에 kill -9 를 보낸다
9. 논리 볼륨의 용량을 늘리고 실제로 쓰려면 마지막에 해야 할 일은?
   ① pvcreate 를 다시 한다 ② 파티션을 지운다 ③ 스냅샷을 만든다 ④ 파일시스템을 확장한다

## 외부 자료

- [signal 설명서](https://man7.org/linux/man-pages/man7/signal.7.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%201%ED%9A%8C%EB%8F%85%20%EC%A2%85%ED%95%A9%20%EC%A0%90%EA%B2%80)

---

정답: 1 ③ 2 ④ 3 ② 4 ① 5 ② 6 ① 7 ① 8 ① 9 ④

1. passwd 7, group 4, fstab 6.
2. RAID 6 과 10 은 4개.
3. ld.so.conf 는 공유 라이브러리 경로, 로그 규칙은 rsyslog.conf.
4. HUP 1, INT 2, KILL 9, TERM 15, STOP 19.
5. 666 에서 002 를 뺀다. 디렉토리는 775.
6. SetGID 가 걸려 있어 디렉토리의 그룹을 물려받는다.
7. lsof +L1 로 찾아 그 프로세스를 재시작한다.
8. 이미 종료된 것이라 시그널이 통하지 않는다.
9. ext4 는 resize2fs, XFS 는 xfs_growfs.
