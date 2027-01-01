# Day 47 · 방화벽과 네트워크 정리

![iptables 의 세 체인](img/l47.svg)

![방화벽은 위에서부터 처음 맞는 규칙을 적용](img/m47.svg)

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

## 풀어서 이해하기

- 규칙은 위에서 아래로 보고 처음 맞는 것에서 멈춘다. 전부 막는 규칙 아래에 허용 규칙을 더하면 소용이 없다.
- 기본 정책을 DROP 으로 바꾸기 전에 22번 허용 규칙을 먼저 넣는다. 순서를 바꾸면 원격 접속이 끊긴다.
- 내가 보낸 요청의 응답도 INPUT 으로 들어온다. 그래서 ESTABLISHED,RELATED 를 허용하는 규칙이 필요하다.
- iptables 로 넣은 규칙은 재부팅하면 사라진다. iptables-save 로 저장하거나 firewalld 를 쓴다.

## 규칙을 위에서부터 따라가기

| 번호 | 규칙 |
|---|---|
| 1 | ESTABLISHED,RELATED 허용 |
| 2 | 192.168.0.0/24 에서 22 허용 |
| 3 | tcp 80, 443 허용 |
| 4 | icmp 허용 |
| 기본 | DROP |

| 들어온 패킷 | 결과 |
|---|---|
| 192.168.0.7 이 22 로 | 2번에서 허용 |
| 1.2.3.4 가 22 로 | 맞는 규칙 없음, 차단 |
| 1.2.3.4 가 443 으로 | 3번에서 허용 |
| 내가 보낸 dnf 요청의 응답 | 1번에서 허용 |

## 테이블과 체인

| 테이블 | 쓰임 | 체인 |
|---|---|---|
| filter (기본) | 허용, 차단 | INPUT, FORWARD, OUTPUT |
| nat | 주소 바꾸기 | PREROUTING, POSTROUTING, OUTPUT |
| mangle | 패킷 값 바꾸기 | 전체 |
| raw | 추적 제외 | PREROUTING, OUTPUT |

- 공유기처럼 나가는 주소를 바꾸기: `iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE`
- 포트 전달: `iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to 192.168.0.20:80`
- 둘 다 net.ipv4.ip_forward 가 1 이어야 한다.

## firewalld 의 영역

| 영역 | 기본 태도 |
|---|---|
| drop | 말없이 버림 |
| public | 기본값. 고른 것만 허용 |
| home, internal | 조금 더 너그러움 |
| trusted | 모두 허용 |

`firewall-cmd --zone=public --add-rich-rule='rule family=ipv4 source address=192.168.0.0/24 service name=ssh accept' --permanent` 처럼 출발지까지 조건을 걸 수 있다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 응답 패킷과 ssh 를 먼저 허용한 뒤 기본 정책을 DROP 으로 바꾼다

```
$ iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT; iptables -A INPUT -p tcp --dport 22 -j ACCEPT; iptables -P INPUT DROP
```

**2.** 번호와 함께 확인한다. 기본 정책이 DROP 이다

```
$ iptables -L INPUT -n --line-numbers
Chain INPUT (policy DROP)
num  target     prot opt source               destination
1    ACCEPT     all  --  0.0.0.0/0            0.0.0.0/0            state RELATED,ESTABLISHED
2    ACCEPT     tcp  --  0.0.0.0/0            0.0.0.0/0            tcp dpt:22
```

**3.** 80 을 더하고 특정 IP 를 맨 앞에서 막는다

```
$ iptables -A INPUT -p tcp --dport 80 -j ACCEPT; iptables -I INPUT 1 -s 192.168.0.9 -j DROP; iptables -L INPUT -n --line-numbers | awk '{print $1, $2, $3, $5, $NF}'
Chain INPUT (policy  DROP)
num target prot source destination
1 DROP all 192.168.0.9 0.0.0.0/0
2 ACCEPT all 0.0.0.0/0 RELATED,ESTABLISHED
3 ACCEPT tcp 0.0.0.0/0 dpt:22
4 ACCEPT tcp 0.0.0.0/0 dpt:80
```

**4.** 1번 규칙을 지우고 명령 형태로 본다

```
$ iptables -D INPUT 1; iptables -S INPUT
-P INPUT DROP
-A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
-A INPUT -p tcp -m tcp --dport 22 -j ACCEPT
-A INPUT -p tcp -m tcp --dport 80 -j ACCEPT
```

**5.** 모두 비우고 기본 정책을 되돌린다

```
$ iptables -F INPUT; iptables -P INPUT ACCEPT; iptables -S INPUT
-P INPUT ACCEPT
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 규칙 목록을 번호와 함께 보기
2. 22번 포트 들어오기 허용하기
3. 192.168.0.9 를 맨 앞에서 막기
4. 들어오는 패킷 기본 정책을 차단으로
5. INPUT 의 1번 규칙 지우기

<details><summary>답 보기</summary>

1. `iptables -L -n --line-numbers`
2. `iptables -A INPUT -p tcp --dport 22 -j ACCEPT`
3. `iptables -I INPUT 1 -s 192.168.0.9 -j DROP`
4. `iptables -P INPUT DROP`
5. `iptables -D INPUT 1`

</details>

6. 모든 규칙 비우기
7. firewalld 에서 http 계속 허용하기
8. firewalld 설정 적용하기
9. 우분투에서 22번 허용하기

<details><summary>답 보기</summary>

6. `iptables -F`
7. `firewall-cmd --add-service=http --permanent`
8. `firewall-cmd --reload`
9. `ufw allow 22/tcp`

</details>

## 기출 스타일 10문제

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
6. 내부 컴퓨터들이 공인 IP 하나로 인터넷을 쓰게 할 때 사용하는 iptables 테이블은?
   ① raw ② mangle ③ nat ④ filter
7. 들어온 8080 요청을 내부 서버의 80 으로 넘기는 규칙을 넣는 체인은?
   ① POSTROUTING ② OUTPUT ③ INPUT ④ PREROUTING
8. 서버가 보낸 요청의 응답을 받으려면 허용해야 하는 상태는?
   ① INVALID ② ESTABLISHED,RELATED ③ NEW ④ UNTRACKED
9. iptables 규칙을 파일로 저장하는 명령은?
   ① iptables-save ② iptables-restore ③ iptables -F ④ iptables -S
10. firewalld 에서 모든 접속을 허용하는 영역은?
   ① trusted ② block ③ drop ④ public

## 외부 자료

- [firewalld 공식 문서](https://firewalld.org/documentation/)
- [위키백과: Iptables](https://ko.wikipedia.org/wiki/Iptables)
- [iptables 설명서](https://man7.org/linux/man-pages/man8/iptables.8.html)
- [iptables-save 설명서](https://man7.org/linux/man-pages/man8/iptables-save.8.html)
- [hosts_access 설명서](https://linux.die.net/man/5/hosts_access)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EB%B0%A9%ED%99%94%EB%B2%BD%EA%B3%BC%20%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC%20%EC%A0%95%EB%A6%AC)

---

정답: 1 ③ 2 ③ 3 ② 4 ③ 5 ② 6 ③ 7 ④ 8 ② 9 ① 10 ①

1. DROP 은 알리지 않고 버린다.
2. 위에서부터 적용되므로 위치가 중요하다.
3. 적용하려면 --reload 도 실행한다.
4. 어느 쪽에도 없으면 허용된다.
5. 라우터나 공유기 역할을 할 때 쓴다.
6. POSTROUTING 체인에 MASQUERADE 를 건다.
7. 경로를 정하기 전에 목적지를 바꿔야 한다(DNAT).
8. 이미 맺은 연결과 관련된 패킷이다.
9. 불러오는 것은 iptables-restore.
10. drop 은 모두 버린다.
