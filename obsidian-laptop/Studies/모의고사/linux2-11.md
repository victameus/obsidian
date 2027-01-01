# Day 11 · 파티션과 파일시스템 만들기

## 장치 이름

| 이름 | 뜻 |
|---|---|
| /dev/sda, sdb | SATA, SCSI, USB 디스크 |
| /dev/sda1 | 첫 디스크의 첫 파티션 |
| /dev/nvme0n1p1 | NVMe 디스크의 첫 파티션 |
| /dev/hda | 옛 IDE 디스크 |
| /dev/sr0 | CD, DVD |

## fdisk 내부 명령

| 키 | 뜻 |
|---|---|
| n | 새 파티션 |
| d | 삭제 |
| p | 표 보기 |
| t | 종류 변경 (82 스왑, 83 리눅스, 8e LVM, fd RAID) |
| w | 저장하고 종료 |
| q | 저장하지 않고 종료 |

- MBR: 주 파티션 최대 4개, 디스크 2TB 까지. GPT: 128개, 2TB 초과 가능.
- 논리 파티션 번호는 5 부터.
- partprobe 는 바뀐 파티션 표를 커널에 알린다.

## 파일시스템

| 명령 | 뜻 |
|---|---|
| mkfs -t ext4 /dev/sdb1 | ext4 로 포맷 (mkfs.ext4 와 같음) |
| mke2fs -j | ext3 생성 (저널링) |
| mkfs.xfs | XFS 생성 |
| e2fsck -f, fsck | 검사 (마운트 해제 후) |
| xfs_repair | XFS 복구 |
| tune2fs -l | ext 슈퍼블록 정보 보기 |
| tune2fs -c 30 | 30번 마운트마다 검사 |

- 저널링: ext3, ext4, XFS, ReiserFS, JFS. ext2 는 저널링 없음.

## 기출 스타일 5문제

1. fdisk 에서 변경 내용을 저장하고 끝내는 키는?
   ① s ② p ③ q ④ w
2. 저널링 기능이 없는 파일시스템은?
   ① ext3 ② ext2 ③ ext4 ④ XFS
3. 리눅스 LVM 파티션의 종류 코드는?
   ① 8e ② fd ③ 83 ④ 82
4. MBR 방식에서 첫 번째 논리 파티션의 번호는?
   ① 1 ② 3 ③ 5 ④ 4
5. ext 계열 파일시스템의 설정값을 조정하는 명령은?
   ① tune2fs ② blkid ③ mkfs.xfs ④ partprobe

---

정답: 1 ④ 2 ② 3 ① 4 ③ 5 ①

1. q 는 저장하지 않고 나간다.
2. ext3 는 ext2 에 저널링을 더한 것이다.
3. 82 스왑, 83 리눅스, fd RAID.
4. 1에서 4는 주 파티션과 확장 파티션이 쓴다.
5. 예: tune2fs -c 로 최대 마운트 횟수를 정한다.
