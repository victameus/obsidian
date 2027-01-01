# Day 25 · tar

![묶기와 압축은 다른 일이다](img/l25.svg)

![같은 자료를 묶은 크기 (위 실습의 실제 결과)](img/m25.svg)

## 옵션

| 옵션 | 뜻 |
|---|---|
| c / x / t | 묶기 / 풀기 / 목록 보기 |
| f | 파일 이름 지정 (바로 뒤에 이름) |
| v | 과정 표시 |
| z / j / J | gzip / bzip2 / xz |
| r | 기존 tar 뒤에 추가 |
| u | 더 새로운 파일만 추가 |
| p | 권한 유지 |
| -C 경로 | 그 디렉토리에서 작업 |
| --exclude=패턴 | 제외 |
| -g 파일 | 증분 백업 기록 |

## 확장자

| 확장자 | 옵션 |
|---|---|
| .tar | 압축 없음 |
| .tar.gz, .tgz | z |
| .tar.bz2 | j |
| .tar.xz | J |

## 예

| 명령 | 뜻 |
|---|---|
| tar cvf a.tar dir | 묶기 |
| tar xvf a.tar -C /data | /data 에 풀기 |
| tar tvf a.tar | 목록 |
| tar zxvf a.tgz | gzip 풀기 |
| tar Jcvf a.tar.xz dir | xz 로 묶기 |
| tar rvf a.tar b.txt | b.txt 추가 |

- r 과 u 는 압축된 tar 에는 쓸 수 없다.

## 풀어서 이해하기

- tar 는 원래 테이프 저장용이라 묶기만 한다. 압축은 z, j, J 옵션이 다른 프로그램을 불러서 한다.
- 절대 경로로 묶으면 앞의 / 를 떼고 저장한다. 풀 때 시스템 파일을 덮어쓰는 사고를 막으려는 것이다.
- 풀기 전에 t 로 목록을 보자. 디렉토리 없이 파일이 쏟아지는 묶음을 미리 알 수 있다.
- 요즘 tar 는 풀 때 압축 종류를 스스로 알아낸다. 시험에서는 옵션을 맞춰 쓰는 것이 정답이다.

## 백업과 복원을 한 번에 이해하기

| 단계 | 명령 |
|---|---|
| 1. 묶기 | tar czpf /backup/etc-0102.tgz -C / etc |
| 2. 목록 확인 | tar tzf /backup/etc-0102.tgz |
| 3. 비교 | tar dzf /backup/etc-0102.tgz -C / |
| 4. 하나만 복원 | tar xzpf /backup/etc-0102.tgz -C /tmp etc/hosts |

-C / 로 위치를 바꾼 뒤 etc 라고 상대 경로로 적으면 앞의 / 를 떼는 안내도 나오지 않고 다른 곳에 풀기도 쉽다.

## 네트워크로 바로 보내기

`tar czf - /data` 를 파이프로 `ssh host "tar xzf - -C /data"` 에 넘기면 중간 파일 없이 복사된다. f 뒤의 - 는 표준 입출력을 뜻한다.

## 증분 백업

`tar -g snap.file -czf inc.tgz /data` 는 snap.file 에 적힌 이전 상태와 비교해 바뀐 것만 묶는다. 처음 실행하면 전체, 그다음부터 증분이 된다.

## 자주 틀리는 보기

| 보기 | 문제 |
|---|---|
| tar cvf dir a.tar | 순서가 반대. dir 이라는 파일로 묶으려 한다 |
| tar xvf a.tar /data | /data 에 푸는 것이 아니라 묶음 안의 /data 를 찾는다. -C 필요 |
| tar zcvf a.tar.bz2 dir | 확장자와 압축이 다르다. 나중에 헷갈린다 |

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 시험용 디렉토리를 만든다

```
$ mkdir -p d/s; seq 1 50000 > d/n.txt; cp /etc/services d/s/
```

**2.** 같은 내용을 네 방식으로 묶어 크기를 비교한다

```
$ tar cf a.tar d; tar zcf a.tgz d; tar jcf a.tar.bz2 d; tar Jcf a.tar.xz d; ls -l a.* | awk '{print $5, $9}'
993280 a.tar
209232 a.tar.bz2
115360 a.tar.xz
252128 a.tgz
```

**3.** 권한, 크기, 이름이 보인다

```
$ tar tvf a.tgz | awk '{print $1, $3, $6}'
drwxr-xr-x 0 d/
drwxr-xr-x 0 d/s/
-rw-r--r-- 692252 d/s/services
-rw-r--r-- 288894 d/n.txt
```

**4.** out 에 풀고 확인

```
$ mkdir out; tar zxf a.tgz -C out; ls out/d
n.txt
s
```

**5.** r 로 끝에 더한다

```
$ echo add > add.txt; tar rf a.tar add.txt; tar tf a.tar | tail -1
add.txt
```

**6.** txt 를 빼고 묶는다

```
$ tar czf no.tgz --exclude='*.txt' d; tar tf no.tgz
d/
d/s/
d/s/services
```

**7.** 맨 앞의 / 를 떼고 저장했다는 안내

```
$ tar cf e.tar /etc/hosts
tar: Removing leading `/' from member names
```

**8.** 파일 하나를 화면으로 꺼낸다

```
$ tar xf a.tar d/s/services -O | head -1 | cut -c1-40
# /etc/services:
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. dir 을 gzip 으로 묶기
2. dir 을 bzip2 로 묶기
3. dir 을 xz 로 묶기
4. 압축 없이 묶기
5. gzip 묶음을 /data 에 풀기

<details><summary>답 보기</summary>

1. `tar zcvf a.tar.gz dir`
2. `tar jcvf a.tar.bz2 dir`
3. `tar Jcvf a.tar.xz dir`
4. `tar cvf a.tar dir`
5. `tar zxvf a.tar.gz -C /data`

</details>

6. 묶음의 목록만 보기
7. 기존 묶음에 파일 더하기
8. 묶음에서 b.txt 하나만 꺼내기
9. 권한을 그대로 유지하며 풀기

<details><summary>답 보기</summary>

6. `tar tvf a.tar`
7. `tar rvf a.tar b.txt`
8. `tar xvf a.tar b.txt`
9. `tar xvpf a.tar`

</details>

## 기출 스타일 10문제

1. a.tar.xz 를 /data 에 푸는 명령은?
   ① tar zxvf a.tar.xz -C /data ② tar jxvf a.tar.xz -C /data ③ tar Jxvf a.tar.xz -C /data ④ tar Jcvf a.tar.xz -C /data
2. tar 파일을 풀지 않고 내용 목록만 보는 명령은?
   ① tar xvf a.tar ② tar tvf a.tar ③ tar cvf a.tar ④ tar rvf a.tar
3. 기존 a.tar 끝에 b.txt 를 추가하는 명령은?
   ① tar tvf a.tar b.txt ② tar avf a.tar b.txt ③ tar rvf a.tar b.txt ④ tar cvf a.tar b.txt
4. .tar.bz2 로 묶을 때 쓰는 압축 옵션은?
   ① z ② b ③ j ④ J
5. 특정 패턴의 파일을 빼고 묶는 tar 옵션은?
   ① -C ② --exclude ③ -p ④ --remove
6. tar xvf a.tar /data 를 실행하면?
   ① /data 디렉토리에 모두 푼다 ② 묶음 안에서 /data 라는 항목을 찾아 푼다 ③ /data 를 a.tar 에 더한다 ④ /data 를 지운다
7. tar 에서 f 뒤에 - 를 쓰면?
   ① 압축을 끈다 ② 옵션을 무시한다 ③ 파일을 만들지 않고 끝낸다 ④ 표준 입력이나 표준 출력을 쓴다
8. 묶음과 현재 파일의 차이를 비교하는 tar 동작은?
   ① d ② t ③ u ④ r
9. 기존 tar 파일에서 더 새로운 파일만 추가하는 옵션은?
   ① u ② r ③ x ④ c
10. 묶음에 저장된 권한을 그대로 살려 푸는 옵션은?
   ① p ② k ③ v ④ z

## 외부 자료

- [tar 사용법 (Arch Wiki)](https://wiki.archlinux.org/title/Archiving_and_compression)
- [tar 설명서](https://man7.org/linux/man-pages/man1/tar.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20tar)

---

정답: 1 ③ 2 ② 3 ③ 4 ③ 5 ② 6 ② 7 ④ 8 ① 9 ① 10 ①

1. J 가 xz, 소문자 j 는 bzip2.
2. t 는 list(목록).
3. c 를 쓰면 기존 파일을 덮어쓴다.
4. z gzip, j bzip2, J xz.
5. 예: --exclude=*.log
6. 푸는 위치는 -C 로 지정한다.
7. 파이프로 다른 컴퓨터에 바로 보낼 때 쓴다.
8. diff, compare. t 는 목록만 본다.
9. r 은 무조건 덧붙인다.
10. k 는 이미 있는 파일을 덮어쓰지 않는다.
