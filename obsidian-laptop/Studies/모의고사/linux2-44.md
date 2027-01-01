# Day 44 · 네트워크 점검 명령

## 명령

| 명령 | 용도 |
|---|---|
| ping -c 4 주소 | 4번만 응답 확인 (ICMP) |
| traceroute, tracepath | 거치는 라우터 경로 |
| mtr | ping 과 traceroute 를 합친 실시간 화면 |
| nslookup, dig, host | DNS 조회 |
| dig -x IP | IP 로 이름 찾기 |
| whois 도메인 | 도메인 등록 정보 |
| ss -tln | 대기 중인 TCP 포트 |
| tcpdump -i eth0 port 80 | 패킷 보기 |
| ethtool eth0 | 랜카드 속도, 연결 상태 |
| arp -a | IP 와 MAC 짝 |
| curl -I 주소 | HTTP 헤더만 보기 |
| hostname -I | 내 IP |

## netstat 옵션

| 옵션 | 뜻 |
|---|---|
| -a | 모두 |
| -t / -u | TCP / UDP |
| -n | 숫자로 |
| -l | 대기 중인 것만 |
| -p | 프로세스 이름과 PID |
| -r | 라우팅 표 |
| -i | 장치별 통계 |

## 연결 상태

| 상태 | 뜻 |
|---|---|
| LISTEN | 연결을 기다림 |
| SYN_SENT | 연결 요청을 보냄 |
| SYN_RECV | 요청을 받고 응답함 |
| ESTABLISHED | 연결됨 |
| CLOSE_WAIT | 상대가 끊어서 닫기를 기다림 |
| TIME_WAIT | 닫은 뒤 잠시 대기 |

## 문제 찾는 순서

1. ip addr 로 내 주소 확인
2. 게이트웨이에 ping
3. 8.8.8.8 에 ping (외부 연결)
4. 도메인 이름으로 ping (DNS)

## 기출 스타일 5문제

1. 8.8.8.8 은 ping 이 되는데 도메인 이름으로는 안 될 때 의심할 것은?
   ① 랜케이블 ② 게이트웨이 주소 ③ 서브넷 마스크 ④ DNS 설정
2. netstat 에서 라우팅 표를 보는 옵션은?
   ① -l ② -r ③ -p ④ -a
3. 연결이 맺어져 통신 중인 TCP 상태는?
   ① ESTABLISHED ② LISTEN ③ TIME_WAIT ④ SYN_SENT
4. 랜카드의 연결 속도와 이중 통신 방식을 확인하는 명령은?
   ① whois ② dig ③ tcpdump ④ ethtool
5. ping 이 사용하는 프로토콜은?
   ① UDP ② ARP ③ ICMP ④ TCP

---

정답: 1 ④ 2 ② 3 ① 4 ④ 5 ③

1. 외부 연결은 되므로 이름을 주소로 바꾸는 단계의 문제다. /etc/resolv.conf 확인.
2. netstat -rn 은 route -n 과 비슷한 결과다.
3. LISTEN 은 기다리는 상태.
4. 예: ethtool eth0
5. Echo Request 와 Echo Reply 를 주고받는다.
