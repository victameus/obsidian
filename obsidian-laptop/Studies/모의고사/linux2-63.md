# Day 63 · 파이널 2. 시험 전날

![시험 시간 배분](img/l63.svg)

![글자 하나로 뜻 떠올리기](img/m63.svg)

## 오늘 할 일

- 모의고사 1회만 풀고, 오답노트를 한 번 훑고 일찍 잔다.
- 신분증, 수험표, 시험장 위치와 입실 시간을 확인한다.

## 시험 시간 쓰기

| 단계 | 시간 |
|---|---|
| 아는 문제 먼저 (80문항) | 50분 |
| 표시한 문제 다시 | 30분 |
| 답안 확인 | 20분 |

- 합격은 평균 60점, 과목마다 40% 이상. 운영 50문항 중 20개, 활용 30문항 중 12개는 꼭 맞힌다.

## 마지막 5분 표

| 외울 것 | 값 |
|---|---|
| fdisk 코드 | 82 스왑, 83 리눅스, 8e LVM |
| 시그널 | 1, 2, 9, 15, 19 |
| 포트 | 22, 23, 25, 53, 80, 110, 143, 443 |
| 런레벨 | 3 텍스트, 5 그래픽 |
| crontab | 분 시 일 월 요일 |
| fstab | 장치, 지점, 종류, 옵션, dump, fsck |
| shadow | 이름, 암호, 변경일, 최소, 최대, 경고, 유예, 만료 |
| 로그 수준 | emerg, alert, crit, err, warning, notice, info, debug |

## 시험장에서 쓰는 요령

| 상황 | 요령 |
|---|---|
| 옵션이 기억나지 않음 | 영어 단어를 떠올린다. r 은 recursive 나 remove, v 는 verbose, f 는 force 나 file |
| 보기 두 개가 남음 | 대소문자와 순서를 다시 본다 |
| 처음 보는 명령 | 이름을 나눠 본다. ls + usb, lp + stat, ch + age |
| "틀린 것은" 문제 | 보기마다 O, X 를 적는다 |
| 시간이 모자람 | 표시한 문제도 모두 답을 골라 둔다. 틀려도 감점은 없다 |

## 영어로 외우는 옵션

| 글자 | 단어 | 예 |
|---|---|---|
| a | all, append | ls -a, usermod -a, tee -a |
| r, R | recursive | cp -r, chmod -R |
| f | force, file, follow | rm -f, tar f, tail -f |
| v | verbose, invert | tar v, grep -v |
| i | interactive, ignore case, install | rm -i, grep -i, rpm -i |
| l | list, long, lock | jobs -l, ls -l, passwd -l |
| n | number, no | cat -n, sort -n, rsync -n |
| h | human readable, hash | df -h, rpm -h |
| c | create, count, command | tar c, grep -c, su -c |
| x | extract, exclude, trace | tar x, du -x, bash -x |
| p | parents, preserve, port | mkdir -p, cp -p, ssh -p |

## 준비물

- 신분증, 수험표, 검은색 필기구
- 시험장까지 걸리는 시간을 미리 확인하고 입실 시간보다 30분 일찍 도착한다.

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. crontab 에서 평일 0시
2. vi 에서 저장하고 끝내기
3. SetUID 가 걸린 파일 찾기
4. 기본 타겟을 그래픽으로 바꾸기
5. 의존성까지 모듈 올리기

<details><summary>답 보기</summary>

1. `0 0 * * 1-5`
2. `:wq`
3. `find / -perm -4000`
4. `systemctl set-default graphical.target`
5. `modprobe e1000`

</details>

6. rpm 에서 파일의 소속 찾기

<details><summary>답 보기</summary>

6. `rpm -qf /bin/ls`

</details>

## 기출 스타일 7문제

1. 로그 수준을 심각한 순서로 바르게 나열한 것은?
   ① err, emerg, crit, info ② crit, emerg, info, err ③ emerg, crit, err, info ④ info, err, crit, emerg
2. 텍스트 다중 사용자 모드에 해당하는 런레벨은?
   ① 1 ② 6 ③ 5 ④ 3
3. 소유자만 읽고 쓸 수 있게 하는 chmod 숫자는?
   ① 400 ② 644 ③ 700 ④ 600
4. 작업 디렉토리의 숨김 파일까지 포함해 전체 크기를 한 줄로 보는 명령은?
   ① wc -c . ② ls -h . ③ df -h . ④ du -sh .
5. 웹 브라우저 주소창에 도메인을 입력했을 때 가장 먼저 필요한 일은?
   ① TCP 연결 종료 ② 도메인을 IP 주소로 바꾸기 ③ 메일 서버 찾기 ④ HTTP 응답 받기
6. tail -f 의 f 가 뜻하는 단어는?
   ① force ② follow ③ file ④ first
7. grep -v 의 v 가 하는 일은?
   ① 자세히 출력한다 ② 일치하지 않는 줄을 고른다 ③ 버전을 보여 준다 ④ 변수를 쓴다

## 외부 자료

- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%8B%9C%ED%97%98%20%EC%A0%84%EB%82%A0)

---

정답: 1 ③ 2 ④ 3 ④ 4 ④ 5 ② 6 ② 7 ②

1. emerg, alert, crit, err, warning, notice, info, debug.
2. 1 단일 사용자, 5 그래픽, 6 재부팅.
3. 개인키 파일(~/.ssh/id_rsa)에 쓰는 권한이다.
4. du 는 숨김 파일도 함께 계산한다.
5. /etc/hosts 나 DNS 로 주소를 찾은 뒤 TCP 연결을 맺는다.
6. 파일 끝에 추가되는 내용을 계속 따라간다.
7. invert match. tar 의 v 와 뜻이 다르다.
