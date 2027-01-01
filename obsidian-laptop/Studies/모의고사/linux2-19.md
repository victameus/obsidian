# Day 19 · cron

![crontab 한 줄 읽기: 평일 9시 30분에 백업](img/l19.svg)

![첫 칸이 별표면 매분 실행된다 (3시대의 실행 시점)](img/m19.svg)

## crontab 필드

`분 시 일 월 요일 명령`

| 필드 | 범위 |
|---|---|
| 분 | 0~59 |
| 시 | 0~23 |
| 일 | 1~31 |
| 월 | 1~12 |
| 요일 | 0~7 (0 과 7 은 일요일) |

| 기호 | 뜻 | 예 |
|---|---|---|
| * | 모두 | 매분 |
| , | 여러 값 | 1,15 |
| - | 범위 | 1-5 (월~금) |
| / | 간격 | */10 (10분마다) |

## 예

| 설정 | 뜻 |
|---|---|
| 0 4 * * * | 매일 4시 |
| */10 * * * * | 10분마다 |
| 30 9 * * 1-5 | 평일 9시 30분 |
| 0 0 1 * * | 매월 1일 0시 |
| 0 */2 * * * | 2시간마다 정각 |

## 명령과 파일

| 항목 | 뜻 |
|---|---|
| crontab -e | 편집 |
| crontab -l | 보기 |
| crontab -r | 전체 삭제 |
| crontab -u kim -l | root 가 kim 의 것 보기 |
| /var/spool/cron | 사용자별 설정 저장 위치 |
| /etc/crontab | 시스템용. 명령 앞에 사용자 필드가 더 있음 |
| /etc/cron.daily, hourly, weekly, monthly | 주기별 스크립트 |
| /etc/cron.allow, cron.deny | 사용 허용, 금지 |

- allow 가 있으면 거기 적힌 사용자만 쓸 수 있고 deny 는 무시된다.

## 풀어서 이해하기

- 왼쪽 두 칸이 분, 시 순서라는 것이 가장 흔한 함정이다. 9시 30분은 `30 9` 로 적는다.
- cron 은 로그인 환경을 불러오지 않아 PATH 가 짧다. 스크립트 안에서는 명령의 전체 경로를 쓰는 편이 안전하다.
- 출력은 메일로 간다. 필요 없으면 줄 끝에 `>/dev/null 2>&1` 을 붙인다.
- `crontab -r` 은 묻지 않고 전부 지운다. e 와 r 은 키보드에서 바로 옆이라 `crontab -l > backup` 을 먼저 해 두자.

## 읽기 연습 10개

| 설정 | 뜻 |
|---|---|
| 5 * * * * | 매시 5분 |
| 0 */6 * * * | 0, 6, 12, 18시 정각 |
| 0 9,18 * * * | 매일 9시와 18시 |
| 30 2 * * 6 | 토요일 2시 30분 |
| 0 0 1 1,7 * | 1월 1일과 7월 1일 0시 |
| 0 8-18/2 * * 1-5 | 평일 8, 10, 12, 14, 16, 18시 |
| 15,45 * * * * | 매시 15분과 45분 |
| 0 4 15 * * | 매월 15일 4시 |
| * 3 * * * | 3시부터 3시 59분까지 매분 (흔한 실수) |
| @reboot | 부팅할 때 한 번 |

3시에 한 번만 실행하려면 첫 칸에 0 을 적어야 한다. `* 3` 은 60번 실행된다.

## 실행이 안 될 때 확인

1. `systemctl status crond` 로 데몬이 도는지 본다 (우분투는 cron).
2. /var/log/cron 에 실행 기록이 있는지 본다.
3. 스크립트 안 명령을 전체 경로로 적었는지 본다.
4. 실행 권한과 첫 줄의 #!/bin/bash 를 확인한다.
5. 퍼센트 기호는 줄바꿈으로 해석되므로 `\%` 로 적는다. `date +\%F` 처럼 쓴다.

## 겹쳐 실행되는 것 막기

10분마다 도는 작업이 15분 걸리면 겹친다. `flock -n /tmp/a.lock /opt/a.sh` 로 앞 작업이 끝나지 않았으면 건너뛰게 한다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 표준 입력으로 세 줄을 등록한다

```
$ printf '30 9 * * 1-5 /opt/backup.sh\n*/10 * * * * /opt/check.sh\n0 0 1 * * /opt/month.sh\n' | crontab -
```

**2.** 등록된 내용

```
$ crontab -l
30 9 * * 1-5 /opt/backup.sh
*/10 * * * * /opt/check.sh
0 0 1 * * /opt/month.sh
```

**3.** root 의 설정이 root 라는 파일로 저장된다

```
$ ls -l /var/spool/cron
total 4
-rw------- 1 root root 79 Jan  1 16:25 root
```

**4.** 시스템용 파일에는 사용자 칸이 하나 더 있다

```
$ grep -v '^$' /etc/crontab
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root
# For details see man 4 crontabs
# Example of job definition:
# .---------------- minute (0 - 59)
# |  .------------- hour (0 - 23)
# |  |  .---------- day of month (1 - 31)
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
# |  |  |  |  |
# *  *  *  *  * user-name  command to be executed
```

**5.** 주기별 디렉토리

```
$ ls -d /etc/cron.*
/etc/cron.d
/etc/cron.daily
/etc/cron.deny
/etc/cron.hourly
/etc/cron.monthly
/etc/cron.weekly
```

**6.** 허용 목록에 없는 lee 는 거부된다

```
$ useradd kim; echo kim > /etc/cron.allow; useradd lee; su lee -c 'crontab -l' 2>&1
You (lee) are not allowed to use this program (crontab)
See crontab(1) for more information
```

**7.** -r 은 묻지 않고 모두 지운다

```
$ crontab -r; crontab -l
no crontab for root
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 매일 새벽 4시
2. 10분마다
3. 평일 9시 30분
4. 매주 일요일 5시
5. 매월 1일 0시

<details><summary>답 보기</summary>

1. `0 4 * * *`
2. `*/10 * * * *`
3. `30 9 * * 1-5`
4. `0 5 * * 0`
5. `0 0 1 * *`

</details>

6. 매시 15분
7. 매년 1월 1일 0시
8. 토요일과 일요일 23시
9. 9시부터 18시까지 매시 정각

<details><summary>답 보기</summary>

6. `15 * * * *`
7. `0 0 1 1 *`
8. `0 23 * * 6,0`
9. `0 9-18 * * *`

</details>

## 기출 스타일 10문제

1. 평일 오전 9시 30분마다 실행하는 crontab 설정은?
   ① 9 30 * * 1-5 ② 30 9 * * 1-5 ③ 30 9 * 1-5 * ④ 30 9 1-5 * *
2. 10분마다 실행하는 설정은?
   ① 10 * * * * ② * */10 * * * ③ */10 * * * * ④ 0 10 * * *
3. root 가 kim 의 crontab 내용을 확인하는 명령은?
   ① crontab -l kim -d ② crontab -e kim ③ crontab -r -u kim ④ crontab -u kim -l
4. 사용자 crontab 과 달리 /etc/crontab 에만 있는 필드는?
   ① 초 ② 우선순위 ③ 연도 ④ 실행할 사용자
5. /etc/cron.allow 와 /etc/cron.deny 가 둘 다 있을 때는?
   ① root 만 쓸 수 있다 ② 아무도 쓸 수 없다 ③ deny 에 적힌 사용자만 막힌다 ④ allow 에 적힌 사용자만 쓸 수 있다
6. crontab 에 * 3 * * * 로 적으면?
   ① 매월 3일에 실행된다 ② 3분마다 실행된다 ③ 3시 0분부터 59분까지 매분 실행된다 ④ 매일 3시에 한 번 실행된다
7. 0 */6 * * * 이 실행되는 시각은?
   ① 매월 6일 ② 6분마다 ③ 0시, 6시, 12시, 18시 ④ 6시에만
8. crontab 명령에서 퍼센트 기호를 글자로 쓰려면?
   ① 큰따옴표로 감싼다 ② 앞에 역슬래시를 붙인다 ③ 그대로 쓴다 ④ 두 번 쓴다
9. 부팅할 때 한 번 실행되게 하는 crontab 표기는?
   ① * * * * boot ② 0 0 0 0 0 ③ @daily ④ @reboot
10. 직접 실행하면 되는 스크립트가 cron 에서만 실패할 때 가장 흔한 원인은?
   ① 셸이 zsh 이다 ② PATH 가 짧아 명령을 찾지 못한다 ③ 요일이 0 부터 시작한다 ④ 파일 크기가 크다

## 외부 자료

- [crontab 시간 바로 풀이 (crontab.guru)](https://crontab.guru/#30_9_*_*_1-5)
- [위키백과: 에스토니아 크론](https://ko.wikipedia.org/wiki/%EC%97%90%EC%8A%A4%ED%86%A0%EB%8B%88%EC%95%84_%ED%81%AC%EB%A1%A0)
- [crontab 설명서](https://man7.org/linux/man-pages/man5/crontab.5.html)
- [crontab 설명서](https://man7.org/linux/man-pages/man1/crontab.1.html)
- [cron 설명서](https://man7.org/linux/man-pages/man8/cron.8.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20cron)

---

정답: 1 ② 2 ③ 3 ④ 4 ④ 5 ④ 6 ③ 7 ③ 8 ② 9 ④ 10 ②

1. 순서는 분, 시, 일, 월, 요일.
2. 10 * * * * 는 매시 10분에 한 번이다.
3. -r 은 삭제이므로 주의.
4. 분 시 일 월 요일 사용자 명령 순서다.
5. allow 가 먼저이고 deny 는 무시된다.
6. 한 번만 실행하려면 분에 0 을 적는다.
7. 6의 배수 시각의 정각.
8. 그냥 쓰면 줄바꿈으로 해석된다.
9. @daily 는 매일 0시와 같다.
10. 전체 경로를 쓰거나 스크립트에서 PATH 를 지정한다.
