# Day 14 · 스왑, LVM, RAID

![LVM: PV → VG → LV 순서로 쌓는다](img/l14.svg)

![RAID 별 데이터 배치 (P, Q 는 패리티)](img/l14b.svg)

![LV 를 늘리는 네 단계](img/m14.svg)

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

## 풀어서 이해하기

- LVM 의 장점은 나중에 늘릴 수 있다는 것이다. 디스크를 추가하면 pvcreate, vgextend, lvextend, 파일시스템 확장 순서로 이어진다.
- RAID 는 백업이 아니다. 실수로 지운 파일은 모든 디스크에서 동시에 지워진다.
- RAID 5 는 디스크 1개가 고장 나도 나머지 데이터와 패리티를 계산해 복원한다. 복원 중에 하나 더 고장 나면 끝이라 큰 디스크에는 RAID 6 을 쓴다.
- 스왑은 메모리가 모자랄 때 쓰는 디스크 공간이다. 느리기 때문에 많이 쓰인다면 메모리를 늘려야 한다.

## LVM 으로 용량 늘리는 전체 과정

/data (ext4, vg0 의 data) 가 부족해 새 디스크 /dev/sdd 를 더한다.

| 순서 | 명령 | 확인 |
|---|---|---|
| 1 | pvcreate /dev/sdd | pvs |
| 2 | vgextend vg0 /dev/sdd | vgs 의 VFree 증가 |
| 3 | lvextend -l +100%FREE /dev/vg0/data | lvs |
| 4 | resize2fs /dev/vg0/data | df -h /data |

서비스를 멈추지 않고 할 수 있다. 3번에 `-r` 을 붙이면 4번까지 한꺼번에 처리한다.

## 스냅샷

`lvcreate -s -L 2G -n snap /dev/vg0/data` 는 그 순간의 모습을 남긴다. 바뀌는 블록만 옛 내용을 따로 보관하므로 금방 만들어진다. 백업을 뜬 뒤 `lvremove` 로 지운다.

## RAID 용량과 고장 허용

| 디스크 6개 (1TB) | 용량 | 견디는 고장 |
|---|---|---|
| RAID 0 | 6TB | 0개 |
| RAID 1 (6벌) | 1TB | 5개 |
| RAID 5 | 5TB | 1개 |
| RAID 6 | 4TB | 2개 |
| RAID 10 | 3TB | 짝마다 1개 |

## mdadm

- 만들기: `mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sd{b,c,d}1`
- 상태: `mdadm --detail /dev/md0`
- 고장 난 디스크 교체: `--fail`, `--remove`, `--add` 순서

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 64MB 파일을 스왑 영역으로 만든다. 권한은 600 이어야 한다

```
$ dd if=/dev/zero of=swap bs=1M count=64 status=none; chmod 600 swap; mkswap swap | sed 's/UUID=.*/UUID=(생략)/'
Setting up swapspace version 1, size = 64 MiB (67104768 bytes)
no label, UUID=(생략)
```

**2.** 메모리와 스왑의 전체와 사용량. 이 서버의 실제 값이다

```
$ free -h
               total        used        free      shared  buff/cache   available
Mem:            15Gi       9.8Gi       594Mi       1.3Gi       6.4Gi       5.4Gi
Swap:          2.0Gi       2.0Gi       0.0Ki
```

**3.** 소프트웨어 RAID 가 없으면 비어 있다

```
$ cat /proc/mdstat 2>/dev/null | head -2
Personalities :
unused devices: <none>
```

**4.** 디스크 수에 따른 사용 가능 용량

```
$ for n in 3 4 6; do echo "1TB 디스크 $n개: RAID0 ${n}TB, RAID5 $((n-1))TB, RAID6 $((n-2))TB"; done
1TB 디스크 3개: RAID0 3TB, RAID5 2TB, RAID6 1TB
1TB 디스크 4개: RAID0 4TB, RAID5 3TB, RAID6 2TB
1TB 디스크 6개: RAID0 6TB, RAID5 5TB, RAID6 4TB
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 물리 볼륨 만들기
2. 볼륨 그룹 만들기
3. 볼륨 그룹에 디스크 더하기
4. 10GB 논리 볼륨 만들기
5. 논리 볼륨을 5GB 늘리기

<details><summary>답 보기</summary>

1. `pvcreate /dev/sdb1`
2. `vgcreate vg0 /dev/sdb1`
3. `vgextend vg0 /dev/sdc1`
4. `lvcreate -L 10G -n data vg0`
5. `lvextend -L +5G /dev/vg0/data`

</details>

6. 늘린 뒤 ext4 파일시스템 확장하기
7. 늘린 뒤 XFS 파일시스템 확장하기
8. 스왑 영역으로 만들기
9. 스왑 끄기

<details><summary>답 보기</summary>

6. `resize2fs /dev/vg0/data`
7. `xfs_growfs /data`
8. `mkswap /dev/sdb2`
9. `swapoff /dev/sdb2`

</details>

## 기출 스타일 10문제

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
6. lvextend 에서 파일시스템까지 함께 늘려 주는 옵션은?
   ① -l ② -n ③ -r ④ -s
7. 볼륨 그룹의 남은 공간을 모두 쓰도록 늘리는 표현은?
   ① -n all ② -L 100% ③ -l +100%FREE ④ -s FREE
8. 1TB 디스크 4개로 RAID 10 을 만들면 쓸 수 있는 용량은?
   ① 1TB ② 4TB ③ 3TB ④ 2TB
9. 백업을 위해 특정 시점의 LV 모습을 그대로 남기는 기능은?
   ① 저널링 ② 스트라이핑 ③ 미러링 ④ 스냅샷
10. 스왑 파일의 권한으로 알맞은 것은?
   ① 777 ② 755 ③ 600 ④ 644

## 외부 자료

- [위키백과: RAID](https://ko.wikipedia.org/wiki/RAID)
- [위키백과: 논리 볼륨 관리](https://ko.wikipedia.org/wiki/%EB%85%BC%EB%A6%AC_%EB%B3%BC%EB%A5%A8_%EA%B4%80%EB%A6%AC)
- [lvm 설명서](https://man7.org/linux/man-pages/man8/lvm.8.html)
- [mdadm 설명서](https://man7.org/linux/man-pages/man8/mdadm.8.html)
- [swapon 설명서](https://man7.org/linux/man-pages/man8/swapon.8.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%8A%A4%EC%99%91%2C%20LVM%2C%20RAID)

---

정답: 1 ③ 2 ① 3 ③ 4 ① 5 ④ 6 ③ 7 ③ 8 ④ 9 ④ 10 ③

1. 물리 볼륨을 묶어 그룹을 만들고, 거기서 논리 볼륨을 나눈다.
2. 패리티에 디스크 1개분을 쓰므로 N-1 개.
3. RAID 6 은 패리티가 2개다.
4. mkswap 으로 만든 뒤 swapon 으로 켠다.
5. 구성과 관리는 mdadm 명령으로 한다.
6. resize2fs 나 xfs_growfs 를 대신 실행해 준다.
7. 대문자 L 은 크기, 소문자 l 은 개수나 비율이다.
8. 두 개씩 미러링한 뒤 스트라이핑하므로 절반.
9. lvcreate -s 로 만든다.
10. 메모리 내용이 담기므로 다른 사용자가 읽으면 안 된다.
