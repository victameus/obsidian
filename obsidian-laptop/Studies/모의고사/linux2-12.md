# Day 12 · 마운트와 /etc/fstab

## mount

| 명령 | 뜻 |
|---|---|
| mount | 현재 마운트 목록 |
| mount -t ext4 /dev/sdb1 /data | 종류를 지정해 마운트 |
| mount -o ro | 읽기 전용 |
| mount -o remount,rw / | 다시 읽기쓰기로 |
| mount -o loop a.iso /mnt | ISO 파일 마운트 |
| mount -a | fstab 의 항목을 모두 마운트 |
| umount /data | 해제 |
| umount -l | 나중에 정리되게 해제 |

- 사용 중이면 device is busy. `fuser -m /data` 또는 `lsof /data` 로 범인을 찾는다.
- CD 꺼내기는 eject.

## /etc/fstab 6필드

`UUID=...  /data  ext4  defaults  0  2`

| 순서 | 내용 |
|---|---|
| 1 | 장치, UUID, LABEL |
| 2 | 마운트 지점 |
| 3 | 파일시스템 종류 |
| 4 | 옵션 |
| 5 | dump 백업 여부 (0, 1) |
| 6 | fsck 순서 (루트 1, 나머지 2, 안 함 0) |

## 옵션

| 옵션 | 뜻 |
|---|---|
| defaults | rw, suid, dev, exec, auto, nouser, async |
| noauto | 부팅 때 마운트 안 함 |
| noexec | 실행 파일 금지 |
| nosuid | SetUID 무시 |
| user | 일반 사용자도 마운트 가능 |
| usrquota, grpquota | 쿼터 사용 |

- UUID 확인: blkid. 현재 마운트 상태 파일: /etc/mtab, /proc/mounts.

## 기출 스타일 5문제

1. /etc/fstab 의 네 번째 필드는?
   ① 마운트 지점 ② 파일시스템 종류 ③ dump 여부 ④ 마운트 옵션
2. 파일시스템의 UUID 를 확인하는 명령은?
   ① mkfs ② uname ③ blkid ④ fdisk -n
3. /etc/fstab 에 적힌 것을 재부팅 없이 모두 마운트하는 명령은?
   ① mount -a ② mount -t auto ③ mount -l ④ mount -o all
4. umount 할 때 device is busy 가 나오면 사용 중인 프로세스를 찾는 명령은?
   ① du -m /data ② mount -m /data ③ df -m /data ④ fuser -m /data
5. 마운트한 파일시스템에서 실행 파일을 실행하지 못하게 하는 옵션은?
   ① nosuid ② nodev ③ noexec ④ noauto

---

정답: 1 ④ 2 ③ 3 ① 4 ④ 5 ③

1. 장치, 지점, 종류, 옵션, dump, fsck 순서다.
2. lsblk -f 로도 볼 수 있다.
3. fstab 수정 뒤 오류 확인에도 쓴다.
4. fuser 나 lsof 로 찾아 종료한 뒤 해제한다.
5. nosuid 는 SetUID 만 무시한다.
