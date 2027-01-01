# Day 11 · 파티션과 파일시스템 만들기

![MBR 파티션 배치](img/l11.svg)

![새 디스크를 쓰기까지](img/m11.svg)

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

## 풀어서 이해하기

- 파티션은 땅 나누기, 파일시스템은 그 위에 건물 짓기, 마운트는 주소를 붙이는 일이다. 세 단계를 모두 해야 쓸 수 있다.
- fdisk 는 w 를 누르기 전까지 디스크에 아무것도 쓰지 않는다. 실수했으면 q 로 나가면 된다.
- 저널링은 바꿀 내용을 먼저 일지에 적는 방식이다. 갑자기 꺼져도 일지만 보고 빨리 복구한다.
- ext4 는 기본으로 5% 를 root 몫으로 남긴다. df 에서 전체와 사용 가능 용량이 맞지 않는 이유다.

## 파일시스템 안쪽 구조 (ext4)

| 구역 | 들어 있는 것 |
|---|---|
| 슈퍼블록 | 전체 크기, 블록 크기, 남은 블록과 inode 수. 여러 곳에 사본을 둠 |
| 그룹 디스크립터 | 각 블록 그룹의 위치 정보 |
| 비트맵 | 어떤 블록과 inode 가 쓰이는지 0 과 1 로 표시 |
| inode 표 | 파일마다의 권한, 크기, 데이터 위치 |
| 데이터 블록 | 실제 내용 |
| 저널 | 바꾸기 전에 적어 두는 일지 |

슈퍼블록이 깨졌다면 `dumpe2fs /dev/sdb1` 으로 사본 위치를 찾아 `e2fsck -b 32768 /dev/sdb1` 로 복구한다.

## 블록 크기 고르기

1KB 파일 하나도 블록 하나(보통 4KB)를 차지한다. 작은 파일이 아주 많으면 낭비가 커지고 inode 가 먼저 바닥날 수 있다. 포맷할 때 `mkfs.ext4 -b 1024 -i 4096` 으로 블록 크기와 inode 비율을 정한다.

## 파일시스템 비교

| 이름 | 특징 |
|---|---|
| ext2 | 저널 없음. 단순 |
| ext3 | ext2 + 저널. ext2 에서 tune2fs -j 로 변환 |
| ext4 | 16TB 파일, 1EB 볼륨. 지연 할당, 익스텐트 |
| XFS | 대용량, 병렬 입출력에 강함. 줄일 수 없음. RHEL 기본 |
| Btrfs | 스냅샷, 압축, 여러 디스크 묶기 |
| vfat, ntfs, iso9660 | FAT32 USB, 윈도우, CD |

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 200MB 짜리 파일을 디스크처럼 써서 주 파티션, 확장, 논리(스왑) 파티션을 만든다. 논리 파티션은 5번부터다

```
$ truncate -s 200M disk.img; printf 'n\np\n1\n\n+100M\nn\ne\n2\n\n\nn\n\n\nt\n5\n82\nw\n' | fdisk disk.img > /dev/null; fdisk -l disk.img
Disk disk.img: 200 MiB, 209715200 bytes, 409600 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xbe080517

Device     Boot  Start    End Sectors  Size Id Type
disk.img1         2048 206847  204800  100M 83 Linux
disk.img2       206848 409599  202752   99M  5 Extended
disk.img5       208896 409599  200704   98M 82 Linux swap / Solaris
```

**2.** 64MB 파일을 ext4 로 포맷한다

```
$ truncate -s 64M fs.img; mkfs.ext4 -q fs.img; file fs.img | cut -c1-70
fs.img: Linux rev 1.0 ext4 filesystem data, UUID=fd139fe4-f53b-44c8-bc
```

**3.** 예약 블록 3276개가 root 몫 5% 다

```
$ tune2fs -l fs.img | grep -E 'Inode count|Block size|Reserved block count|Mount count|Maximum mount'
Inode count:              16384
Reserved block count:     3276
Block size:               1024
Mount count:              0
Maximum mount count:      -1
```

**4.** 30번 마운트마다 검사하도록 바꾼다

```
$ tune2fs -c 30 fs.img; tune2fs -l fs.img | grep Maximum
tune2fs 1.46.5 (30-Dec-2021)
Setting maximal mount count to 30
Maximum mount count:      30
```

**5.** 검사 결과 요약

```
$ e2fsck -fy fs.img 2>&1 | tail -2
Pass 5: Checking group summary information
fs.img: 11/16384 files (0.0% non-contiguous), 9513/65536 blocks
```

**6.** lsblk 의 버전 확인

```
$ lsblk --version
lsblk from util-linux 2.37.4
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. /dev/sdb1 을 ext4 로 포맷하기
2. /dev/sdb1 을 XFS 로 포맷하기
3. 모든 디스크의 파티션 표 보기
4. ext4 파일시스템을 강제로 검사하기
5. ext4 슈퍼블록 정보 보기

<details><summary>답 보기</summary>

1. `mkfs -t ext4 /dev/sdb1`
2. `mkfs.xfs /dev/sdb1`
3. `fdisk -l`
4. `e2fsck -f /dev/sdb1`
5. `tune2fs -l /dev/sdb1`

</details>

6. XFS 파일시스템 복구하기
7. 바뀐 파티션 표를 커널에 알리기
8. 블록 장치를 나무 모양으로 보기

<details><summary>답 보기</summary>

6. `xfs_repair /dev/sdb1`
7. `partprobe`
8. `lsblk`

</details>

## 기출 스타일 10문제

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
6. 파일시스템의 크기와 남은 블록 수 같은 전체 정보가 저장된 곳은?
   ① inode ② MBR ③ 슈퍼블록 ④ 데이터 블록
7. ext2 파일시스템을 데이터를 지우지 않고 ext3 로 바꾸는 명령은?
   ① mkfs -t ext3 ② tune2fs -j ③ resize2fs ④ e2fsck -f
8. 크기를 줄일 수 없는 파일시스템은?
   ① ext3 ② ext4 ③ XFS ④ ext2
9. 작은 파일이 아주 많은 서버에서 포맷할 때 늘려야 하는 것은?
   ① 저널 크기 ② 예약 블록 비율 ③ 블록 크기 ④ inode 개수
10. CD-ROM 에 쓰는 파일시스템은?
   ① vfat ② ntfs ③ xfs ④ iso9660

## 외부 자료

- [위키백과: 저널링 파일 시스템](https://ko.wikipedia.org/wiki/%EC%A0%80%EB%84%90%EB%A7%81_%ED%8C%8C%EC%9D%BC_%EC%8B%9C%EC%8A%A4%ED%85%9C)
- [fdisk 설명서](https://man7.org/linux/man-pages/man8/fdisk.8.html)
- [mkfs 설명서](https://man7.org/linux/man-pages/man8/mkfs.8.html)
- [tune2fs 설명서](https://man7.org/linux/man-pages/man8/tune2fs.8.html)
- [lsblk 설명서](https://man7.org/linux/man-pages/man8/lsblk.8.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%ED%8C%8C%ED%8B%B0%EC%85%98%EA%B3%BC%20%ED%8C%8C%EC%9D%BC%EC%8B%9C%EC%8A%A4%ED%85%9C%20%EB%A7%8C%EB%93%A4%EA%B8%B0)

---

정답: 1 ④ 2 ② 3 ① 4 ③ 5 ① 6 ③ 7 ② 8 ③ 9 ④ 10 ④

1. q 는 저장하지 않고 나간다.
2. ext3 는 ext2 에 저널링을 더한 것이다.
3. 82 스왑, 83 리눅스, fd RAID.
4. 1에서 4는 주 파티션과 확장 파티션이 쓴다.
5. 예: tune2fs -c 로 최대 마운트 횟수를 정한다.
6. 손상에 대비해 여러 곳에 사본을 둔다.
7. 저널을 추가하는 것이다. mkfs 는 내용을 지운다.
8. ext 계열은 마운트를 해제하고 resize2fs 로 줄일 수 있다.
9. 파일 하나가 inode 하나를 쓴다.
10. DVD 는 UDF 도 쓴다.
