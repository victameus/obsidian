# Day 21 · 서비스 관리와 3주차 정리

![start 와 enable 은 다른 시간을 다룬다](img/l21.svg)

![유닛 파일의 세 부분](img/m21.svg)

## systemctl

| 명령 | 뜻 |
|---|---|
| start / stop / restart | 시작 / 정지 / 재시작 |
| reload | 끄지 않고 설정만 다시 읽기 |
| status | 상태와 최근 로그 |
| enable / disable | 부팅 때 자동 시작 켜기 / 끄기 |
| enable --now | 켜면서 바로 시작 |
| is-active / is-enabled | 실행 중인지 / 자동 시작인지 |
| mask / unmask | 아예 시작 못 하게 막기 / 풀기 |
| daemon-reload | 유닛 파일을 고친 뒤 다시 읽기 |
| list-units --type=service | 서비스 목록 |

- 유닛 파일 위치: 패키지 기본은 /usr/lib/systemd/system, 관리자 수정은 /etc/systemd/system (이쪽이 우선).
- 예전 방식: `service httpd start`, `chkconfig httpd on`.

## 데몬 실행 방식

| 방식 | 특징 |
|---|---|
| standalone | 항상 메모리에 떠 있음. 응답이 빠름 (httpd, sshd) |
| inetd, xinetd | 요청이 올 때 슈퍼 데몬이 실행. 메모리 절약 (telnet, ftp) |

## 3주차 헷갈리는 짝

| 짝 | 구분 |
|---|---|
| start / enable | 지금 / 부팅 때 |
| disable / mask | 수동 시작 가능 / 불가 |
| killall / pkill | 정확한 이름 / 패턴 |
| nice / renice | 새로 실행 / 실행 중 |
| bg / nohup | 뒤에서 실행 / 로그아웃 후에도 |

## 풀어서 이해하기

- enable 은 부팅 때 읽는 디렉토리에 링크를 하나 만드는 일이다. 그래서 enable 만 하면 지금은 시작되지 않는다.
- 설정을 고친 뒤 restart 가 부담스러우면 reload 를 먼저 생각한다. 지원하지 않는 서비스는 restart 해야 한다.
- 시작에 실패하면 `systemctl status 이름` 으로 원인 줄을 보고 `journalctl -u 이름 -n 50` 으로 앞뒤를 본다.
- 유닛 파일을 직접 고치기보다 `systemctl edit 이름` 으로 덮어쓰면 패키지를 업데이트해도 남는다.

## 유닛 파일 직접 만들기

```
[Unit]
Description=My app
After=network.target

[Service]
ExecStart=/opt/app/run.sh
Restart=on-failure
User=app

[Install]
WantedBy=multi-user.target
```

| 항목 | 뜻 |
|---|---|
| After | 이것보다 나중에 시작 |
| Requires / Wants | 꼭 필요 / 있으면 좋음 |
| ExecStart | 실행할 명령 (전체 경로) |
| Restart | 죽으면 다시 시작하는 조건 |
| User | 실행 계정 |
| WantedBy | enable 할 때 연결될 타겟 |

/etc/systemd/system/app.service 로 저장하고 daemon-reload, enable --now 순서로 켠다.

## 유닛 종류

| 확장자 | 대상 |
|---|---|
| .service | 서비스 |
| .target | 유닛 묶음 |
| .socket | 접속이 오면 서비스 시작 (xinetd 역할) |
| .timer | 예약 실행 |
| .mount | 마운트 |

## SysV 와 비교

| 하는 일 | SysV | systemd |
|---|---|---|
| 시작 | service httpd start | systemctl start httpd |
| 자동 시작 | chkconfig httpd on | systemctl enable httpd |
| 목록 | chkconfig --list | systemctl list-unit-files |
| 스크립트 위치 | /etc/init.d | /usr/lib/systemd/system |
| 런레벨 3 | /etc/rc3.d | multi-user.target |

/etc/rc3.d 안의 S80httpd 는 80번째로 시작(S), K20httpd 는 종료(K)를 뜻한다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 서비스 유닛 파일의 세 부분을 본다

```
$ sed -n '1,14p' /usr/lib/systemd/system/sshd.service
[Unit]
Description=OpenSSH server daemon
Documentation=man:sshd(8) man:sshd_config(5)
After=network.target sshd-keygen.target
Wants=sshd-keygen.target

[Service]
Type=notify
EnvironmentFile=-/etc/sysconfig/sshd
ExecStart=/usr/sbin/sshd -D $OPTIONS
ExecReload=/bin/kill -HUP $MAINPID
KillMode=process
Restart=on-failure
RestartSec=42s
```

**2.** 타겟과 서비스 파일이 모여 있는 곳

```
$ ls /usr/lib/systemd/system | grep -E 'multi-user.target$|graphical.target$|cron|httpd.service$'
crond.service
graphical.target
httpd.service
multi-user.target
```

**3.** enable 은 링크를 만드는 일이다

```
$ systemctl --root=/ enable httpd 2>&1
Created symlink /etc/systemd/system/multi-user.target.wants/httpd.service → /usr/lib/systemd
```

**4.** 켜졌는지 확인하고 끄면 링크가 지워진다

```
$ systemctl --root=/ is-enabled httpd; systemctl --root=/ disable httpd 2>&1
enabled
Removed "/etc/systemd/system/multi-user.target.wants/httpd.service".
```

**5.** mask 는 /dev/null 로 연결해 시작 자체를 막는다

```
$ systemctl --root=/ mask httpd 2>&1; ls -l /etc/systemd/system/httpd.service | sed 's/.*httpd/httpd/'
Created symlink /etc/systemd/system/httpd.service → /dev/null.
httpd.service -> /dev/null
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 지금 바로 서비스 시작하기
2. 부팅 때 자동으로 시작되게 하기
3. 자동 시작도 켜고 지금도 시작하기
4. 끊김 없이 설정만 다시 읽기
5. 서비스 상태와 최근 로그 보기

<details><summary>답 보기</summary>

1. `systemctl start httpd`
2. `systemctl enable httpd`
3. `systemctl enable --now httpd`
4. `systemctl reload httpd`
5. `systemctl status httpd`

</details>

6. 자동 시작 여부만 확인하기
7. 수동 시작까지 막기
8. 유닛 파일을 고친 뒤 다시 읽히기

<details><summary>답 보기</summary>

6. `systemctl is-enabled httpd`
7. `systemctl mask httpd`
8. `systemctl daemon-reload`

</details>

## 기출 스타일 10문제

1. 유닛 파일을 직접 수정한 뒤 systemd 가 다시 읽게 하는 명령은?
   ① systemctl isolate ② systemctl daemon-reload ③ systemctl reload-all ④ systemctl restart
2. 서비스를 수동으로도 시작하지 못하게 막는 명령은?
   ① systemctl mask ② systemctl kill ③ systemctl disable ④ systemctl stop
3. 요청이 들어올 때만 서비스를 실행해 메모리를 아끼는 데몬 방식은?
   ① exec 방식 ② fork 방식 ③ xinetd 방식 ④ standalone 방식
4. 예전 SysV 방식에서 부팅 때 서비스 자동 시작을 설정하던 명령은?
   ① telinit ② runlevel ③ chkconfig ④ service
5. 서비스를 끊지 않고 설정만 다시 읽게 하는 것은?
   ① systemctl reload httpd ② systemctl stop httpd ③ systemctl status httpd ④ systemctl restart httpd
6. 유닛 파일에서 서비스가 죽었을 때 다시 시작하게 하는 항목은?
   ① After ② WantedBy ③ Restart ④ ExecStart
7. systemd 에서 예전 xinetd 처럼 접속이 올 때 서비스를 시작하게 하는 유닛은?
   ① .target ② .socket ③ .mount ④ .timer
8. /etc/rc3.d/S80httpd 의 S 가 뜻하는 것은?
   ① 그 런레벨에서 시작한다 ② 보안 서비스다 ③ 시스템 계정이다 ④ 정지한다
9. 서비스의 자동 시작 여부를 전체 목록으로 보는 명령은?
   ① systemctl show ② systemctl list-units ③ systemctl status ④ systemctl list-unit-files
10. enable 명령이 실제로 하는 일은?
   ① 유닛 파일을 삭제한다 ② 서비스를 바로 시작한다 ③ 타겟의 wants 디렉토리에 링크를 만든다 ④ 커널을 다시 읽는다

## 외부 자료

- [위키백과: Systemd](https://ko.wikipedia.org/wiki/Systemd)
- [systemctl 설명서](https://man7.org/linux/man-pages/man1/systemctl.1.html)
- [systemd.service 설명서](https://man7.org/linux/man-pages/man5/systemd.service.5.html)
- [systemd.unit 설명서](https://man7.org/linux/man-pages/man5/systemd.unit.5.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%84%9C%EB%B9%84%EC%8A%A4%20%EA%B4%80%EB%A6%AC%EC%99%80%203%EC%A3%BC%EC%B0%A8%20%EC%A0%95%EB%A6%AC)

---

정답: 1 ② 2 ① 3 ③ 4 ③ 5 ① 6 ③ 7 ② 8 ① 9 ④ 10 ③

1. 그 다음 해당 서비스를 restart 한다.
2. disable 은 자동 시작만 끄므로 start 는 가능하다.
3. 대신 응답은 standalone 보다 느리다.
4. 지금의 systemctl enable 에 해당한다.
5. restart 는 껐다 켜므로 연결이 끊길 수 있다.
6. on-failure, always 같은 값을 쓴다.
7. 소켓을 대신 열고 있다가 요청이 오면 서비스를 켠다.
8. K 는 종료. 숫자는 순서다.
9. list-units 는 현재 메모리에 올라온 유닛을 보여 준다.
10. 부팅할 때 그 링크를 보고 시작한다.
