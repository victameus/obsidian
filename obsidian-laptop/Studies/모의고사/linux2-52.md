# Day 52 · 사운드, 스캐너, 장치

## 사운드

| 이름 | 내용 |
|---|---|
| OSS | 초기 사운드 방식. 유닉스 공통, 일부 상용 |
| ALSA | 커널 2.6 부터 기본. OSS 호환 기능 제공 |
| PulseAudio | ALSA 위에서 프로그램별 소리를 섞는 사운드 서버 |
| PipeWire | PulseAudio 를 대신하는 새 사운드 서버 |

| ALSA 명령 | 뜻 |
|---|---|
| alsamixer | 커서 화면으로 볼륨 조절 |
| amixer | 명령줄로 볼륨 조절 |
| alsactl store / restore | 설정 저장 / 불러오기 |
| aplay / arecord | wav 재생 / 녹음 |
| cdparanoia | 음악 CD 를 wav 로 추출 |

## 스캐너 (SANE)

| 명령 | 뜻 |
|---|---|
| sane-find-scanner | 연결된 스캐너 찾기 (USB, SCSI) |
| scanimage -L | 쓸 수 있는 스캐너 목록 |
| scanimage > a.pnm | 스캔해 저장 |
| scanadf | 자동 급지로 여러 장 |
| xsane, xcam | 그래픽 스캔 프로그램, 카메라 화면 |
| saned | 네트워크 공유 데몬 |

## 장치 보기

| 명령 | 뜻 |
|---|---|
| lspci / lsusb | PCI / USB 장치 |
| lscpu | CPU |
| dmidecode | 메인보드, 메모리 슬롯 정보 |
| udev | 장치를 꽂으면 /dev 파일을 만드는 시스템 (/etc/udev/rules.d) |

## 기출 스타일 5문제

1. ALSA 의 볼륨 설정을 저장하고 불러오는 명령은?
   ① amixer ② cdparanoia ③ aplay ④ alsactl
2. 그래픽 화면에서 스캔하는 X 기반 프로그램은?
   ① xsane ② scanimage ③ saned ④ sane-find-scanner
3. 음악 CD 의 곡을 wav 파일로 뽑는 명령은?
   ① cdparanoia ② aplay ③ arecord ④ alsactl
4. 장치를 연결하면 /dev 에 장치 파일을 자동으로 만드는 것은?
   ① udev ② cron ③ lspci ④ ldconfig
5. 리눅스 커널 2.6 부터 기본이 된 사운드 시스템은?
   ① OSS ② CUPS ③ SANE ④ ALSA

---

정답: 1 ④ 2 ① 3 ① 4 ① 5 ④

1. alsactl store 와 alsactl restore.
2. scanimage 는 명령줄 도구.
3. aplay 는 재생, arecord 는 녹음.
4. 규칙 파일은 /etc/udev/rules.d 에 둔다.
5. OSS 프로그램을 위한 호환 기능도 있다.
