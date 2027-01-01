# Day 51 · 프린터

![인쇄 명령이 지나가는 길](img/l51.svg)

![두 계열 인쇄 명령](img/m51.svg)

## 인쇄 시스템

| 이름 | 내용 |
|---|---|
| LPRng | 예전 BSD 방식 인쇄 시스템. 설정 /etc/printcap |
| CUPS | 지금의 표준. IPP 프로토콜, 631 포트 |

## 두 계열 명령

| 하는 일 | BSD | System V |
|---|---|---|
| 인쇄 | lpr | lp |
| 대기열 보기 | lpq | lpstat |
| 취소 | lprm | cancel |
| 프린터 관리 | lpc | lpadmin |

## 옵션

| 명령 | 뜻 |
|---|---|
| lpr -P hp a.txt | 프린터 지정 |
| lpr -# 3 a.txt | 3장 인쇄 |
| lp -d hp a.txt | 프린터 지정 |
| lp -n 3 a.txt | 3장 인쇄 |
| lprm 12 / lprm - | 12번 취소 / 내 작업 모두 취소 |
| lpstat -t | 전체 상태 |
| lpc status | 프린터 상태 |

## CUPS 파일

| 파일 | 내용 |
|---|---|
| /etc/cups/cupsd.conf | 데몬 설정, 접근 허용 |
| /etc/cups/printers.conf | 프린터 정보 |
| /var/spool/cups | 대기 중인 문서 |
| /var/log/cups | 로그 |

- 프린터 장치 파일: 병렬 포트 /dev/lp0, USB /dev/usb/lp0

## 풀어서 이해하기

- BSD 계열은 모두 lp 뒤에 한 글자가 붙는다. r 은 인쇄, q 는 대기열(queue), rm 은 삭제, c 는 제어(control).
- System V 계열은 이름이 제각각이다. lp, lpstat, cancel 세 개만 따로 외운다.
- 인쇄가 안 되면 대기열에 쌓여 있는지(lpq), 프린터가 멈춤 상태인지(lpstat -p), cupsd 가 도는지 순서로 본다.

## 인쇄가 안 될 때

| 순서 | 확인 | 명령 |
|---|---|---|
| 1 | 데몬이 도는가 | systemctl status cups |
| 2 | 프린터가 등록됐는가 | lpstat -p -d |
| 3 | 대기열에 쌓였는가 | lpq -a |
| 4 | 프린터가 멈춤 상태인가 | lpstat -p 에서 disabled |
| 5 | 다시 켜기 | cupsenable hp; cupsaccept hp |
| 6 | 기록 보기 | /var/log/cups/error_log |

- `cupsdisable` 은 인쇄만 멈추고 대기열은 계속 받는다. `cupsreject` 는 대기열에 넣는 것 자체를 막는다.

## 프린터 등록

| 방법 | 내용 |
|---|---|
| 웹 | http://localhost:631 의 Administration |
| 명령 | lpadmin -p hp -E -v ipp://192.168.0.50/ipp -m everywhere |
| 기본 프린터 | lpoptions -d hp |
| 삭제 | lpadmin -x hp |

## lpr 과 lp 옵션 짝

| 하는 일 | lpr | lp |
|---|---|---|
| 프린터 지정 | -P hp | -d hp |
| 3장 | -# 3 | -n 3 |
| 양면 | -o sides=two-sided-long-edge | 같음 |
| 1~3쪽만 | -o page-ranges=1-3 | -P 1-3 |
| 제목 | -T 제목 | -t 제목 |
| 인쇄 후 파일 삭제 | -r | |

lp 의 -P 는 쪽 범위이고 lpr 의 -P 는 프린터라는 점이 가장 많이 나오는 함정이다.

## lpc 내부 명령

`lpc` 는 BSD 방식의 관리 도구다. CUPS 에서는 `lpc status` 로 상태를 보는 정도만 지원한다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** BSD 명령과 System V 명령이 모두 cups-client 한 패키지에서 나온다

```
$ rpm -qf $(readlink -f $(which lpr)) $(readlink -f $(which lp)); ls -l /usr/bin/lpr | sed 's/.*lpr/lpr/' | head -1
cups-client-2.3.3op2-42.el9_9.x86_64
cups-client-2.3.3op2-42.el9_9.x86_64
lpr -> /etc/alternatives/print
```

**2.** 두 계열의 명령이 함께 설치되어 있다

```
$ ls /usr/bin | grep -E '^(lp|lpr|lpq|lprm|lpstat|cancel)(\.cups)?$' | paste -sd' '
cancel cancel.cups lp lp.cups lpq lpq.cups lpr lpr.cups lprm lprm.cups lpstat lpstat.cups
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. BSD 방식으로 인쇄하기
2. System V 방식으로 인쇄하기
3. BSD 방식으로 대기열 보기
4. System V 방식으로 상태 보기
5. BSD 방식으로 12번 작업 취소하기

<details><summary>답 보기</summary>

1. `lpr a.txt`
2. `lp a.txt`
3. `lpq`
4. `lpstat`
5. `lprm 12`

</details>

6. System V 방식으로 작업 취소하기
7. BSD 방식으로 3장 인쇄하기
8. System V 방식으로 3장 인쇄하기
9. System V 방식으로 프린터 hp 지정하기
10. BSD 방식으로 프린터 hp 지정하기

<details><summary>답 보기</summary>

6. `cancel hp-12`
7. `lpr -# 3 a.txt`
8. `lp -n 3 a.txt`
9. `lp -d hp a.txt`
10. `lpr -P hp a.txt`

</details>

## 기출 스타일 10문제

1. System V 계열 명령으로 3장을 인쇄하는 것은?
   ① lp -n 3 a.txt ② lpq -3 a.txt ③ lp -d 3 a.txt ④ lpr -# 3 a.txt
2. BSD 계열에서 인쇄 작업을 취소하는 명령은?
   ① lpc ② cancel ③ lpstat ④ lprm
3. CUPS 가 사용하는 인쇄 프로토콜은?
   ① IPP ② LPD 전용 ③ SMTP ④ RTSP
4. System V 계열에서 인쇄 상태를 확인하는 명령은?
   ① lpr ② lpstat ③ lprm ④ lpq
5. CUPS 데몬의 접근 허용을 설정하는 파일은?
   ① /etc/printcap ② /etc/cups/printers.conf ③ /var/spool/cups ④ /etc/cups/cupsd.conf
6. lp 명령에서 -P 1-3 의 뜻은?
   ① 1쪽부터 3쪽까지 인쇄 ② 프린터 이름이 1-3 ③ 우선순위 1-3 ④ 1장에서 3장 인쇄
7. 멈춤 상태가 된 CUPS 프린터를 다시 동작시키는 명령은?
   ① cupsaccept ② cancel -a ③ lpadmin -x ④ cupsenable
8. 등록된 프린터를 삭제하는 명령은?
   ① lpadmin -x hp ② lprm hp ③ lpoptions -d hp ④ lpadmin -p hp
9. 기본 프린터를 정하는 명령은?
   ① lpq -P hp ② lpoptions -d hp ③ lpstat -d ④ lpr -P hp
10. CUPS 의 오류 기록 파일은?
   ① /var/log/cups/error_log ② /etc/cups/cupsd.log ③ /var/spool/cups/error ④ /var/log/messages.cups

## 외부 자료

- [CUPS 명령줄 인쇄 안내](https://www.cups.org/doc/options.html)
- [위키백과: CUPS](https://ko.wikipedia.org/wiki/CUPS)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%ED%94%84%EB%A6%B0%ED%84%B0)

---

정답: 1 ① 2 ④ 3 ① 4 ② 5 ④ 6 ① 7 ④ 8 ① 9 ② 10 ①

1. lpr -# 3 은 BSD 계열 명령이다.
2. cancel 은 System V 계열.
3. Internet Printing Protocol. HTTP 를 바탕으로 한다.
4. lpq 는 BSD 계열.
5. printers.conf 에는 등록된 프린터 정보가 저장된다.
6. lpr 의 -P 는 프린터 지정이라 헷갈리기 쉽다.
7. cupsaccept 는 대기열 받기를 다시 허용한다.
8. -p 는 추가나 변경.
9. lpstat -d 는 현재 기본 프린터를 보여 준다.
10. 같은 디렉토리에 access_log, page_log 도 있다.
