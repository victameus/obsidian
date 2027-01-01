# Day 12 · 마운트와 /etc/fstab

![/etc/fstab 한 줄의 6필드](img/l12.svg)

![마운트는 디렉토리를 새 디스크의 입구로 바꾼다](img/m12.svg)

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

## 풀어서 이해하기

- 마운트는 디렉토리를 장치의 입구로 바꾸는 일이다. 원래 그 디렉토리에 있던 파일은 지워지지 않고 가려질 뿐이다.
- /dev/sdb 같은 이름은 꽂는 순서에 따라 바뀔 수 있다. 그래서 fstab 에는 바뀌지 않는 UUID 를 적는다.
- fstab 을 잘못 적으면 부팅이 멈출 수 있다. 저장한 뒤 `mount -a` 로 먼저 시험하고, 외장 디스크에는 nofail 을 붙인다.
- busy 오류는 누군가 그 안의 파일을 열고 있거나 그 디렉토리에 들어가 있다는 뜻이다. 내 셸이 범인일 때가 많다.

## 마운트가 안 될 때

| 오류 문구 | 원인 | 확인 |
|---|---|---|
| wrong fs type, bad superblock | 종류가 틀렸거나 포맷 안 됨 | blkid, file -s |
| mount point does not exist | 디렉토리가 없음 | mkdir -p |
| target is busy | 누가 쓰고 있음 | fuser -m, lsof |
| permission denied | root 가 아님 | sudo, fstab 의 user |
| can't find in /etc/fstab | 장치나 지점만 적었는데 fstab 에 없음 | 둘 다 적기 |

## fstab 예제 네 줄 해설

| 줄 | 해설 |
|---|---|
| UUID=ab12 / ext4 defaults 1 1 | 루트는 검사 순서 1 |
| UUID=cd34 /home xfs defaults 0 0 | XFS 는 부팅 때 fsck 하지 않아 0 |
| UUID=ef56 none swap sw 0 0 | 스왑은 지점이 없어 none 또는 swap |
| //nas/data /mnt cifs credentials=/root/.smb,_netdev 0 0 | 네트워크가 켜진 뒤 마운트 |

## bind 마운트

`mount --bind /data/www /var/www` 는 디렉토리를 다른 곳에도 보이게 한다. 심볼릭 링크를 따라가지 않는 프로그램에 유용하다. 컨테이너의 볼륨도 이 원리다.

## 옵션 조합 예

- /tmp 에는 `nosuid,noexec,nodev` 를 걸어 악성 파일 실행을 막는다.
- SSD 에는 `noatime` 으로 읽을 때마다 시간을 쓰는 일을 줄인다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 라벨을 붙여 포맷하고 UUID 를 확인한다

```
$ truncate -s 32M fs.img; mkfs.ext4 -q -L data fs.img; blkid fs.img | sed 's/UUID="[^"]*"/UUID="(생략)"/'
fs.img: LABEL="data" UUID="(생략)" TYPE="ext4"
```

**2.** 커널이 알고 있는 마운트 목록

```
$ grep -E ' /proc | /dev ' /proc/mounts
proc /proc proc rw,nosuid,nodev,noexec,relatime 0 0
tmpfs /dev tmpfs rw,nosuid,size=65536k,mode=755,inode64 0 0
```

**3.** findmnt 는 나무 모양으로 보여 주는 도구다

```
$ findmnt -n -o TARGET,FSTYPE /proc
/proc  proc
```

**4.** /data 안에 들어가 있는 셸과 프로세스가 범인으로 나온다

```
$ mkdir -p /data; cd /data; sleep 100 & sleep 0.3; fuser -v /data 2>&1 | head -4
                     USER        PID ACCESS COMMAND
/data:               root          8 ..c.. bash
                     root         16 ..c.. sleep
                     root         19 ..c.. head
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 읽기 전용으로 마운트하기
2. ISO 파일을 마운트하기
3. 루트를 읽기쓰기로 다시 마운트하기
4. fstab 의 항목을 모두 마운트하기
5. 마운트 해제하기

<details><summary>답 보기</summary>

1. `mount -o ro /dev/sdb1 /mnt`
2. `mount -o loop a.iso /mnt`
3. `mount -o remount,rw /`
4. `mount -a`
5. `umount /mnt`

</details>

6. 사용 중인 프로세스 찾기
7. 장치의 UUID 보기
8. CD 꺼내기

<details><summary>답 보기</summary>

6. `fuser -m /mnt`
7. `blkid /dev/sdb1`
8. `eject`

</details>

## 기출 스타일 10문제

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
6. fstab 에서 네트워크가 연결된 뒤에 마운트하게 하는 옵션은?
   ① noauto ② remount ③ _netdev ④ async
7. 읽을 때마다 접근 시간을 기록하지 않게 하는 마운트 옵션은?
   ① nosuid ② noatime ③ norelatime ④ nodev
8. 이미 있는 디렉토리를 다른 위치에서도 보이게 하는 마운트는?
   ① mount -t tmpfs ② mount -o loop ③ mount --bind ④ mount -a
9. fstab 에서 스왑 항목의 마운트 지점 칸에 적는 것은?
   ① /dev/swap ② /boot ③ none 또는 swap ④ /
10. 마운트 지점에 원래 있던 파일은 마운트하면 어떻게 되는가?
   ① 읽기 전용이 된다 ② 가려졌다가 해제하면 다시 보인다 ③ 영구히 삭제된다 ④ 새 장치로 복사된다

## 외부 자료

- [mount 설명서](https://man7.org/linux/man-pages/man8/mount.8.html)
- [fstab 설명서](https://man7.org/linux/man-pages/man5/fstab.5.html)
- [umount 설명서](https://man7.org/linux/man-pages/man8/umount.8.html)
- [blkid 설명서](https://man7.org/linux/man-pages/man8/blkid.8.html)
- [fuser 설명서](https://man7.org/linux/man-pages/man1/fuser.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EB%A7%88%EC%9A%B4%ED%8A%B8%EC%99%80%20/etc/fstab)

---

정답: 1 ④ 2 ③ 3 ① 4 ④ 5 ③ 6 ③ 7 ② 8 ③ 9 ③ 10 ②

1. 장치, 지점, 종류, 옵션, dump, fsck 순서다.
2. lsblk -f 로도 볼 수 있다.
3. fstab 수정 뒤 오류 확인에도 쓴다.
4. fuser 나 lsof 로 찾아 종료한 뒤 해제한다.
5. nosuid 는 SetUID 만 무시한다.
6. NFS 나 CIFS 에 붙인다.
7. 쓰기 횟수가 줄어 SSD 에 유리하다.
8. loop 는 이미지 파일을 장치처럼 마운트한다.
9. 디렉토리에 연결하지 않기 때문이다.
10. 그래서 빈 디렉토리에 마운트하는 것이 좋다.
