# Day 13 · 디스크 사용량과 쿼터

![쿼터의 soft 와 hard](img/l13.svg)

![디스크가 찼을 때 원인 찾기](img/m13.svg)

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

## 풀어서 이해하기

- df 는 파일시스템에 물어보고, du 는 파일을 하나씩 더한다. 지웠는데 프로세스가 열고 있는 파일은 du 에 안 보이고 df 에는 남아 두 값이 달라진다.
- 그럴 때는 `lsof +L1` 로 지워졌지만 열려 있는 파일을 찾고 그 프로세스를 재시작한다.
- 쿼터는 파일시스템 단위로 건다. 디렉토리 하나에만 거는 것이 아니다.
- 용량(block)과 개수(inode) 두 가지를 따로 제한할 수 있다.

## 디스크가 가득 찼을 때 순서

1. `df -h` 로 어느 파일시스템인지 찾는다.
2. `df -i` 로 용량이 아니라 inode 문제인지 확인한다.
3. `du -xh --max-depth=1 / 2>/dev/null` 를 크기순으로 정렬해 큰 디렉토리를 따라 내려간다.
4. `lsof +L1` 로 지워졌지만 열려 있는 파일을 찾는다.
5. 로그라면 지우지 말고 `truncate -s 0 로그파일` 로 비운다.

로그 파일을 rm 으로 지우면 프로그램이 계속 붙잡고 있어 공간이 돌아오지 않는다. 비우기가 안전하다.

## 쿼터 숫자 계산

edquota 화면의 blocks 단위는 1KB 다.

| 원하는 한도 | 적을 값 |
|---|---|
| soft 900MB | 921600 |
| hard 1GB | 1048576 |
| 파일 1만 개 | inodes hard 10000 |

soft 를 넘기면 repquota 결과의 첫 칸이 `+-` 로 바뀌고 유예 시간이 표시된다. 앞의 + 는 블록, 뒤의 + 는 inode 초과다.

## XFS 쿼터

마운트 옵션 `uquota` 를 쓰고 `xfs_quota -x -c 'limit bsoft=900m bhard=1g kim' /home` 처럼 한 줄로 정한다. quotacheck 는 필요 없다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 종류와 사용률을 함께 본다

```
$ df -hT / | cut -c1-70
Filesystem     Type     Size  Used Avail Use% Mounted on
overlay        overlay  1.8T  144G  1.6T   9% /
```

**2.** inode 를 얼마나 썼는지

```
$ df -i /
Filesystem        Inodes   IUsed     IFree IUse% Mounted on
overlay        122068992 1756956 120312036    2% /
```

**3.** 3MB 와 8MB 파일을 만든다

```
$ mkdir -p q/a q/b; truncate -s 0 q/e; dd if=/dev/zero of=q/a/f bs=1M count=3 status=none; dd if=/dev/zero of=q/b/f bs=1M count=8 status=none
```

**4.** 디렉토리마다의 크기

```
$ du -h q; du -sh q
3.1M    q/a
8.1M    q/b
12M     q
12M     q
```

**5.** 큰 것부터 정렬

```
$ du -h --max-depth=1 q | sort -rh
12M     q
8.1M    q/b
3.1M    q/a
```

**6.** 구멍 난 파일은 보이는 크기와 실제 사용량이 다르다

```
$ truncate -s 1G sparse; ls -lh sparse | awk '{print $5}'; du -h sparse
1.0G
0       sparse
```

**7.** 지웠지만 열려 있는 파일이 공간을 붙잡고 있다(NLINK 0)

```
$ tail -f /dev/null > held & sleep 0.2; exec 7>big; dd if=/dev/zero bs=1M count=5 status=none >&7; rm big; lsof +L1 2>/dev/null | awk 'NR==1||/big/' | head -2
COMMAND PID USER   FD   TYPE DEVICE SIZE/OFF NLINK     NODE NAME
bash      8 root    7w   REG  0,836  5242880     0 57171602 /root/w/big (deleted)
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 파일시스템 종류까지 함께 사용량 보기
2. inode 사용량 보기
3. 디렉토리 한 개의 합계만 보기
4. 쿼터 한도 편집하기
5. 쿼터 켜기

<details><summary>답 보기</summary>

1. `df -T`
2. `df -i`
3. `du -sh /var`
4. `edquota -u kim`
5. `quotaon -a`

</details>

6. 쿼터 기록 파일 만들기
7. 전체 사용자 쿼터 보고 보기
8. 유예 기간 정하기
9. kim 의 설정을 lee 에게 복사하기

<details><summary>답 보기</summary>

6. `quotacheck -avug`
7. `repquota -a`
8. `edquota -t`
9. `edquota -p kim lee`

</details>

## 기출 스타일 10문제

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
6. 실행 중인 프로그램의 큰 로그 파일을 안전하게 비우는 방법은?
   ① chmod 000 로그파일 ② rm 로그파일 ③ mv 로그파일 /tmp ④ truncate -s 0 로그파일
7. edquota 에서 1GB 를 1KB 블록 단위로 적으면?
   ① 1000000 ② 1073741824 ③ 1048576 ④ 1024
8. repquota 결과에서 사용자 줄에 +- 가 표시되면?
   ① 정상이다 ② 쿼터가 꺼져 있다 ③ inode 한도를 넘었다 ④ 블록(용량)의 soft 한도를 넘었다
9. 큰 디렉토리를 찾을 때 다른 파일시스템으로 넘어가지 않게 하는 du 옵션은?
   ① -a ② -x ③ -c ④ -L
10. 보이는 크기는 1GB 인데 실제로는 디스크를 거의 쓰지 않는 파일은?
   ① 심볼릭 링크 ② 희소(sparse) 파일 ③ 압축 파일 ④ 하드 링크

## 외부 자료

- [df 설명서](https://man7.org/linux/man-pages/man1/df.1.html)
- [du 설명서](https://man7.org/linux/man-pages/man1/du.1.html)
- [quota 설명서](https://man7.org/linux/man-pages/man1/quota.1.html)
- [edquota 설명서](https://man7.org/linux/man-pages/man8/edquota.8.html)
- [repquota 설명서](https://man7.org/linux/man-pages/man8/repquota.8.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EB%94%94%EC%8A%A4%ED%81%AC%20%EC%82%AC%EC%9A%A9%EB%9F%89%EA%B3%BC%20%EC%BF%BC%ED%84%B0)

---

정답: 1 ② 2 ③ 3 ③ 4 ② 5 ① 6 ④ 7 ③ 8 ④ 9 ② 10 ②

1. hard 는 어떤 경우에도 넘을 수 없다.
2. -p 는 prototype, -t 는 유예 기간.
3. inode 를 다 쓰면 용량이 남아도 파일을 만들 수 없다.
4. 그 다음 edquota 로 한도를 정하고 quotaon 으로 켠다.
5. quota 는 개인, repquota 는 전체 보고.
6. 지우면 프로세스가 파일을 계속 잡고 있어 공간이 돌아오지 않는다.
7. 1024 × 1024.
8. 앞 글자는 블록, 뒤 글자는 inode 상태다.
9. /proc 이나 다른 디스크를 빼고 볼 수 있다.
10. 비어 있는 부분은 블록을 배정하지 않는다.
