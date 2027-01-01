# Day 47 · 방화벽과 네트워크 정리

## iptables

`iptables -A INPUT -p tcp --dport 22 -j ACCEPT`

| 옵션 | 뜻 |
|---|---|
| -A / -I / -D | 맨 뒤에 추가 / 맨 앞에 삽입 / 삭제 |
| -L / -F | 목록 / 모두 삭제 |
| -P INPUT DROP | 기본 정책 |
| -p / --dport | 프로토콜 / 목적지 포트 |
| -s / -d | 출발지 / 목적지 주소 |
| -j | 처리: ACCEPT, DROP, REJECT, LOG |

| 체인 | 대상 |
|---|---|
| INPUT | 들어오는 패킷 |
| OUTPUT | 나가는 패킷 |
| FORWARD | 지나가는 패킷 |

- DROP 은 말없이 버리고, REJECT 는 거절을 알린다. 규칙은 위에서부터 차례로 본다.

## firewalld

| 명령 | 뜻 |
|---|---|
| firewall-cmd --list-all | 보기 |
| --add-service=http --permanent | 서비스 허용 (계속) |
| --add-port=8080/tcp --permanent | 포트 허용 |
| --reload | 적용 |

- 우분투의 간단 방화벽은 ufw: `ufw allow 22/tcp`, `ufw enable`

## 그 밖의 접근 제어

- TCP Wrapper: /etc/hosts.allow 를 먼저, 그 다음 /etc/hosts.deny 를 본다.

## 네트워크 헷갈리는 짝

| 짝 | 구분 |
|---|---|
| hosts / resolv.conf | 이름 직접 지정 / DNS 서버 |
| POP3 / IMAP | 내려받기 / 서버에 보관 |
| ssh -p / scp -P | 소문자 / 대문자 |
| exports / smb.conf | NFS / Samba |

## 기출 스타일 5문제

1. 패킷을 버리면서 상대에게 거절을 알리는 iptables 처리는?
   ① DROP ② LOG ③ REJECT ④ ACCEPT
2. iptables 에서 규칙을 맨 앞에 넣는 옵션은?
   ① -L ② -P ③ -I ④ -A
3. firewalld 에서 추가한 규칙이 재부팅 후에도 남게 하는 옵션은?
   ① --reload ② --permanent ③ --list-all ④ --always
4. hosts.allow 와 hosts.deny 에 대한 설명으로 옳은 것은?
   ① 둘 다 있으면 무조건 차단한다 ② 둘 다 없으면 차단한다 ③ allow 를 먼저 보고, 맞으면 허용한다 ④ deny 를 먼저 본다
5. 이 서버를 거쳐 다른 곳으로 가는 패킷에 적용되는 iptables 체인은?
   ① OUTPUT ② FORWARD ③ DROP ④ INPUT

---

정답: 1 ③ 2 ③ 3 ② 4 ③ 5 ②

1. DROP 은 알리지 않고 버린다.
2. 위에서부터 적용되므로 위치가 중요하다.
3. 적용하려면 --reload 도 실행한다.
4. 어느 쪽에도 없으면 허용된다.
5. 라우터나 공유기 역할을 할 때 쓴다.
