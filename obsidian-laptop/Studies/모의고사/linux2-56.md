# Day 56 · 회독 2. 디스크와 파일시스템

## 오늘 할 일

- 무료 CBT 1회분, 어제 오답 다시 풀기.

## 빈출 정리

| 묻는 것 | 답 |
|---|---|
| 파티션 나누기 | fdisk (MBR), gdisk, parted (GPT) |
| 포맷 | mkfs -t ext4, mkfs.xfs |
| 검사 | fsck, e2fsck. 마운트 해제 후 |
| UUID | blkid |
| fstab 4번째 필드 | 옵션 |
| 읽기쓰기로 다시 마운트 | mount -o remount,rw / |
| 사용 중 프로세스 | fuser -m, lsof |
| 디렉토리 용량 | du -sh |
| 쿼터 편집 | edquota -u |
| LV 확장 | lvextend 후 resize2fs, xfs_growfs |

## 새 디스크 붙이는 전체 순서

1. lsblk 로 장치 확인
2. fdisk /dev/sdb 에서 n, w
3. mkfs -t ext4 /dev/sdb1
4. mkdir /data
5. mount /dev/sdb1 /data
6. blkid 로 UUID 확인 후 fstab 에 추가
7. mount -a 로 오류 확인

## 기출 스타일 5문제

1. 새 디스크를 쓰기 위한 순서로 옳은 것은?
   ① fdisk, mkfs, mount ② mkfs, mount, fdisk ③ mount, fdisk, mkfs ④ mkfs, fdisk, mount
2. fsck 를 실행하기 전에 해야 할 일은?
   ① 대상에 새 파일을 만든다 ② 쿼터를 켠다 ③ 파티션을 삭제한다 ④ 대상 파일시스템의 마운트를 해제한다
3. XFS 로 포맷한 LV 를 늘린 뒤 파일시스템을 확장하는 명령은?
   ① resize2fs ② tune2fs ③ xfs_repair ④ xfs_growfs
4. 3TB 디스크 전체를 파티션 하나로 쓰려면 필요한 파티션 표 방식은?
   ① RAID 0 ② GPT ③ MBR ④ LVM
5. fstab 에서 여섯 번째 필드를 1 로 적는 것은 보통 어느 파일시스템인가?
   ① /home ② 루트(/) ③ CD-ROM ④ 스왑

---

정답: 1 ① 2 ④ 3 ④ 4 ② 5 ②

1. 파티션을 나누고, 포맷하고, 마운트한다.
2. 마운트된 상태에서 고치면 데이터가 깨질 수 있다.
3. resize2fs 는 ext 계열용.
4. MBR 은 2TB 까지만 다룬다.
5. 루트는 1, 나머지는 2, 검사하지 않으면 0.
