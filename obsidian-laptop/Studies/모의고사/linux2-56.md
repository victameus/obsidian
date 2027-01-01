# Day 56 · 회독 2. 디스크와 파일시스템

![MBR 파티션 배치](img/l11.svg)

![새 디스크를 쓰기까지](img/m11.svg)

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

## 모의 시나리오

**상황.** /home 이 가득 찼다. 새 2TB 디스크(/dev/sdc)로 옮기려 한다.

| 단계 | 명령 |
|---|---|
| 1 | fdisk /dev/sdc 로 파티션 하나 |
| 2 | mkfs.xfs /dev/sdc1 |
| 3 | mount /dev/sdc1 /mnt |
| 4 | rsync -aAXH /home/ /mnt/ (권한, ACL, 속성, 하드 링크까지) |
| 5 | blkid 로 UUID 확인, fstab 의 /home 줄 수정 |
| 6 | umount /mnt; mv /home /home.old; mkdir /home; mount -a |
| 7 | 확인한 뒤 /home.old 삭제 |

## 명령 결과만 보고 문제 찾기

| 결과 | 진단 |
|---|---|
| df -h 100%, df -i 12% | 큰 파일을 찾아 지운다 |
| df -h 40%, df -i 100% | 작은 파일이 너무 많다 |
| df -h 100%, du 합계 30% | 지운 파일을 잡고 있는 프로세스 |
| mount 에서 ro 로 표시 | 오류로 읽기 전용이 됨. dmesg 확인 후 fsck |

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** GPT(g)로 만들면 파티션 이름과 종류가 번호 대신 글자로 나온다

```
$ truncate -s 300M d.img; printf 'g\nn\n1\n\n+100M\nn\n2\n\n\nw\n' | fdisk d.img > /dev/null; fdisk -l d.img | tail -4

Device      Start    End Sectors  Size Type
d.img1       2048 206847  204800  100M Linux filesystem
d.img2     206848 614366  407519  199M Linux filesystem
```

**2.** XFS 는 300MB 이상이어야 만들 수 있다

```
$ truncate -s 50M f.img; mkfs.xfs -q f.img 2>&1 | head -1; truncate -s 320M f.img; mkfs.xfs -q -f f.img; file f.img
Filesystem should be larger than 300MB.
f.img: SGI XFS filesystem data (blksz 4096, inosz 512, v2 dirs)
```

**3.** -n 은 고치지 않고 검사만 한다

```
$ xfs_repair -n f.img 2>&1 | tail -1
No modify flag set, skipping filesystem flush and exiting.
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. GPT 파티션 나누기에 쓰는 도구
2. MBR 파티션을 나누는 기본 도구
3. ext4 확장 도구
4. XFS 확장 도구
5. ext4 설정 조정 도구

<details><summary>답 보기</summary>

1. `gdisk`
2. `fdisk`
3. `resize2fs`
4. `xfs_growfs`
5. `tune2fs`

</details>

6. 파일시스템 UUID 확인 도구
7. 한도 편집 도구 (쿼터)

<details><summary>답 보기</summary>

6. `blkid`
7. `edquota`

</details>

## 기출 스타일 8문제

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
6. 사용 중이던 파일시스템이 갑자기 읽기 전용(ro)으로 바뀌었다면 먼저 할 일은?
   ① 쿼터를 끈다 ② dmesg 로 디스크 오류를 확인한다 ③ chmod 777 을 실행한다 ④ 바로 포맷한다
7. 권한, ACL, 하드 링크까지 유지하며 /home 을 옮기기에 알맞은 명령은?
   ① scp -r ② cp -r ③ rsync -aAXH ④ mv -f
8. fdisk 안에서 GPT 파티션 표를 새로 만드는 키는?
   ① o ② n ③ g ④ t

## 외부 자료

- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EB%94%94%EC%8A%A4%ED%81%AC%EC%99%80%20%ED%8C%8C%EC%9D%BC%EC%8B%9C%EC%8A%A4%ED%85%9C)

---

정답: 1 ① 2 ④ 3 ④ 4 ② 5 ② 6 ② 7 ③ 8 ③

1. 파티션을 나누고, 포맷하고, 마운트한다.
2. 마운트된 상태에서 고치면 데이터가 깨질 수 있다.
3. resize2fs 는 ext 계열용.
4. MBR 은 2TB 까지만 다룬다.
5. 루트는 1, 나머지는 2, 검사하지 않으면 0.
6. 커널이 손상을 막으려고 읽기 전용으로 바꾼 것이다.
7. a 기본 속성, A ACL, X 확장 속성, H 하드 링크.
8. o 는 MBR(DOS) 파티션 표를 만든다.
