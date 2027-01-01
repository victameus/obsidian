# Day 26 · 압축 도구와 백업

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

## 기출 스타일 5문제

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

---

정답: 1 ③ 2 ③ 3 ④ 4 ① 5 ①

1. 압축률은 대체로 xz, bzip2, gzip, compress 순. tar 는 묶기만 한다.
2. gzip -l 은 크기와 압축률만 보여 준다.
3. 복구할 때 전체와 마지막 차등 두 개면 된다.
4. if 는 입력, of 는 출력, bs 는 블록 크기.
5. -a 는 속성 유지, -z 는 전송 압축, -n 은 시험 실행.
