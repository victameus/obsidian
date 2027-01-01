# Day 2 · ls와 파일 종류

![루트 아래 주요 디렉토리](img/l02.svg)

![ls -l 한 줄 읽기](img/m02.svg)

## ls -l 첫 글자

| 글자 | 종류 | 예 |
|---|---|---|
| - | 일반 파일 | /etc/hosts |
| d | 디렉토리 | /home |
| l | 심볼릭 링크 | /bin |
| b | 블록 장치 | /dev/sda |
| c | 문자 장치 | /dev/tty |
| s | 소켓 | /run/systemd/notify |
| p | 파이프(FIFO) | mkfifo 로 생성 |

## ls 옵션

| 옵션 | 뜻 |
|---|---|
| -a / -A | 숨김 파일 포함 / . 과 .. 은 제외 |
| -F | 종류 표시. / 디렉토리, * 실행 파일, @ 링크 |
| -h | -l 과 함께 K, M 단위 |
| -t / -S | 수정 시간순 / 크기순 |
| -r | 순서 뒤집기 |
| -n | 소유자를 UID, GID 숫자로 |

## 디렉토리 구조

| 경로 | 내용 |
|---|---|
| /etc | 설정 파일 |
| /var | 로그, 스풀처럼 계속 바뀌는 자료 |
| /proc | 커널과 프로세스 정보 (가상 파일시스템) |
| /dev | 장치 파일 |
| /boot | 커널과 부트로더 파일 |
| /usr | 응용 프로그램, 라이브러리 |
| /tmp | 임시 파일 |
| /lost+found | fsck 가 복구한 조각 |

## 풀어서 이해하기

- 리눅스는 장치도 프로세스 정보도 파일로 다룬다. 그래서 첫 글자(종류)를 먼저 읽는 습관이 중요하다.
- ls -l 의 두 번째 칸은 링크 수, 다섯 번째는 바이트 크기, 여섯 번째는 수정 시간이다.
- 숨김 파일은 특별한 속성이 아니라 이름이 점으로 시작하는 파일이다.
- /proc 의 파일은 크기가 0 으로 보이지만 읽으면 내용이 나온다. 읽는 순간 커널이 만들어 주기 때문이다.

## ls -l 한 줄 읽기

`-rw-r--r-- 2 kim dev 1840 Jan  2 09:10 a.txt`

| 칸 | 값 | 뜻 |
|---|---|---|
| 1 | -rw-r--r-- | 종류와 권한 |
| 2 | 2 | 하드 링크 수 |
| 3, 4 | kim dev | 소유자, 그룹 |
| 5 | 1840 | 크기 (바이트). 장치 파일이면 주 번호, 부 번호 |
| 6 | Jan 2 09:10 | 마지막 수정 시간. 오래된 파일은 연도가 나옴 |
| 7 | a.txt | 이름 |

## 장치 파일의 번호

장치 파일은 크기 대신 `8, 1` 처럼 두 숫자가 나온다. 앞의 주 번호는 어떤 드라이버가 맡는지, 뒤의 부 번호는 그중 몇 번째 장치인지를 뜻한다. /dev/null 은 1, 3 이고 여기에 쓴 것은 모두 사라진다.

## 비슷한 디렉토리 구분

| 짝 | 차이 |
|---|---|
| /bin 과 /sbin | 일반 명령 / 관리자 명령 |
| /tmp 와 /var/tmp | 재부팅 때 비워질 수 있음 / 더 오래 보관 |
| /root 와 / | root 의 홈 / 최상위 디렉토리 |
| /opt 와 /usr/local | 추가 패키지 / 직접 설치한 프로그램 |
| /media 와 /mnt | 이동식 장치 자동 연결 / 임시 수동 연결 |

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 여러 종류의 첫 글자를 한 번에 본다. 없는 장치는 오류가 난다

```
$ ls -ld /etc /etc/hostname /dev/null /dev/sda /bin 2>&1
ls: cannot access '/dev/sda': No such file or directory
lrwxrwxrwx 1 root root    7 Nov  3  2024 /bin -> usr/bin
crw-rw-rw- 1 root root 1, 3 Jan  1 16:22 /dev/null
drwxr-xr-x 1 root root 4096 Jan  1 16:22 /etc
-rw-r--r-- 1 root root    6 Jan  1 16:22 /etc/hostname
```

**2.** 파이프, 숨김 파일, 실행 파일, 링크를 만든다

```
$ mkfifo pipe1; touch .hidden a.sh; chmod +x a.sh; mkdir d; ln -s a.sh link
```

**3.** 숨김 파일은 보이지 않는다

```
$ ls
a.sh
d
link
pipe1
```

**4.** -A 는 숨김 파일까지, -F 는 끝에 종류 기호를 붙인다

```
$ ls -AF
.hidden
a.sh*
d/
link@
pipe1|
```

**5.** 크기와 시간, 링크 대상을 확인한다

```
$ ls -l
total 4
-rwxr-xr-x 1 root root    0 Jan  1 16:22 a.sh
drwxr-xr-x 2 root root 4096 Jan  1 16:22 d
lrwxrwxrwx 1 root root    4 Jan  1 16:22 link -> a.sh
prw-r--r-- 1 root root    0 Jan  1 16:22 pipe1
```

**6.** file 은 확장자가 아니라 내용을 보고 판단한다

```
$ file /etc/passwd /bin/ls d link
/etc/passwd: ASCII text
/bin/ls:     ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, in
d:           directory
link:        symbolic link to a.sh
```

**7.** 크기는 0 인데 읽으면 내용이 나온다

```
$ ls -l /proc/version; cut -c1-60 /proc/version
-r--r--r-- 1 root root 0 Jan  1 16:22 /proc/version
Linux version 6.8.0-163-generic (buildd@lcy02-amd64-001) (x8
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 숨김 파일까지 보되 . 과 .. 은 빼기
2. 크기가 큰 순서로 자세히 보기
3. 최근에 수정한 순서로 자세히 보기
4. 디렉토리 안이 아니라 디렉토리 자체 정보 보기
5. 하위 디렉토리까지 모두 보기

<details><summary>답 보기</summary>

1. `ls -A`
2. `ls -lS`
3. `ls -lt`
4. `ls -ld /etc`
5. `ls -R`

</details>

6. 소유자를 숫자(UID)로 보기
7. 크기를 K, M 단위로 보기
8. 파일 이름만으로 모를 때 형식 확인하기

<details><summary>답 보기</summary>

6. `ls -n`
7. `ls -lh`
8. `file a.bin`

</details>

## 기출 스타일 10문제

1. ls -l 결과의 첫 글자가 b 인 파일은?
   ① 블록 장치 파일 ② 소켓 파일 ③ 실행 파일 ④ 백업 파일
2. 파일 이름 뒤에 /, *, @ 를 붙여 종류를 표시하는 ls 옵션은?
   ① ls -f ② ls -F ③ ls -t ④ ls -S
3. 가장 최근에 수정한 파일이 맨 아래에 오도록 자세히 보는 명령은?
   ① ls -lt ② ls -ltr ③ ls -lai ④ ls -lS
4. 실행 중인 프로세스와 커널 정보를 파일처럼 보여 주는 가상 파일시스템은?
   ① /srv ② /opt ③ /var ④ /proc
5. 로그와 스풀처럼 크기가 계속 변하는 자료를 두는 디렉토리는?
   ① /boot ② /var ③ /etc ④ /bin
6. 크기 자리에 8, 1 처럼 두 숫자가 표시되는 파일은?
   ① 심볼릭 링크 ② 숨김 파일 ③ 장치 파일 ④ 디렉토리
7. 여기에 출력을 보내면 모두 버려지는 장치 파일은?
   ① /dev/null ② /dev/random ③ /dev/zero ④ /dev/tty
8. root 사용자의 홈 디렉토리는?
   ① /home/root ② /root ③ /usr/root ④ /
9. 명령을 실행해도 권한이 없어 접근할 수 없는 상황을 보려면 ls -l 의 몇 번째 칸을 먼저 보는가?
   ① 두 번째 ② 첫 번째 ③ 다섯 번째 ④ 여섯 번째
10. 파일의 확장자가 없을 때 형식을 알아내는 명령은?
   ① stat ② type ③ which ④ file

## 외부 자료

- [리눅스 디렉토리 표준 (FHS 3.0)](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)
- [ls 설명서](https://man7.org/linux/man-pages/man1/ls.1.html)
- [file 설명서](https://man7.org/linux/man-pages/man1/file.1.html)
- [mkfifo 설명서](https://man7.org/linux/man-pages/man1/mkfifo.1.html)
- [hier 설명서](https://man7.org/linux/man-pages/man7/hier.7.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20ls%EC%99%80%20%ED%8C%8C%EC%9D%BC%20%EC%A2%85%EB%A5%98)

---

정답: 1 ① 2 ② 3 ② 4 ④ 5 ② 6 ③ 7 ① 8 ② 9 ② 10 ④

1. b 는 block. 디스크처럼 블록 단위로 읽고 쓰는 장치다.
2. -F 는 디렉토리 /, 실행 파일 *, 심볼릭 링크 @ 를 붙인다.
3. -t 는 최신이 위. -r 을 더하면 뒤집혀 최신이 아래로 간다.
4. /proc 은 디스크가 아니라 메모리에 있는 정보다.
5. variable 의 줄임. /var/log, /var/spool 이 대표적이다.
6. 주 번호와 부 번호다. 드라이버와 장치 순서를 나타낸다.
7. /dev/zero 는 읽으면 0 이 끝없이 나온다.
8. 일반 사용자는 /home 아래에 있다.
9. 첫 칸이 종류와 권한이다. 그다음 소유자와 그룹을 본다.
10. type 은 명령이 내장인지 외부인지 알려 준다.
