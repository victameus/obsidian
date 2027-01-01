# Day 43 · IP 설정 명령과 파일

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

## 기출 스타일 5문제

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

---

정답: 1 ③ 2 ③ 3 ② 4 ③ 5 ③

1. 예전 명령은 route add default gw 192.168.0.1.
2. hosts: files dns 로 적으면 /etc/hosts 를 먼저 본다.
3. BOOTPROTO 는 주소를 받는 방식이다.
4. 장치 상태는 link, 주소는 addr 로 다룬다.
5. nmcli 는 명령줄 방식.
