# Day 21 · 서비스 관리와 3주차 정리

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

## 기출 스타일 5문제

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

---

정답: 1 ② 2 ① 3 ③ 4 ③ 5 ①

1. 그 다음 해당 서비스를 restart 한다.
2. disable 은 자동 시작만 끄므로 start 는 가능하다.
3. 대신 응답은 standalone 보다 느리다.
4. 지금의 systemctl enable 에 해당한다.
5. restart 는 껐다 켜므로 연결이 끊길 수 있다.
