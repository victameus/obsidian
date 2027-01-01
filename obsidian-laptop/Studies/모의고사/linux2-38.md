# Day 38 · 부팅과 GRUB2

![전원을 켜서 로그인까지](img/l38.svg)

![부팅이 멈춘 단계 찾기](img/m38.svg)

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

## 풀어서 이해하기

- 부팅이 멈추면 어느 단계인지부터 가른다. GRUB 메뉴가 안 나오면 부트로더, 커널 패닉이면 커널이나 initramfs, 그 뒤면 fstab 이나 서비스 문제다.
- initramfs 는 진짜 루트 디스크를 마운트하는 데 필요한 모듈을 담은 작은 임시 시스템이다.
- 타겟은 "여기까지 켜라" 는 서비스 묶음이다. graphical.target 은 multi-user.target 을 포함한다.
- rd.break 로 들어가면 루트가 읽기 전용이다. `mount -o remount,rw /sysroot` → `chroot /sysroot` → `passwd` → `touch /.autorelabel` 순서로 암호를 바꾼다.

## 단계마다 고장 났을 때

| 화면 | 단계 | 대처 |
|---|---|---|
| 아무것도 안 나옴 | 펌웨어 | 부팅 순서 확인 |
| grub> 또는 grub rescue> | 부트로더 | set root, linux, initrd 를 직접 입력하거나 grub2-install |
| Kernel panic | 커널, initramfs | 이전 커널 선택, dracut -f 로 initramfs 재생성 |
| Give root password for maintenance | fstab 오류 | 잘못된 줄을 고치고 재부팅 |
| 로그인 화면만 안 나옴 | 서비스 | systemctl --failed, journalctl -xb |

## root 암호 초기화 따라 하기

1. GRUB 메뉴에서 e 를 누른다.
2. linux 로 시작하는 줄 끝에 `rd.break` 를 더하고 Ctrl+X.
3. `mount -o remount,rw /sysroot`
4. `chroot /sysroot` 다음 `passwd`
5. `touch /.autorelabel` (SELinux 표시 다시 붙이기)
6. exit 두 번

이런 일을 막으려면 `grub2-setpassword` 로 GRUB 메뉴에 암호를 건다.

## BIOS 와 UEFI

| 항목 | BIOS | UEFI |
|---|---|---|
| 파티션 표 | MBR | GPT |
| 부트로더 위치 | 디스크 첫 512바이트 | /boot/efi (FAT32) |
| 디스크 한계 | 2TB | 사실상 없음 |
| 보안 부팅 | 없음 | 있음 |

## 부팅 시간 분석

`systemd-analyze` 는 전체 시간을, `systemd-analyze blame` 은 오래 걸린 서비스를 순서대로 보여 준다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 현재 기본 타겟

```
$ systemctl --root=/ get-default
graphical.target
```

**2.** 텍스트 모드로 바꾸면 default.target 링크가 바뀐다

```
$ systemctl --root=/ set-default multi-user.target 2>&1; ls -l /etc/systemd/system/default.target | sed 's/.*default/default/'
Created symlink /etc/systemd/system/default.target → /usr/lib/systemd/system/multi-user.targ
default.target -> /usr/lib/systemd/system/multi-user.target
```

**3.** 런레벨 이름은 타겟으로 연결된 별명이다

```
$ ls -l /usr/lib/systemd/system/runlevel?.target | awk '{print $9, $10, $11}' | sed 's#/usr/lib/systemd/system/##'
runlevel0.target -> poweroff.target
runlevel1.target -> rescue.target
runlevel2.target -> multi-user.target
runlevel3.target -> multi-user.target
runlevel4.target -> multi-user.target
runlevel5.target -> graphical.target
runlevel6.target -> reboot.target
```

**4.** 그래픽 타겟은 다중 사용자 타겟을 먼저 필요로 한다

```
$ cat /usr/lib/systemd/system/graphical.target | grep -E 'Requires|After'
Requires=multi-user.target
After=multi-user.target rescue.service rescue.target display-manager.service
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 기본 타겟을 텍스트 모드로 바꾸기
2. 지금 바로 복구 모드로 바꾸기
3. 현재 기본 타겟 확인하기
4. 지금 전원 끄기
5. 10분 뒤 재부팅 예약하기

<details><summary>답 보기</summary>

1. `systemctl set-default multi-user.target`
2. `systemctl isolate rescue.target`
3. `systemctl get-default`
4. `shutdown -h now`
5. `shutdown -r +10`

</details>

6. 예약한 종료 취소하기
7. GRUB2 설정 파일 새로 만들기
8. 현재 런레벨 보기

<details><summary>답 보기</summary>

6. `shutdown -c`
7. `grub2-mkconfig -o /boot/grub2/grub.cfg`
8. `runlevel`

</details>

## 기출 스타일 10문제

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
6. fstab 을 잘못 적어 복구 모드로 들어갔을 때 할 일은?
   ① GRUB 을 지운다 ② 커널을 다시 설치한다 ③ 잘못된 줄을 고치고 재부팅한다 ④ 디스크를 포맷한다
7. initramfs 를 다시 만드는 명령은? (레드햇 계열)
   ① grub2-install ② depmod -a ③ mkinitrd -v ④ dracut -f
8. 부팅이 느릴 때 오래 걸린 서비스를 순서대로 보여 주는 명령은?
   ① systemctl list-units ② uptime ③ systemd-analyze blame ④ dmesg
9. UEFI 시스템에서 부트로더가 저장되는 파티션의 파일시스템은?
   ① swap ② ext4 ③ XFS ④ FAT32
10. 아무나 GRUB 메뉴를 편집하지 못하게 하는 방법은?
   ① GRUB 암호를 설정한다 ② 커널을 압축한다 ③ GRUB_TIMEOUT 을 늘린다 ④ 기본 타겟을 바꾼다

## 외부 자료

- [GRUB 설명 (Arch Wiki)](https://wiki.archlinux.org/title/GRUB)
- [위키백과: GNU GRUB](https://ko.wikipedia.org/wiki/GNU_GRUB)
- [shutdown 설명서](https://man7.org/linux/man-pages/man8/shutdown.8.html)
- [bootup 설명서](https://man7.org/linux/man-pages/man7/bootup.7.html)
- [systemd.special 설명서](https://man7.org/linux/man-pages/man7/systemd.special.7.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EB%B6%80%ED%8C%85%EA%B3%BC%20GRUB2)

---

정답: 1 ③ 2 ③ 3 ② 4 ④ 5 ③ 6 ③ 7 ④ 8 ③ 9 ④ 10 ①

1. 런레벨 5 에 해당한다.
2. 우분투에서는 update-grub.
3. -r 재부팅, -h 종료, -c 예약 취소.
4. isolate 는 지금 상태만 바꾼다.
5. 단위는 초.
6. 루트를 읽기쓰기로 다시 마운트한 뒤 고친다.
7. 우분투는 update-initramfs -u.
8. 전체 시간은 systemd-analyze.
9. EFI 시스템 파티션은 보통 /boot/efi 에 마운트된다.
10. grub2-setpassword 를 쓴다.
