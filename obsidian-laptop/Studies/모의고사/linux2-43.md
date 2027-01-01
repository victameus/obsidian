# Day 43 · IP 설정 명령과 파일

![이름을 주소로 바꾸는 순서](img/l43.svg)

![패킷을 어디로 보낼지 정하는 순서](img/m43.svg)

## ip 와 예전 명령

| 하는 일 | ip | 예전 명령 |
|---|---|---|
| 주소 보기 | ip addr | ifconfig |
| 주소 추가 | ip addr add 192.168.0.10/24 dev eth0 | ifconfig eth0 192.168.0.10 netmask 255.255.255.0 |
| 켜기, 끄기 | ip link set eth0 up | ifconfig eth0 up |
| 라우팅 표 | ip route | route -n, netstat -rn |
| 기본 게이트웨이 | ip route add default via 192.168.0.1 | route add default gw 192.168.0.1 |
| ARP 표 | ip neigh | arp -a |

- 명령으로 바꾼 값은 재부팅하면 사라진다.

## nmcli

| 명령 | 뜻 |
|---|---|
| nmcli dev status | 장치 상태 |
| nmcli con show | 연결 목록 |
| nmcli con mod eth0 ipv4.addresses 192.168.0.10/24 | 주소 지정 |
| nmcli con mod eth0 ipv4.method manual | 고정 IP |
| nmcli con up eth0 | 적용 |
| nmtui | 텍스트 메뉴 화면 |

## 설정 파일

| 파일 | 내용 |
|---|---|
| /etc/sysconfig/network-scripts/ifcfg-eth0 | 레드햇 계열 장치 설정 (8 이전) |
| /etc/NetworkManager/system-connections | RHEL 9 연결 설정 |
| /etc/netplan/*.yaml | 우분투 설정 |
| /etc/hosts | 이름과 IP 직접 지정 |
| /etc/resolv.conf | DNS 서버 (nameserver) |
| /etc/nsswitch.conf | 이름을 찾는 순서 (files dns) |
| /etc/hostname | 호스트명 |

| ifcfg 항목 | 뜻 |
|---|---|
| BOOTPROTO=static, dhcp | 고정, 자동 |
| ONBOOT=yes | 부팅 때 켜기 |
| IPADDR, NETMASK, GATEWAY | 주소, 마스크, 게이트웨이 |
| DNS1 | DNS 서버 |

## 풀어서 이해하기

- 통신에 필요한 값은 네 가지다. IP 주소, 서브넷 마스크, 게이트웨이, DNS. 하나라도 빠지면 어디까지 되는지가 달라진다.
- ip 명령으로 바꾼 것은 커널에만 반영된다. 계속 쓰려면 nmcli 나 설정 파일에 적어야 한다.
- /etc/resolv.conf 는 NetworkManager 가 덮어쓰는 경우가 많다. 직접 고치기보다 연결 설정에서 DNS 를 바꾼다.
- 이름이 이상한 주소로 연결되면 /etc/hosts 를 먼저 본다. DNS 보다 먼저 적용되기 때문이다.

## 라우팅 표 읽기

| 줄 | 뜻 |
|---|---|
| default via 192.168.0.1 dev eth0 | 나머지는 모두 192.168.0.1 로 |
| 192.168.0.0/24 dev eth0 src 192.168.0.10 | 같은 네트워크는 직접 |
| 10.9.0.0/16 via 192.168.0.5 | 이 대역은 192.168.0.5 로 |

여러 줄이 맞으면 **프리픽스가 가장 긴 것**(더 구체적인 것)을 고른다. 10.9.1.1 은 default 에도 맞지만 /16 이 더 구체적이다.

## nmcli 로 고정 IP 만들기

```
nmcli con mod eth0 ipv4.addresses 192.168.0.10/24
nmcli con mod eth0 ipv4.gateway 192.168.0.1
nmcli con mod eth0 ipv4.dns "1.1.1.1 8.8.8.8"
nmcli con mod eth0 ipv4.method manual
nmcli con up eth0
```

주소보다 method 를 먼저 manual 로 바꾸면 주소가 없다는 오류가 난다.

## 우분투 netplan 예

```
network:
  version: 2
  ethernets:
    eth0:
      addresses: [192.168.0.10/24]
      routes:
        - to: default
          via: 192.168.0.1
      nameservers:
        addresses: [1.1.1.1]
```

`netplan try` 는 120초 안에 확인하지 않으면 되돌려서 원격 작업 때 안전하다.

## 랜카드 이름

| 이름 | 뜻 |
|---|---|
| eth0 | 예전 방식. 순서대로 번호 |
| eno1 | 메인보드 내장 |
| ens33 | 확장 슬롯 번호 |
| enp3s0 | PCI 버스 3, 슬롯 0 |
| wlp2s0 | 무선 |
| lo | 루프백 |

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 장치마다의 상태와 주소를 짧게

```
$ ip -br addr
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0@if988       UP             172.17.0.4/16
```

**2.** 주소를 하나 더 붙인다

```
$ ip addr add 192.168.50.10/24 dev eth0; ip -4 -br addr show eth0
eth0@if988       UP             172.17.0.4/16 192.168.50.10/24
```

**3.** 기본 경로와 직접 연결된 경로

```
$ ip route
default via 172.17.0.1 dev eth0
172.17.0.0/16 dev eth0 proto kernel scope link src 172.17.0.4
192.168.50.0/24 dev eth0 proto kernel scope link src 192.168.50.10
```

**4.** 특정 대역만 다른 게이트웨이로 보낸다

```
$ ip route add 10.9.0.0/16 via 192.168.50.1; ip route | grep 10.9
10.9.0.0/16 via 192.168.50.1 dev eth0
```

**5.** 한 번에 보낼 최대 크기(MTU)를 바꾼다

```
$ ip link set eth0 mtu 1400; ip link show eth0 | head -1 | cut -c1-70
987: eth0@if988: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1400 qdisc noqu
```

**6.** files 가 먼저라서 hosts 에 적은 이름이 바로 적용된다

```
$ grep hosts: /etc/nsswitch.conf; echo '192.168.50.20 web1' >> /etc/hosts; getent hosts web1
hosts:      files dns myhostname
192.168.50.20   web1
```

**7.** 예전 명령으로 본 같은 정보

```
$ ifconfig eth0 | head -2; route -n | head -3
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1400
        inet 172.17.0.4  netmask 255.255.0.0  broadcast 172.17.255.255
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         172.17.0.1      0.0.0.0         UG    0      0        0 eth0
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 모든 장치의 주소 보기
2. 라우팅 표 보기
3. ARP 표 보기
4. eth0 켜기
5. eth0 에 주소 더하기

<details><summary>답 보기</summary>

1. `ip addr`
2. `ip route`
3. `ip neigh`
4. `ip link set eth0 up`
5. `ip addr add 192.168.0.10/24 dev eth0`

</details>

6. 기본 게이트웨이 정하기
7. 연결 목록을 명령줄로 보기
8. 고정 IP 방식으로 바꾸기
9. 바꾼 연결 설정 적용하기

<details><summary>답 보기</summary>

6. `ip route add default via 192.168.0.1`
7. `nmcli con show`
8. `nmcli con mod eth0 ipv4.method manual`
9. `nmcli con up eth0`

</details>

## 기출 스타일 10문제

1. 기본 게이트웨이를 192.168.0.1 로 추가하는 명령은?
   ① ip neigh add 192.168.0.1 ② ip link set gw 192.168.0.1 ③ ip route add default via 192.168.0.1 ④ ip addr add default 192.168.0.1
2. 이름을 찾을 때 /etc/hosts 와 DNS 중 무엇을 먼저 볼지 정하는 파일은?
   ① /etc/hostname ② /etc/services ③ /etc/nsswitch.conf ④ /etc/resolv.conf
3. ifcfg 파일에서 부팅할 때 장치를 켜게 하는 항목은?
   ① BOOTPROTO=dhcp ② ONBOOT=yes ③ DEVICE=eth0 ④ USERCTL=yes
4. ifconfig 를 대신해 네트워크 장치를 켜는 명령은?
   ① ip route up eth0 ② ip dev start eth0 ③ ip link set eth0 up ④ ip addr eth0 on
5. NetworkManager 설정을 텍스트 메뉴 화면에서 바꾸는 도구는?
   ① netstat ② nslookup ③ nmtui ④ nmcli
6. 라우팅 표에서 여러 경로가 모두 맞을 때 선택되는 것은?
   ① 가장 먼저 추가한 경로 ② default 경로 ③ 프리픽스가 가장 긴 경로 ④ 가장 위에 적힌 경로
7. 원격 서버에서 네트워크 설정을 바꿀 때 확인하지 않으면 자동으로 되돌리는 명령은?
   ① nmcli con up ② netplan apply ③ ip addr flush ④ netplan try
8. 장치 이름 enp3s0 에서 알 수 있는 것은?
   ① 무선 장치 ② PCI 버스와 슬롯 위치 ③ 세 번째로 꽂은 장치 ④ IP 주소
9. 한 번에 보낼 수 있는 패킷의 최대 크기를 뜻하는 것은?
   ① MTU ② MSS 만의 이름 ③ RTT ④ TTL
10. 레드햇 계열의 ifcfg 파일에서 자동으로 주소를 받게 하는 설정은?
   ① ONBOOT=yes ② BOOTPROTO=dhcp ③ DEFROUTE=no ④ BOOTPROTO=static

## 외부 자료

- [nmcli 예제 모음 (NetworkManager)](https://networkmanager.dev/docs/api/latest/nmcli-examples.html)
- [ip 설명서](https://man7.org/linux/man-pages/man8/ip.8.html)
- [ip-route 설명서](https://man7.org/linux/man-pages/man8/ip-route.8.html)
- [resolv.conf 설명서](https://man7.org/linux/man-pages/man5/resolv.conf.5.html)
- [nsswitch.conf 설명서](https://man7.org/linux/man-pages/man5/nsswitch.conf.5.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20IP%20%EC%84%A4%EC%A0%95%20%EB%AA%85%EB%A0%B9%EA%B3%BC%20%ED%8C%8C%EC%9D%BC)

---

정답: 1 ③ 2 ③ 3 ② 4 ③ 5 ③ 6 ③ 7 ④ 8 ② 9 ① 10 ②

1. 예전 명령은 route add default gw 192.168.0.1.
2. hosts: files dns 로 적으면 /etc/hosts 를 먼저 본다.
3. BOOTPROTO 는 주소를 받는 방식이다.
4. 장치 상태는 link, 주소는 addr 로 다룬다.
5. nmcli 는 명령줄 방식.
6. 더 구체적인 목적지를 우선한다.
7. 접속이 끊겨도 원래대로 돌아온다.
8. en 은 이더넷, wl 은 무선.
9. 이더넷의 기본값은 1500 바이트.
10. static 이나 none 은 고정 주소.
