# Day 26 · 압축 도구와 백업

![증분 백업과 차등 백업 (월요일은 전체)](img/l26.svg)

![압축 도구별 결과 (위 실습, 원본 1,289 KB)](img/m26.svg)

## 압축 명령

| 묶음 | 압축 | 풀기 | 내용 보기 | 확장자 |
|---|---|---|---|---|
| compress | compress | uncompress | zcat | .Z |
| gzip | gzip | gunzip, gzip -d | zcat | .gz |
| bzip2 | bzip2 | bunzip2, bzip2 -d | bzcat | .bz2 |
| xz | xz | unxz, xz -d | xzcat | .xz |
| zip | zip | unzip | unzip -l | .zip |

- 압축률은 대체로 xz, bzip2, gzip, compress 순으로 좋다. 속도는 gzip 이 빠르다.
- gzip, bzip2, xz 는 원본을 지우고 압축 파일만 남긴다. 남기려면 -k.
- 디렉토리는 tar 로 묶은 뒤 압축한다. zip 은 -r 로 직접 가능.
- gzip -1 은 빠르게, -9 는 가장 작게. `gzip -l` 은 압축률 보기.

## 백업 도구

| 도구 | 예 |
|---|---|
| cpio | find . 결과를 파이프로 넘겨 cpio -ocv > a.cpio, 풀기 cpio -icdv < a.cpio |
| dd | dd if=/dev/sda of=/dev/sdb bs=1M (통째로 복제) |
| dump, restore | ext 파일시스템 백업, 레벨 0 이 전체 |
| rsync | rsync -avz --delete 원본/ 대상/ (바뀐 것만) |

## 백업 종류

| 종류 | 내용 | 복구 |
|---|---|---|
| 전체 | 모두 | 한 번에 |
| 증분 | 직전 백업 이후 바뀐 것 | 전체 + 모든 증분 |
| 차등 | 마지막 전체 이후 바뀐 것 | 전체 + 마지막 차등 |

## 풀어서 이해하기

- 압축률과 시간은 맞바꿈이다. 자주 쓰는 백업은 gzip, 오래 보관할 것은 xz 가 어울린다.
- 증분은 매일 백업이 빠르고 복구가 번거롭다. 차등은 그 반대다. 복구에 필요한 묶음 수로 구분하면 쉽다.
- rsync 는 바뀐 부분만 보내 두 번째부터 빠르다. 원본 끝의 `/` 유무에 따라 디렉토리째 복사할지 내용만 복사할지가 달라진다.
- dd 는 of 를 틀리면 디스크를 통째로 덮어쓴다. 실행 전에 lsblk 로 이름을 두 번 확인한다.

## 백업 계획 계산

전체 100GB, 하루에 5GB 씩 바뀌는 서버를 일요일마다 전체 백업한다고 하자.

| 요일 | 증분 크기 | 차등 크기 |
|---|---|---|
| 월 | 5 | 5 |
| 화 | 5 | 10 |
| 수 | 5 | 15 |
| 목 | 5 | 20 |
| 금 | 5 | 25 |
| 토 | 5 | 30 |
| 합계 | 30GB | 105GB |
| 토요일 복구에 필요한 묶음 | 일 + 6개 | 일 + 1개 |

증분은 저장 공간이 적고, 차등은 복구가 간단하다.

## dump 레벨

| 레벨 | 백업 대상 |
|---|---|
| 0 | 전체 |
| 1 | 레벨 0 이후 바뀐 것 |
| 2 | 레벨 1 이후 바뀐 것 |

`dump -0u -f /backup/home.dump /home` 의 u 는 /etc/dumpdates 에 기록을 남긴다. 복원은 `restore -rf`, 대화형으로 골라 꺼낼 때는 `restore -if`.

## rsync 경로의 슬래시

| 명령 | 결과 |
|---|---|
| rsync -a src dst/ | dst/src/ 안에 복사 |
| rsync -a src/ dst/ | dst/ 안에 내용만 복사 |

중요한 동기화 전에는 `-n` 으로 시험 실행해 무엇이 지워지는지 먼저 본다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 20만 줄 파일을 세 방식으로 압축해 크기를 비교한다. xz 가 가장 작다

```
$ seq 1 200000 > n; for z in gzip bzip2 xz; do $z -k n; done; ls -l n* | awk '{print $5, $9}'
1288895 n
255637 n.bz2
428474 n.gz
47552 n.xz
```

**2.** 압축 전후 크기와 비율

```
$ gzip -l n.gz
         compressed        uncompressed  ratio uncompressed_name
             428474             1288895  66.8% n
```

**3.** 풀지 않고 앞과 뒤를 본다

```
$ zcat n.gz | head -2; xzcat n.xz | tail -1
1
2
200000
```

**4.** --delete 때문에 대상에서도 b 가 지워졌다

```
$ mkdir s; echo 1 > s/a; echo 2 > s/b; rsync -a s/ bk/; rm s/b; echo 3 > s/c; rsync -av --delete s/ bk/ | head -4
sending incremental file list
deleting b
c
```

**5.** cpio 는 표준 입력으로 받은 목록을 묶는다

```
$ find s | cpio -ocv > s.cpio; cpio -itv < s.cpio 2>/dev/null | awk '{print $1, $NF}'
s
s/a
s/c
1 block
drwxr-xr-x s
-rw-r--r-- s/a
-rw-r--r-- s/c
```

**6.** 5MB 를 썼다는 보고

```
$ dd if=/dev/zero of=z bs=1M count=5 2>&1 | tail -1 | cut -d, -f1
5242880 bytes (5.2 MB
```

**7.** 두 번째 묶음에는 새로 만든 파일만 들어 있다

```
$ mkdir w; echo a > w/1; tar -g w.snar -cf full.tar w; echo b > w/2; tar -g w.snar -cf inc.tar w; tar tf inc.tar
w/
w/2
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 원본을 남기고 gzip 으로 압축하기
2. 가장 작게 gzip 압축하기
3. bz2 파일을 풀기
4. xz 파일을 풀기
5. gz 파일을 풀지 않고 내용 보기

<details><summary>답 보기</summary>

1. `gzip -k a`
2. `gzip -9 a`
3. `bunzip2 a.bz2`
4. `unxz a.xz`
5. `zcat a.gz`

</details>

6. 디렉토리를 zip 으로 압축하기
7. 지워진 것까지 똑같이 맞추며 동기화하기
8. 디스크를 통째로 복제하기

<details><summary>답 보기</summary>

6. `zip -r a.zip dir`
7. `rsync -av --delete src/ dst/`
8. `dd if=/dev/sda of=/dev/sdb bs=1M`

</details>

## 기출 스타일 10문제

1. 같은 텍스트 파일을 가장 작게 압축하는 편인 도구는?
   ① compress ② tar ③ xz ④ gzip
2. gzip 압축 파일을 풀지 않고 내용을 화면에 보는 명령은?
   ① cat ② bzcat ③ zcat ④ gzip -l
3. 마지막 전체 백업 이후 바뀐 것을 매번 모두 백업하는 방식은?
   ① 미러링 ② 전체 백업 ③ 증분 백업 ④ 차등 백업
4. 디스크 전체를 블록 단위로 그대로 복제할 수 있는 명령은?
   ① dd ② tar ③ cpio ④ cp
5. 원본에서 지운 파일을 백업 쪽에서도 지우는 rsync 옵션은?
   ① --delete ② --remove ③ -n ④ -z
6. rsync -a src/ dst/ 의 결과는?
   ① src 가 지워진다 ② dst/src 가 만들어진다 ③ src 안의 내용이 dst 바로 아래에 복사된다 ④ dst 가 src 로 복사된다
7. 실제로 복사하지 않고 무엇이 바뀌는지만 보는 rsync 옵션은?
   ① -z ② -n ③ -u ④ -v
8. dump 로 백업한 것을 골라서 꺼내는 대화형 복원 명령은?
   ① dump -0u ② restore -rf ③ cpio -itv ④ restore -if
9. 일요일 전체, 월~토 차등 백업일 때 목요일 자료를 복구하는 데 필요한 것은?
   ① 일요일부터 목요일까지 모두 ② 수요일과 목요일 차등 ③ 일요일 전체와 목요일 차등 ④ 목요일 차등만
10. dump 기록이 저장되는 파일은?
   ① /etc/exports ② /var/log/dump ③ /etc/dumpdates ④ /etc/fstab

## 외부 자료

- [위키백과: 증분 백업](https://ko.wikipedia.org/wiki/%EC%A6%9D%EB%B6%84_%EB%B0%B1%EC%97%85)
- [gzip 설명서](https://linux.die.net/man/1/gzip)
- [xz 설명서](https://linux.die.net/man/1/xz)
- [rsync 설명서](https://man7.org/linux/man-pages/man1/rsync.1.html)
- [cpio 설명서](https://linux.die.net/man/1/cpio)
- [dd 설명서](https://man7.org/linux/man-pages/man1/dd.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%95%95%EC%B6%95%20%EB%8F%84%EA%B5%AC%EC%99%80%20%EB%B0%B1%EC%97%85)

---

정답: 1 ③ 2 ③ 3 ④ 4 ① 5 ① 6 ③ 7 ② 8 ④ 9 ③ 10 ③

1. 압축률은 대체로 xz, bzip2, gzip, compress 순. tar 는 묶기만 한다.
2. gzip -l 은 크기와 압축률만 보여 준다.
3. 복구할 때 전체와 마지막 차등 두 개면 된다.
4. if 는 입력, of 는 출력, bs 는 블록 크기.
5. -a 는 속성 유지, -z 는 전송 압축, -n 은 시험 실행.
6. 끝의 슬래시가 없으면 디렉토리째 복사된다.
7. dry run. --delete 를 쓰기 전에 꼭 확인한다.
8. -r 은 전체 복원.
9. 차등은 전체 이후의 변화를 모두 담고 있다.
10. u 옵션을 쓸 때 날짜와 레벨이 남는다.
