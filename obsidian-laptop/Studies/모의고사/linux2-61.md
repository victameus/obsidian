# Day 61 · 회독 7. 장치와 응용 분야

![가상 머신은 OS 까지, 컨테이너는 프로그램만](img/l54.svg)

![클러스터를 목적으로 나누기](img/m54.svg)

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

## 이름과 역할 빠르게 짝짓기

| 이름 | 역할 | 헷갈리는 상대 |
|---|---|---|
| SANE | 스캐너 | CUPS (인쇄) |
| ALSA | 소리 | PulseAudio (소리 섞기) |
| LVS | 부하분산 | LVM (디스크) |
| KVM | 가상 머신 | Docker (컨테이너) |
| HDFS | 분산 저장 | NFS (파일 공유) |
| udev | 장치 파일 | cron (예약) |
| GENIVI | 차량용 | Tizen (모바일) |
| Hadoop | 빅데이터 | OpenStack (클라우드) |

## 지금까지의 오답을 정리하는 세 질문

1. 몰라서 틀렸나, 헷갈려서 틀렸나? 헷갈린 것은 짝으로 적는다.
2. 보기 네 개를 모두 설명할 수 있나? 정답만 외우면 바뀐 문제에서 틀린다.
3. 명령을 직접 쳐 봤나? 한 번 쳐 본 옵션은 잘 잊지 않는다.

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 인쇄를 맡는 시스템
2. 소리를 맡는 시스템
3. 스캐너를 맡는 시스템
4. 부트로더
5. 논리 볼륨 관리

<details><summary>답 보기</summary>

1. `CUPS`
2. `ALSA`
3. `SANE`
4. `GRUB`
5. `LVM`

</details>

6. 커널 기반 가상 머신
7. 리눅스 부하분산 프로젝트
8. 장치 파일을 자동으로 만드는 것

<details><summary>답 보기</summary>

6. `KVM`
7. `LVS`
8. `udev`

</details>

## 기출 스타일 8문제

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
6. 이름이 비슷하지만 서로 전혀 다른 일을 하는 짝은?
   ① lpr 과 lp ② LVS 와 LVM ③ lsusb 와 lspci ④ lpq 와 lpstat
7. 오픈소스로 IaaS 클라우드를 만드는 플랫폼은?
   ① BusyBox ② Hadoop ③ OpenStack ④ Docker
8. 다음 중 리눅스 커널을 바탕으로 하지 않는 것은?
   ① 안드로이드 ② 타이젠 ③ webOS ④ macOS

## 외부 자료

- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%9E%A5%EC%B9%98%EC%99%80%20%EC%9D%91%EC%9A%A9%20%EB%B6%84%EC%95%BC)

---

정답: 1 ③ 2 ③ 3 ① 4 ① 5 ④ 6 ② 7 ③ 8 ④

1. lpq 는 lpstat, lprm 은 cancel 과 짝이다.
2. lspci 는 PCI 장치, lsmod 는 커널 모듈.
3. Linux Virtual Server. 대표 주소로 들어온 요청을 실제 서버에 나눈다.
4. Docker 가 대표적이며 가상 머신보다 가볍다.
5. 녹음은 arecord.
6. LVS 는 부하분산, LVM 은 논리 볼륨 관리.
7. 계산(Nova), 저장(Swift), 네트워크(Neutron) 등으로 이루어진다.
8. macOS 는 BSD 계열의 다윈을 바탕으로 한다.
