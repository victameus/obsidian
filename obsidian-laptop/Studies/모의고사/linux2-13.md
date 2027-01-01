# Day 13 · 디스크 사용량과 쿼터

## df 와 du

| 명령 | 뜻 |
|---|---|
| df -h | 읽기 쉬운 단위 |
| df -T | 파일시스템 종류 |
| df -i | inode 사용량 |
| du -sh dir | 합계만 |
| du -a | 파일까지 모두 |
| du --max-depth=1 | 한 단계만 |

- 용량은 남는데 파일을 못 만들면 inode 부족을 의심한다 (df -i).

## 쿼터 순서

1. fstab 옵션에 usrquota, grpquota 추가 후 `mount -o remount`
2. `quotacheck -avug` : 사용량 조사, aquota.user 와 aquota.group 생성
3. `edquota -u kim` : 한도 편집
4. `quotaon -a` : 시작
5. `repquota -a` : 전체 보고

| 명령 | 뜻 |
|---|---|
| quota kim | 한 사람의 사용량 |
| repquota | 파일시스템 전체 보고 |
| edquota -t | 유예 기간 설정 |
| edquota -p kim lee | kim 의 설정을 lee 에 복사 |
| setquota | 편집기 없이 한 줄로 설정 |

| 용어 | 뜻 |
|---|---|
| soft | 넘을 수 있지만 유예 기간 안에 줄여야 함 |
| hard | 절대 넘을 수 없음 |
| grace | soft 를 넘긴 뒤 유예 기간 (기본 7일) |
| blocks / inodes | 용량 제한 / 파일 개수 제한 |

- XFS 는 xfs_quota 를 쓴다.

## 기출 스타일 5문제

1. 쿼터에서 유예 기간 동안은 넘을 수 있는 한도는?
   ① block limit ② soft limit ③ grace limit ④ hard limit
2. kim 의 쿼터 설정을 lee 에게 그대로 복사하는 명령은?
   ① edquota -t kim lee ② quotaon kim lee ③ edquota -p kim lee ④ repquota kim lee
3. 디스크 공간은 남았는데 새 파일을 만들 수 없을 때 확인할 명령은?
   ① free -m ② du -s ③ df -i ④ df -h
4. 쿼터 기록 파일을 만들고 현재 사용량을 조사하는 명령은?
   ① quotaon ② quotacheck ③ edquota ④ quotaoff
5. 파일시스템 전체 사용자의 쿼터 현황을 보고하는 명령은?
   ① repquota -a ② quota -u ③ df -T ④ edquota -a

---

정답: 1 ② 2 ③ 3 ③ 4 ② 5 ①

1. hard 는 어떤 경우에도 넘을 수 없다.
2. -p 는 prototype, -t 는 유예 기간.
3. inode 를 다 쓰면 용량이 남아도 파일을 만들 수 없다.
4. 그 다음 edquota 로 한도를 정하고 quotaon 으로 켠다.
5. quota 는 개인, repquota 는 전체 보고.
