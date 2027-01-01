# Day 38 · 부팅과 GRUB2

## 부팅 순서

전원 → BIOS/UEFI → 부트로더(GRUB2) → 커널과 initramfs → systemd(PID 1) → 기본 타겟 → 로그인

## 런레벨과 타겟

| 런레벨 | 타겟 | 뜻 |
|---|---|---|
| 0 | poweroff.target | 종료 |
| 1 | rescue.target | 단일 사용자, 복구 |
| 2, 3, 4 | multi-user.target | 텍스트 다중 사용자 |
| 5 | graphical.target | 그래픽 |
| 6 | reboot.target | 재부팅 |

| 명령 | 뜻 |
|---|---|
| systemctl set-default multi-user.target | 기본 타겟 변경 |
| systemctl isolate rescue.target | 지금 전환 |
| runlevel, who -r | 현재 런레벨 |
| init 6, telinit 6 | 재부팅 |

- 예전에는 /etc/inittab 의 initdefault 로 기본 런레벨을 정했다.

## GRUB2

| 파일, 명령 | 뜻 |
|---|---|
| /etc/default/grub | 사용자가 고치는 설정 |
| GRUB_TIMEOUT=5 | 메뉴 대기 초 |
| GRUB_DEFAULT=0 | 기본 항목 |
| GRUB_CMDLINE_LINUX | 커널 인자 |
| grub2-mkconfig -o /boot/grub2/grub.cfg | 설정 만들기 (우분투는 update-grub) |
| /etc/grub.d/ | 메뉴를 만드는 스크립트 |

- grub.cfg 는 직접 고치지 않는다.
- root 암호 복구: 메뉴에서 e → 커널 줄 끝에 rd.break 추가 → Ctrl+X.

## 종료

| 명령 | 뜻 |
|---|---|
| shutdown -h now | 지금 종료 |
| shutdown -r +10 | 10분 뒤 재부팅 |
| shutdown -c | 예약 취소 |
| reboot, poweroff, halt | 재부팅, 전원 끄기, 정지 |

## 기출 스타일 5문제

1. 그래픽 로그인 화면에 해당하는 systemd 타겟은?
   ① default.target 만 가능 ② multi-user.target ③ graphical.target ④ rescue.target
2. /etc/default/grub 을 고친 뒤 실행할 명령은?
   ① grub2-install --help ② systemctl daemon-reload ③ grub2-mkconfig -o /boot/grub2/grub.cfg ④ ldconfig
3. 10분 뒤에 재부팅하도록 예약하는 명령은?
   ① reboot -t 10m ② shutdown -r +10 ③ shutdown -h +10 ④ init 6 +10
4. 부팅 기본 타겟을 텍스트 다중 사용자 모드로 바꾸는 명령은?
   ① systemctl enable runlevel3 ② systemctl get-default multi-user.target ③ systemctl isolate graphical.target ④ systemctl set-default multi-user.target
5. GRUB2 메뉴의 대기 시간을 정하는 항목은?
   ① GRUB_DISTRIBUTOR ② GRUB_DEFAULT ③ GRUB_TIMEOUT ④ GRUB_CMDLINE_LINUX

---

정답: 1 ③ 2 ③ 3 ② 4 ④ 5 ③

1. 런레벨 5 에 해당한다.
2. 우분투에서는 update-grub.
3. -r 재부팅, -h 종료, -c 예약 취소.
4. isolate 는 지금 상태만 바꾼다.
5. 단위는 초.
