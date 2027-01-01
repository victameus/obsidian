# Day 61 · 회독 7. 장치와 응용 분야

## 오늘 할 일

- 무료 CBT 1회분, 지금까지 쌓인 오답노트 전체 풀기.

## 빈출 정리

| 묻는 것 | 답 |
|---|---|
| 인쇄 (BSD / System V) | lpr / lp |
| 대기열 | lpq / lpstat |
| 취소 | lprm / cancel |
| 스캐너 | SANE, xsane, scanimage |
| 사운드 | ALSA, alsamixer |
| 모듈 목록 | lsmod |
| 모듈 정보 | modinfo |
| PCI / USB 장치 | lspci / lsusb |
| 분산 저장 | HDFS |
| 컨테이너 | Docker |

## 이름으로 뜻 맞히기

| 이름 | 힌트 |
|---|---|
| LVS | Linux Virtual Server, 부하분산 |
| KVM | Kernel-based Virtual Machine |
| SANE | Scanner Access Now Easy |
| ALSA | Advanced Linux Sound Architecture |
| CUPS | Common Unix Printing System |
| GRUB | GRand Unified Bootloader |
| LVM | Logical Volume Manager |

## 기출 스타일 5문제

1. BSD 계열과 System V 계열 인쇄 명령이 바르게 짝지어진 것은?
   ① lpq 와 cancel ② lprm 과 lpstat ③ lpr 과 lp ④ lp 와 lpq
2. 연결된 USB 장치 목록을 보는 명령은?
   ① lsmod ② lsblk ③ lsusb ④ lspci
3. 접속 요청을 여러 서버로 나눠 주는 리눅스 프로젝트는?
   ① LVS ② KVM ③ SANE ④ LVM
4. 운영체제 전체가 아니라 커널을 공유해 프로그램만 격리하는 방식은?
   ① 컨테이너 ② 전가상화 ③ 듀얼 부팅 ④ 반가상화
5. 터미널에서 wav 파일을 재생하는 ALSA 명령은?
   ① amixer ② alsactl ③ arecord ④ aplay

---

정답: 1 ③ 2 ③ 3 ① 4 ① 5 ④

1. lpq 는 lpstat, lprm 은 cancel 과 짝이다.
2. lspci 는 PCI 장치, lsmod 는 커널 모듈.
3. Linux Virtual Server. 대표 주소로 들어온 요청을 실제 서버에 나눈다.
4. Docker 가 대표적이며 가상 머신보다 가볍다.
5. 녹음은 arecord.
