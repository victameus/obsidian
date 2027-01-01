# Day 44 · 네트워크 점검 명령

![연결이 안 될 때 안쪽부터 확인](img/l44.svg)

![오류 문구가 알려 주는 것](img/m44.svg)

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

## 풀어서 이해하기

- 문제는 안쪽에서 바깥쪽으로 좁혀 간다. 한 단계가 되면 그 안쪽은 모두 정상이라는 뜻이다.
- ping 이 안 된다고 꺼진 것은 아니다. 방화벽이 ICMP 만 막았을 수 있어 `ss` 나 `curl` 로 포트도 확인한다.
- LISTEN 의 주소가 127.0.0.1 이면 내 컴퓨터에서만 접속된다. 0.0.0.0 이면 모든 주소에서 받는다.
- netstat 과 ifconfig 는 예전 도구(net-tools)이고 지금은 ss 와 ip 가 기본이다. 시험에는 둘 다 나온다.

## 오류 문구로 원인 좁히기

| 문구 | 뜻 | 의심할 곳 |
|---|---|---|
| Network is unreachable | 갈 길이 없음 | 내 라우팅 표, 게이트웨이 |
| Destination Host Unreachable | 같은 망에서 상대가 응답 없음 | IP 오타, 상대 전원, 케이블 |
| Request timeout | 답이 안 옴 | 방화벽, 중간 경로 |
| Connection refused | 상대는 있는데 그 포트를 여는 프로그램이 없음 | 서비스 상태 |
| Connection timed out | 포트까지 가지 못함 | 방화벽 DROP |
| Name or service not known | 이름을 주소로 못 바꿈 | DNS |
| No route to host | 경로가 없거나 방화벽이 거부 | 라우팅, REJECT 규칙 |

refused 와 timed out 의 차이를 아는 것만으로 서비스 문제인지 방화벽 문제인지 바로 갈린다.

## dig 결과 읽기

`dig example.com` 의 ANSWER SECTION 한 줄:

`example.com.  3600  IN  A  93.184.216.34`

| 칸 | 뜻 |
|---|---|
| 이름 | 끝의 점은 최상위를 뜻함 |
| 3600 | 이 답을 기억해도 되는 시간(초), TTL |
| A | 레코드 종류 |

| 레코드 | 내용 |
|---|---|
| A / AAAA | IPv4 / IPv6 주소 |
| CNAME | 다른 이름의 별명 |
| MX | 메일 서버와 우선순위 |
| NS | 이 도메인을 맡은 DNS 서버 |
| PTR | IP 에서 이름으로 (역방향) |
| TXT | 메모. SPF 같은 메일 인증 |
| SOA | 영역의 관리 정보 |

## ping 의 TTL

응답의 ttl 은 지나온 라우터 수만큼 줄어든다. 처음 값이 64(리눅스), 128(윈도우)이라 응답의 ttl 이 57 이면 리눅스 계열까지 7개를 거쳤다고 짐작할 수 있다. traceroute 는 TTL 을 1부터 늘려 가며 경로를 알아낸다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 응답률과 시간 요약

```
$ ping -c 2 127.0.0.1 | tail -3
--- 127.0.0.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1053ms
rtt min/avg/max/mdev = 0.039/0.044/0.049/0.005 ms
```

**2.** 두 포트가 대기 중이다. 0.0.0.0 은 모든 주소, 127.0.0.1 은 내부 전용

```
$ nc -l 127.0.0.1 8081 & nc -l 8080 & sleep 0.3; ss -tlnp | cut -c1-90
State  Recv-Q Send-Q Local Address:Port Peer Address:PortProcess
LISTEN 0      10         127.0.0.1:8081      0.0.0.0:*    users:(("nc",pid=11,fd=3))
LISTEN 0      10           0.0.0.0:8080      0.0.0.0:*    users:(("nc",pid=12,fd=3))
```

**3.** 같은 내용을 netstat 으로

```
$ netstat -tln | head -5
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State
tcp        0      0 127.0.0.1:8081          0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:8080            0.0.0.0:*               LISTEN
```

**4.** 라우팅 표. U 는 사용 중, G 는 게이트웨이

```
$ netstat -rn | head -4
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
0.0.0.0         172.17.0.1      0.0.0.0         UG        0 0          0 eth0
172.17.0.0      0.0.0.0         255.255.0.0     U         0 0          0 eth0
```

**5.** 간단한 웹 서버의 응답 헤더

```
$ python3 -m http.server 8090 > /dev/null 2>&1 & sleep 0.7; curl -sI localhost:8090 | head -2
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.9.25
```

**6.** 이름이 내부 주소로 풀린다

```
$ getent hosts localhost; arp -n | head -2
::1             localhost ip6-localhost ip6-loopback
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 네 번만 응답 확인하기
2. 거치는 라우터 보기
3. 도메인의 IP 를 자세히 조회하기
4. IP 로 도메인 이름 찾기
5. 대기 중인 TCP 포트를 숫자로 보기

<details><summary>답 보기</summary>

1. `ping -c 4 8.8.8.8`
2. `traceroute 8.8.8.8`
3. `dig example.com`
4. `dig -x 8.8.8.8`
5. `ss -tln`

</details>

6. 랜카드의 연결 속도 보기
7. 80번 포트 패킷 들여다보기
8. 도메인 등록 정보 보기
9. HTTP 응답 헤더만 보기

<details><summary>답 보기</summary>

6. `ethtool eth0`
7. `tcpdump -i eth0 port 80`
8. `whois example.com`
9. `curl -I http://example.com`

</details>

## 기출 스타일 10문제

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
6. 접속했을 때 Connection refused 가 나오면 가장 먼저 확인할 것은?
   ① 랜케이블이 꽂혀 있는지 ② 내 컴퓨터의 게이트웨이 ③ DNS 서버 주소 ④ 상대 서버에서 그 서비스가 실행 중인지
7. 메일 서버 정보를 담은 DNS 레코드는?
   ① PTR ② MX ③ A ④ CNAME
8. 다른 이름의 별명을 지정하는 DNS 레코드는?
   ① TXT ② NS ③ SOA ④ CNAME
9. traceroute 가 경로를 알아내는 원리는?
   ① 모든 라우터에 로그인한다 ② 라우팅 표를 내려받는다 ③ DNS 에 경로를 물어본다 ④ TTL 을 1부터 늘려 가며 보낸다
10. 포트가 127.0.0.1:3306 으로 대기 중일 때의 뜻은?
   ① 방화벽이 막고 있다 ② 접속이 끊겼다 ③ 모든 컴퓨터에서 접속할 수 있다 ④ 같은 컴퓨터에서만 접속할 수 있다

## 외부 자료

- [위키백과: 도메인 네임 시스템](https://ko.wikipedia.org/wiki/%EB%8F%84%EB%A9%94%EC%9D%B8_%EB%84%A4%EC%9E%84_%EC%8B%9C%EC%8A%A4%ED%85%9C)
- [ping 설명서](https://man7.org/linux/man-pages/man8/ping.8.html)
- [ss 설명서](https://man7.org/linux/man-pages/man8/ss.8.html)
- [netstat 설명서](https://man7.org/linux/man-pages/man8/netstat.8.html)
- [dig 설명서](https://linux.die.net/man/1/dig)
- [tcpdump 설명서](https://man7.org/linux/man-pages/man1/tcpdump.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC%20%EC%A0%90%EA%B2%80%20%EB%AA%85%EB%A0%B9)

---

정답: 1 ④ 2 ② 3 ① 4 ④ 5 ③ 6 ④ 7 ② 8 ④ 9 ④ 10 ④

1. 외부 연결은 되므로 이름을 주소로 바꾸는 단계의 문제다. /etc/resolv.conf 확인.
2. netstat -rn 은 route -n 과 비슷한 결과다.
3. LISTEN 은 기다리는 상태.
4. 예: ethtool eth0
5. Echo Request 와 Echo Reply 를 주고받는다.
6. 상대 컴퓨터까지는 도달했지만 그 포트를 여는 프로그램이 없다는 뜻이다.
7. 숫자가 작을수록 먼저 쓴다.
8. A 는 이름을 주소로 바꾼다.
9. TTL 이 0 이 된 라우터가 시간 초과 메시지를 보내온다.
10. 외부에서 받으려면 0.0.0.0 이나 실제 IP 로 열어야 한다.
