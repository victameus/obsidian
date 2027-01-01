# Day 39 · 커널 모듈과 커널 정보

![모듈은 필요할 때 커널에 끼운다](img/l39.svg)

![커널 기능을 넣는 세 방법](img/m39.svg)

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

## 풀어서 이해하기

- 모듈은 커널을 다시 컴파일하지 않고 기능을 넣고 빼는 부품이다. 장치를 꽂으면 udev 가 알맞은 모듈을 modprobe 로 올린다.
- lsmod 의 세 번째 칸은 사용 중인 개수다. 0 이 아니면 rmmod 로 뺄 수 없다.
- /proc/sys 아래 파일이 커널 변수다. net.ipv4.ip_forward 는 /proc/sys/net/ipv4/ip_forward 와 같다. 점을 / 로 바꾸면 된다.
- sysctl -w 는 지금만, /etc/sysctl.conf 는 다음 부팅에도 적용된다.

## 모듈 문제 해결

와이파이가 안 잡힌다고 하자.

1. `lspci -k` 로 장치와 "Kernel driver in use" 를 본다.
2. 비어 있으면 `modinfo 이름` 으로 모듈이 있는지 본다.
3. `modprobe 이름` 으로 올리고 `dmesg` 의 마지막 줄을 본다.
4. 부팅마다 올리려면 /etc/modules-load.d/wifi.conf 에 이름을 적는다.
5. 다른 모듈과 충돌하면 /etc/modprobe.d/block.conf 에 `blacklist 이름` 을 적는다.

## 자주 바꾸는 커널 변수

| 변수 | 뜻 |
|---|---|
| net.ipv4.ip_forward | 다른 곳으로 패킷 전달 (공유기 역할) |
| net.ipv4.icmp_echo_ignore_all | ping 응답 끄기 |
| net.ipv4.tcp_syncookies | SYN 플러딩 방어 |
| vm.swappiness | 스왑을 쓰려는 정도 (0~100) |
| fs.file-max | 열 수 있는 파일 총수 |
| kernel.sysrq | 비상 키 사용 |

## 커널 컴파일 명령 비교

| 명령 | 지우는 것 |
|---|---|
| make clean | 오브젝트 파일. 설정은 남김 |
| make mrproper | 설정(.config)까지 |
| make distclean | 편집기 백업 파일까지 모두 |

설정 화면의 표시는 `[*]` 커널에 포함, `[M]` 모듈로, `[ ]` 제외를 뜻한다. 부팅에 꼭 필요한 파일시스템은 커널에 포함하거나 initramfs 에 넣어야 한다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 커널 버전, 기계 종류, 커널 이름

```
$ uname -r; uname -m; uname -s
6.8.0-163-generic
x86_64
Linux
```

**2.** 이름, 크기, 쓰는 곳의 수

```
$ lsmod | head -4
Module                  Size  Used by
tls                   155648  0
tcp_diag               12288  0
inet_diag              28672  1 tcp_diag
```

**3.** 같은 값을 파일과 명령 두 방법으로 읽는다

```
$ cat /proc/sys/net/ipv4/ip_forward; sysctl net.ipv4.ip_forward
1
net.ipv4.ip_forward = 1
```

**4.** 커널 변수 두 개

```
$ sysctl kernel.hostname vm.swappiness
kernel.hostname = study
vm.swappiness = 60
```

**5.** CPU 개수와 메모리 크기

```
$ grep -m1 'model name' /proc/cpuinfo | cut -d: -f1; grep -c ^processor /proc/cpuinfo; grep MemTotal /proc/meminfo
model name
12
MemTotal:       15972972 kB
```

**6.** 배포판이 제공하는 기본값 파일들

```
$ ls /usr/lib/sysctl.d | head -3
10-default-yama-scope.conf
50-redhat.conf
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 적재된 모듈 보기
2. 의존성까지 함께 모듈 올리기
3. 의존성까지 함께 모듈 내리기
4. 모듈 하나만 내리기
5. 모듈 설명 보기

<details><summary>답 보기</summary>

1. `lsmod`
2. `modprobe e1000`
3. `modprobe -r e1000`
4. `rmmod e1000`
5. `modinfo e1000`

</details>

6. 모듈 의존성 목록 새로 만들기
7. 커널 변수 전부 보기
8. sysctl.conf 를 바로 적용하기
9. 커널 버전 보기

<details><summary>답 보기</summary>

6. `depmod -a`
7. `sysctl -a`
8. `sysctl -p`
9. `uname -r`

</details>

## 기출 스타일 10문제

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
6. 커널 설정 화면에서 M 으로 표시한 기능은?
   ① 모듈로 만들어 필요할 때 적재한다 ② 사용하지 않는다 ③ 메모리에 항상 둔다 ④ 커널에 포함한다
7. 특정 모듈이 자동으로 올라오지 않게 하는 설정은?
   ① /etc/modules-load.d 에 적는다 ② /etc/fstab 에 적는다 ③ /etc/modprobe.d 에 blacklist 를 적는다 ④ lsmod 에서 지운다
8. 서버가 ping 에 응답하지 않게 하는 커널 변수는?
   ① net.ipv4.icmp_echo_ignore_all ② net.ipv4.tcp_syncookies ③ vm.swappiness ④ net.ipv4.ip_forward
9. 커널 소스에서 .config 는 남기고 컴파일 결과만 지우는 명령은?
   ① make mrproper ② make distclean ③ make clean ④ make config
10. 장치별로 어떤 커널 드라이버가 쓰이는지 보는 명령은?
   ① lsusb ② lspci -k ③ lsblk ④ lscpu

## 외부 자료

- [위키백과: 적재 가능 커널 모듈](https://ko.wikipedia.org/wiki/%EC%A0%81%EC%9E%AC_%EA%B0%80%EB%8A%A5_%EC%BB%A4%EB%84%90_%EB%AA%A8%EB%93%88)
- [lsmod 설명서](https://man7.org/linux/man-pages/man8/lsmod.8.html)
- [modprobe 설명서](https://man7.org/linux/man-pages/man8/modprobe.8.html)
- [sysctl 설명서](https://man7.org/linux/man-pages/man8/sysctl.8.html)
- [uname 설명서](https://man7.org/linux/man-pages/man1/uname.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%BB%A4%EB%84%90%20%EB%AA%A8%EB%93%88%EA%B3%BC%20%EC%BB%A4%EB%84%90%20%EC%A0%95%EB%B3%B4)

---

정답: 1 ④ 2 ④ 3 ③ 4 ③ 5 ③ 6 ① 7 ③ 8 ① 9 ③ 10 ②

1. modprobe 는 이 파일을 보고 필요한 모듈을 함께 올린다.
2. -n 은 호스트명, -m 은 기계 종류.
3. sysctl -p 로 바로 적용할 수 있다.
4. insmod 는 .ko 파일 경로를 직접 지정한다.
5. 결과는 .config 에 저장된다. mrproper 는 그 설정까지 지운다.
6. 별표는 커널에 포함, 빈칸은 제외.
7. modules-load.d 는 반대로 올릴 모듈을 적는 곳이다.
8. 1 로 바꾸면 응답하지 않는다.
9. mrproper 는 설정까지 지운다.
10. Kernel driver in use 줄을 본다.
