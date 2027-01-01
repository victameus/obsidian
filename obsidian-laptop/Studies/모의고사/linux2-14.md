# Day 14 · 스왑, LVM, RAID

## 스왑

| 명령 | 뜻 |
|---|---|
| mkswap /dev/sdb2 | 스왑 영역 만들기 |
| swapon /dev/sdb2 | 켜기 (-s 는 현황) |
| swapoff /dev/sdb2 | 끄기 |
| free -h | 메모리와 스왑 확인 |
| dd if=/dev/zero of=/swap bs=1M count=1024 | 1GB 스왑 파일 만들기 |

## LVM 순서

물리 볼륨(PV) → 볼륨 그룹(VG) → 논리 볼륨(LV) → mkfs → mount

| 단계 | 만들기 | 보기 | 늘리기 |
|---|---|---|---|
| PV | pvcreate | pvs, pvdisplay | |
| VG | vgcreate | vgs, vgdisplay | vgextend |
| LV | lvcreate -L 10G -n data vg0 | lvs, lvdisplay | lvextend |

- LV 를 늘린 뒤 파일시스템도 늘린다. ext4 는 resize2fs, XFS 는 xfs_growfs.
- XFS 는 줄일 수 없다.

## RAID

| 레벨 | 방식 | 최소 디스크 | 쓸 수 있는 용량 |
|---|---|---|---|
| 0 | 스트라이핑 | 2 | 전부, 고장 대비 없음 |
| 1 | 미러링 | 2 | 1/2 |
| 5 | 분산 패리티 1개 | 3 | N-1 개 |
| 6 | 분산 패리티 2개 | 4 | N-2 개 |
| 10 | 미러링 후 스트라이핑 | 4 | 1/2 |

- 소프트웨어 RAID 관리: mdadm, 상태 확인: /proc/mdstat.

## 기출 스타일 5문제

1. LVM 구성 순서로 옳은 것은?
   ① pvcreate, lvcreate, vgcreate ② vgcreate, pvcreate, lvcreate ③ pvcreate, vgcreate, lvcreate ④ lvcreate, vgcreate, pvcreate
2. 1TB 디스크 4개로 RAID 5 를 구성하면 쓸 수 있는 용량은?
   ① 3TB ② 4TB ③ 2TB ④ 1TB
3. 디스크 2개가 동시에 고장 나도 데이터가 유지되는 것은?
   ① RAID 0 ② 디스크 2개짜리 RAID 1 ③ RAID 6 ④ RAID 5
4. 스왑 파티션을 사용하도록 켜는 명령은?
   ① swapon ② mkswap ③ swapoff ④ mount -t swap
5. 소프트웨어 RAID 의 상태를 볼 수 있는 파일은?
   ① /etc/fstab ② /proc/swaps ③ /proc/mounts ④ /proc/mdstat

---

정답: 1 ③ 2 ① 3 ③ 4 ① 5 ④

1. 물리 볼륨을 묶어 그룹을 만들고, 거기서 논리 볼륨을 나눈다.
2. 패리티에 디스크 1개분을 쓰므로 N-1 개.
3. RAID 6 은 패리티가 2개다.
4. mkswap 으로 만든 뒤 swapon 으로 켠다.
5. 구성과 관리는 mdadm 명령으로 한다.
