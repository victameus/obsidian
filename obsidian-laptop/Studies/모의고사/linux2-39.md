# Day 39 · 커널 모듈과 커널 정보

## 모듈 명령

| 명령 | 뜻 |
|---|---|
| lsmod | 적재된 모듈 목록 (/proc/modules) |
| insmod 경로.ko | 하나만 적재. 의존성 처리 안 함 |
| modprobe 이름 | 의존성까지 적재 |
| modprobe -r 이름 | 제거 |
| rmmod 이름 | 하나만 제거 |
| modinfo 이름 | 정보 |
| depmod -a | 의존성 목록 다시 만들기 |

| 경로 | 내용 |
|---|---|
| /lib/modules/커널버전 | 모듈 위치 |
| modules.dep | 의존성 목록 |
| /etc/modprobe.d/ | 옵션, 차단(blacklist) |
| /etc/modules-load.d/ | 부팅 때 적재할 모듈 |

## 커널 정보

| 명령, 파일 | 뜻 |
|---|---|
| uname -r / -a | 커널 버전 / 전체 정보 |
| /proc/cpuinfo, meminfo | CPU, 메모리 정보 |
| sysctl -a | 커널 변수 보기 |
| sysctl -w net.ipv4.ip_forward=1 | 바로 변경 |
| /etc/sysctl.conf | 부팅 후에도 유지 (sysctl -p 로 적용) |

## 커널 컴파일

| 순서 | 명령 |
|---|---|
| 1 | make mrproper (이전 설정까지 모두 삭제) |
| 2 | make menuconfig (텍스트 메뉴 설정, .config 생성) |
| 3 | make bzImage |
| 4 | make modules, make modules_install |
| 5 | make install |

- config 는 질문 방식, menuconfig 는 텍스트 메뉴, xconfig 는 Qt 그래픽, gconfig 는 GTK 그래픽.
- 커널 버전 확인 예: 5.14.0 에서 5 는 주 버전, 14 는 부 버전.

## 기출 스타일 5문제

1. 모듈의 의존성 파일 modules.dep 를 새로 만드는 명령은?
   ① insmod ② modinfo ③ lsmod ④ depmod
2. 현재 사용 중인 커널 버전을 출력하는 명령은?
   ① lsmod ② uname -n ③ hostname ④ uname -r
3. 커널 변수를 재부팅 후에도 유지하려면 적는 파일은?
   ① /etc/fstab ② /proc/cmdline ③ /etc/sysctl.conf ④ /etc/default/grub
4. insmod 와 modprobe 의 차이로 옳은 것은?
   ① modprobe 는 모듈 목록만 보여 준다 ② insmod 는 모듈을 제거한다 ③ insmod 는 의존하는 모듈을 함께 올려 주지 않는다 ④ 두 명령은 같다
5. 커널 설정을 텍스트 메뉴 화면에서 하는 명령은?
   ① make xconfig ② make mrproper ③ make menuconfig ④ make bzImage

---

정답: 1 ④ 2 ④ 3 ③ 4 ③ 5 ③

1. modprobe 는 이 파일을 보고 필요한 모듈을 함께 올린다.
2. -n 은 호스트명, -m 은 기계 종류.
3. sysctl -p 로 바로 적용할 수 있다.
4. insmod 는 .ko 파일 경로를 직접 지정한다.
5. 결과는 .config 에 저장된다. mrproper 는 그 설정까지 지운다.
