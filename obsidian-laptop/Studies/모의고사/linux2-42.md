# Day 42 · 프로토콜과 포트 번호

![TCP 3-way handshake](img/l42.svg)

![TCP 연결을 끝내는 네 단계](img/m42.svg)

## 포트

| 포트 | 서비스 | 전송 |
|---|---|---|
| 20, 21 | FTP 데이터, 제어 | TCP |
| 22 | SSH, SCP, SFTP | TCP |
| 23 | Telnet | TCP |
| 25 | SMTP | TCP |
| 53 | DNS | UDP, TCP |
| 67, 68 | DHCP 서버, 클라이언트 | UDP |
| 69 | TFTP | UDP |
| 80 / 443 | HTTP / HTTPS | TCP |
| 110 / 995 | POP3 / POP3S | TCP |
| 143 / 993 | IMAP / IMAPS | TCP |
| 123 | NTP | UDP |
| 161, 162 | SNMP | UDP |
| 389 | LDAP | TCP |
| 445 | SMB | TCP |
| 2049 | NFS | TCP |
| 3306 | MySQL | TCP |
| 5900 | VNC | TCP |

- 포트 번호 목록 파일: /etc/services. 0~1023 은 잘 알려진 포트.

## TCP 와 UDP

| 항목 | TCP | UDP |
|---|---|---|
| 연결 | 연결형 (3-way handshake) | 비연결형 |
| 신뢰성 | 재전송, 순서 보장 | 없음 |
| 속도 | 느림 | 빠름 |
| 용도 | 웹, 메일, 파일 | DNS, 스트리밍 |

## 그 밖의 프로토콜

| 이름 | 하는 일 |
|---|---|
| ARP | IP 주소로 MAC 주소 찾기 |
| RARP | MAC 주소로 IP 주소 찾기 |
| ICMP | 오류 알림, ping |
| IGMP | 멀티캐스트 그룹 관리 |

## 풀어서 이해하기

- 포트는 한 컴퓨터 안에서 어느 프로그램으로 갈지 정하는 방 번호다. IP 는 건물 주소에 해당한다.
- TCP 는 시작할 때 3번(SYN, SYN+ACK, ACK), 끝낼 때 4번(FIN, ACK, FIN, ACK) 주고받는다.
- DNS 는 짧은 질문이라 보통 UDP 를 쓰고, 응답이 크거나 서버끼리 전체 목록을 옮길 때 TCP 를 쓴다.
- 암호화된 버전은 포트가 따로 있다. 80→443, 110→995, 143→993.

## 연결을 끝내는 4단계

| 순서 | 보내는 쪽 | 내용 | 상태 |
|---|---|---|---|
| 1 | 클라이언트 | FIN | FIN_WAIT_1 |
| 2 | 서버 | ACK | 서버 CLOSE_WAIT, 클라이언트 FIN_WAIT_2 |
| 3 | 서버 | FIN | LAST_ACK |
| 4 | 클라이언트 | ACK | TIME_WAIT 후 CLOSED |

CLOSE_WAIT 가 계속 쌓이면 프로그램이 소켓을 닫지 않는 버그다. TIME_WAIT 는 늦게 오는 패킷을 기다리는 정상 상태다.

## TCP 가 믿을 만한 이유

| 장치 | 하는 일 |
|---|---|
| 순서 번호 | 순서대로 다시 맞춤 |
| 확인 응답(ACK) | 받았다고 알림 |
| 재전송 | 응답이 없으면 다시 보냄 |
| 흐름 제어 | 받는 쪽이 감당할 만큼만 |
| 혼잡 제어 | 길이 막히면 천천히 |

## FTP 의 두 연결

| 방식 | 데이터 연결을 여는 쪽 | 특징 |
|---|---|---|
| 능동(active) | 서버의 20번이 클라이언트로 | 클라이언트 방화벽에 막히기 쉬움 |
| 수동(passive) | 클라이언트가 서버로 | 지금의 기본 |

## 포트 범위

| 범위 | 이름 |
|---|---|
| 0~1023 | 잘 알려진 포트. root 만 열 수 있음 |
| 1024~49151 | 등록된 포트 |
| 49152~65535 | 임시 포트. 클라이언트가 쓰고 버림 |

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 주요 TCP 서비스의 포트

```
$ grep -E '^(ssh|telnet|smtp|domain|http|pop3|imap|https) .*tcp' /etc/services | awk '{print $1, $2}'
ssh 22/tcp
telnet 23/tcp
smtp 25/tcp
domain 53/tcp
http 80/tcp
pop3 110/tcp
imap 143/tcp
https 443/tcp
```

**2.** 주요 UDP 서비스의 포트

```
$ grep -E '^(bootps|tftp|ntp|snmp) .*udp' /etc/services | awk '{print $1, $2}'
bootps 67/udp
tftp 69/udp
ntp 123/udp
snmp 161/udp
```

**3.** 프로토콜 번호. TCP 6, UDP 17, ICMP 1

```
$ grep -E '^(icmp|tcp|udp|igmp)\s' /etc/protocols | awk '{print $1, $2}'
icmp 1
igmp 2
tcp 6
udp 17
```

**4.** 8080 을 열고 대기 상태를 확인한다

```
$ (sleep 30 | nc -l 8080 > /dev/null) & sleep 0.3; ss -tln | grep 8080
LISTEN 0      10           0.0.0.0:8080      0.0.0.0:*
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. SSH 포트
2. Telnet 포트
3. SMTP 포트
4. DNS 포트
5. HTTP 포트

<details><summary>답 보기</summary>

1. `22`
2. `23`
3. `25`
4. `53`
5. `80`

</details>

6. HTTPS 포트
7. POP3 포트
8. IMAP 포트
9. NTP 포트
10. FTP 제어 포트

<details><summary>답 보기</summary>

6. `443`
7. `110`
8. `143`
9. `123`
10. `21`

</details>

11. MySQL 포트
12. IMAPS 포트

<details><summary>답 보기</summary>

11. `3306`
12. `993`

</details>

## 기출 스타일 10문제

1. 메일 서버끼리 메일을 보낼 때 쓰는 프로토콜과 포트는?
   ① SNMP 161 ② SMTP 25 ③ IMAP 143 ④ POP3 110
2. IP 주소를 MAC 주소로 바꿔 주는 프로토콜은?
   ① DNS ② ARP ③ ICMP ④ RARP
3. 서비스 이름과 포트 번호가 정리된 파일은?
   ① /etc/ports ② /etc/hosts ③ /etc/services ④ /etc/protocols
4. UDP 의 특징으로 옳은 것은?
   ① 순서대로 도착하도록 재정렬한다 ② 연결 과정 없이 보내 빠르지만 도착을 보장하지 않는다 ③ 잃어버린 데이터를 다시 보낸다 ④ 3-way handshake 로 연결한다
5. 메일을 서버에 남겨 두고 여러 기기에서 보기에 알맞은 프로토콜은?
   ① SMTP ② POP3 ③ IMAP ④ TFTP
6. 프로그램이 소켓을 닫지 않을 때 서버에 쌓이는 상태는?
   ① SYN_SENT ② CLOSE_WAIT ③ LISTEN ④ TIME_WAIT
7. 클라이언트 방화벽 때문에 능동 FTP 가 안 될 때 쓰는 방식은?
   ① 익명 모드 ② 아스키 모드 ③ 수동(passive) 모드 ④ 바이너리 모드
8. 일반 사용자가 서버 프로그램을 띄울 때 쓸 수 없는 포트는?
   ① 80 ② 5000 ③ 8080 ④ 3000
9. TCP 의 프로토콜 번호는?
   ① 17 ② 2 ③ 1 ④ 6
10. 받는 쪽이 처리할 수 있는 만큼만 보내도록 조절하는 TCP 기능은?
   ① 오류 제어 ② 순서 제어 ③ 혼잡 제어 ④ 흐름 제어

## 외부 자료

- [IANA 공식 포트 목록](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [위키백과: 전송 제어 프로토콜](https://ko.wikipedia.org/wiki/%EC%A0%84%EC%86%A1_%EC%A0%9C%EC%96%B4_%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C)
- [위키백과: 사용자 데이터그램 프로토콜](https://ko.wikipedia.org/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90_%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B7%B8%EB%9E%A8_%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C%EA%B3%BC%20%ED%8F%AC%ED%8A%B8%20%EB%B2%88%ED%98%B8)

---

정답: 1 ② 2 ② 3 ③ 4 ② 5 ③ 6 ② 7 ③ 8 ① 9 ④ 10 ④

1. POP3 와 IMAP 은 받은 메일을 읽을 때 쓴다.
2. RARP 는 그 반대.
3. /etc/protocols 는 프로토콜 번호 목록.
4. 나머지는 모두 TCP 의 특징이다.
5. POP3 는 기본적으로 내려받고 서버에서 지운다.
6. TIME_WAIT 는 정상적으로 끝난 뒤의 대기다.
7. 데이터 연결도 클라이언트가 먼저 연다.
8. 1024 아래는 root 권한이 필요하다.
9. UDP 17, ICMP 1, IGMP 2.
10. 혼잡 제어는 네트워크 전체의 막힘에 대응한다.
