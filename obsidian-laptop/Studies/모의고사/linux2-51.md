# Day 51 · 프린터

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

## 기출 스타일 5문제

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

---

정답: 1 ① 2 ④ 3 ① 4 ② 5 ④

1. lpr -# 3 은 BSD 계열 명령이다.
2. cancel 은 System V 계열.
3. Internet Printing Protocol. HTTP 를 바탕으로 한다.
4. lpq 는 BSD 계열.
5. printers.conf 에는 등록된 프린터 정보가 저장된다.
