# Day 52 · 사운드, 스캐너, 장치

![소리가 나오기까지](img/l52.svg)

![장치를 꽂으면](img/m52.svg)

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

## 풀어서 이해하기

- 사운드와 스캐너 문제는 이름을 묻는 문제가 거의 전부다. ALSA 는 소리, SANE 은 스캐너, CUPS 는 인쇄로 먼저 묶는다.
- alsamixer 는 화면으로, amixer 는 명령 한 줄로 조절한다. amixer 는 스크립트에 넣기 좋다.
- 장치가 인식됐는지는 lspci, lsusb 로, 드라이버가 올라왔는지는 `lspci -k` 로 확인한다.

## 소리가 안 날 때

| 순서 | 확인 | 명령 |
|---|---|---|
| 1 | 장치가 보이는가 | lspci 에서 Audio, aplay -l |
| 2 | 모듈이 올라왔는가 | lsmod 에서 snd |
| 3 | 음소거인가 | alsamixer 에서 MM 표시. m 키로 해제 |
| 4 | 시험 재생 | speaker-test -c 2 |
| 5 | 다른 출력으로 가는가 | pavucontrol |
| 6 | 설정 저장 | alsactl store |

## ALSA 와 OSS 비교

| 항목 | OSS | ALSA |
|---|---|---|
| 도입 | 초기 리눅스 | 커널 2.6 부터 기본 |
| 장치 파일 | /dev/dsp, /dev/mixer | /dev/snd/ 아래 |
| 동시에 여러 소리 | 어려움 | dmix 로 가능 |
| 라이선스 | 일부 상용 | GPL |

## 스캐너 사용 순서

1. `sane-find-scanner` 로 연결을 확인한다.
2. `scanimage -L` 로 이름을 얻는다. 예: epson2:libusb:001:004
3. `scanimage -d epson2:libusb:001:004 --resolution 300 --format=png > a.png`
4. 그래픽으로 하려면 `xsane`.

네트워크로 나눠 쓰려면 서버에서 /etc/sane.d/saned.conf 에 허용할 주소를 적는다.

## 장치를 꽂으면 일어나는 일

커널이 장치를 인식 → udev 에 알림 → 규칙(/etc/udev/rules.d)에 맞는 이름과 권한으로 /dev 파일 생성 → 필요하면 모듈 적재 → 데스크톱이 자동 마운트.

`udevadm info -a -n /dev/sdb` 로 규칙에 쓸 속성을 보고, 고친 규칙은 `udevadm control --reload` 로 읽힌다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** CPU 구조와 개수

```
$ lscpu | grep -E '^(Architecture|CPU\(s\)|Byte Order)'
Architecture:                            x86_64
Byte Order:                              Little Endian
CPU(s):                                  12
CPU(s) scaling MHz:                      18%
```

**2.** 장치 이름과 권한을 정하는 udev 규칙 파일들

```
$ ls /etc/udev/rules.d /usr/lib/udev/rules.d 2>/dev/null | head -5 | paste -sd' '
/usr/lib/udev/rules.d: 01-md-raid-creating.rules 10-dm.rules 13-dm-disk.rules 60-tpm-udev.ru
```

**3.** 세 장치의 주 번호가 모두 1 이고 부 번호가 다르다

```
$ ls -l /dev/null /dev/zero /dev/random | awk '{print $1, $5, $6, $NF}'
crw-rw-rw- 1, 3 /dev/null
crw-rw-rw- 1, 8 /dev/random
crw-rw-rw- 1, 5 /dev/zero
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 그래픽 스캔 프로그램
2. 명령줄 스캔 도구
3. 스캐너 장치 찾기
4. 음악 CD 추출
5. wav 재생

<details><summary>답 보기</summary>

1. `xsane`
2. `scanimage`
3. `sane-find-scanner`
4. `cdparanoia`
5. `aplay`

</details>

6. wav 녹음
7. 볼륨 설정 저장
8. 명령줄 볼륨 조절
9. USB 장치 보기
10. PCI 장치 보기

<details><summary>답 보기</summary>

6. `arecord`
7. `alsactl store`
8. `amixer`
9. `lsusb`
10. `lspci`

</details>

11. 메인보드와 메모리 슬롯 정보 보기

<details><summary>답 보기</summary>

11. `dmidecode`

</details>

## 기출 스타일 10문제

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
6. alsamixer 에서 음소거된 채널에 표시되는 글자는?
   ① OO ② 00 ③ XX ④ MM
7. 스캐너 이름을 알아낸 뒤 명령줄로 스캔할 때 장치를 지정하는 옵션은?
   ① xsane -l ② sane-find-scanner -d ③ scanimage -d ④ scanimage -L
8. udev 규칙을 고친 뒤 다시 읽히는 명령은?
   ① systemctl daemon-reload ② depmod -a ③ ldconfig ④ udevadm control --reload
9. 양쪽 스피커에서 번갈아 소리를 내 시험하는 ALSA 명령은?
   ① amixer ② aplay -l ③ arecord ④ speaker-test
10. 예전 OSS 가 쓰던 사운드 장치 파일은?
   ① /dev/lp0 ② /dev/video0 ③ /dev/snd/controlC0 ④ /dev/dsp

## 외부 자료

- [ALSA 프로젝트](https://www.alsa-project.org/wiki/Main_Page)
- [SANE 프로젝트](http://www.sane-project.org/)
- [위키백과: 고급 리눅스 사운드 아키텍처](https://ko.wikipedia.org/wiki/%EA%B3%A0%EA%B8%89_%EB%A6%AC%EB%88%85%EC%8A%A4_%EC%82%AC%EC%9A%B4%EB%93%9C_%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)
- [lsusb 설명서](https://man7.org/linux/man-pages/man8/lsusb.8.html)
- [lspci 설명서](https://man7.org/linux/man-pages/man8/lspci.8.html)
- [udev 설명서](https://man7.org/linux/man-pages/man7/udev.7.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%82%AC%EC%9A%B4%EB%93%9C%2C%20%EC%8A%A4%EC%BA%90%EB%84%88%2C%20%EC%9E%A5%EC%B9%98)

---

정답: 1 ④ 2 ① 3 ① 4 ① 5 ④ 6 ④ 7 ③ 8 ④ 9 ④ 10 ④

1. alsactl store 와 alsactl restore.
2. scanimage 는 명령줄 도구.
3. aplay 는 재생, arecord 는 녹음.
4. 규칙 파일은 /etc/udev/rules.d 에 둔다.
5. OSS 프로그램을 위한 호환 기능도 있다.
6. m 키로 켜고 끈다. 켜져 있으면 00.
7. -L 은 사용할 수 있는 스캐너 목록.
8. 규칙 파일은 /etc/udev/rules.d 에 둔다.
9. aplay -l 은 재생 장치 목록.
10. /dev/lp0 은 프린터, /dev/video0 은 카메라.
