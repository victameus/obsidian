# Day 42 · 프로토콜과 포트 번호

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

## 기출 스타일 5문제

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

---

정답: 1 ② 2 ② 3 ③ 4 ② 5 ③

1. POP3 와 IMAP 은 받은 메일을 읽을 때 쓴다.
2. RARP 는 그 반대.
3. /etc/protocols 는 프로토콜 번호 목록.
4. 나머지는 모두 TCP 의 특징이다.
5. POP3 는 기본적으로 내려받고 서버에서 지운다.
