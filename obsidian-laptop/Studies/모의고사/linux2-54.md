# Day 54 · 응용 분야

![가상 머신은 OS 까지, 컨테이너는 프로그램만](img/l54.svg)

![클러스터를 목적으로 나누기](img/m54.svg)

## 클러스터

| 종류 | 목적 | 예 |
|---|---|---|
| 고계산용 (HPC) | 여러 대로 큰 계산을 나눠 처리 | 베오울프, MPI |
| 부하분산 (LB) | 접속을 여러 서버에 나눔 | LVS, HAProxy |
| 고가용성 (HA) | 한 대가 멈추면 다른 서버가 이어받음 | Heartbeat, Pacemaker |

- HA 에서 상태를 서로 확인하는 신호를 하트비트라고 한다.

## 가상화와 컨테이너

| 이름 | 내용 |
|---|---|
| 전가상화 | 게스트 OS 를 고치지 않음. CPU 지원 필요 (Intel VT-x, AMD-V) |
| 반가상화 | 게스트 OS 를 고쳐 성능을 높임 |
| KVM | 커널에 포함된 가상화 (QEMU 와 함께 사용) |
| Xen | 반가상화로 유명. Dom0 이 관리 |
| VirtualBox | 오라클의 데스크톱용 |
| Docker | 커널을 공유하는 컨테이너 |
| Kubernetes | 여러 컨테이너를 배치, 관리 |
| libvirt, virsh | 가상 머신 관리 도구 |

## 클라우드

| 종류 | 제공하는 것 | 예 |
|---|---|---|
| IaaS | 서버, 저장소 | AWS EC2, OpenStack |
| PaaS | 개발, 실행 환경 | 구글 앱 엔진 |
| SaaS | 완성된 프로그램 | 웹 메일 |

## 임베디드와 모바일, 빅데이터

| 이름 | 내용 |
|---|---|
| 안드로이드 | 리눅스 커널 기반, 구글 |
| 타이젠 | 리눅스 재단, 삼성, 인텔 |
| webOS | LG TV |
| GENIVI | 차량용 정보 시스템(IVI) 표준 모임 |
| 하둡 | HDFS(분산 저장)와 맵리듀스(분산 처리) |
| R | 통계 분석 언어 |
| NoSQL | MongoDB, Cassandra, HBase |

## 풀어서 이해하기

- 클러스터는 목적으로 가른다. 계산이면 HPC, 나누면 부하분산, 죽지 않게면 고가용성.
- 컨테이너는 호스트의 커널을 함께 쓴다. 그래서 가볍고 빨리 뜨지만 리눅스 컨테이너를 돌리려면 리눅스 커널이 필요하다.
- IaaS, PaaS, SaaS 는 내가 관리할 부분이 점점 줄어드는 순서다. 피자에 비유하면 재료만 받기, 구워 놓은 것 받기, 식당에서 먹기다.
- 하둡은 데이터를 여러 대에 나눠 저장(HDFS)하고, 계산을 데이터가 있는 곳으로 보내(맵리듀스) 처리한다.

## 클러스터 한 걸음 더

| 부하분산 알고리즘 | 방식 |
|---|---|
| 라운드 로빈 (rr) | 차례대로 |
| 가중치 라운드 로빈 (wrr) | 성능이 좋은 서버에 더 많이 |
| 최소 접속 (lc) | 접속이 가장 적은 서버로 |
| 출발지 해시 (sh) | 같은 사용자는 같은 서버로 |

| LVS 방식 | 응답 경로 |
|---|---|
| NAT | 부하분산기를 다시 거침 |
| 다이렉트 라우팅(DR) | 실제 서버가 바로 응답. 가장 빠름 |
| IP 터널링 | 멀리 떨어진 서버에도 가능 |

HA 구성은 Active-Standby(한 대는 대기)와 Active-Active(둘 다 일함)로 나눈다. 서로 죽은 줄 알고 둘 다 주인이 되는 것을 스플릿 브레인이라고 한다.

## 가상화 방식 비교

| 항목 | 전가상화 | 반가상화 | 컨테이너 |
|---|---|---|---|
| 게스트 OS | 수정 없음 | 수정함 | 없음 (커널 공유) |
| 성능 | 보통 (CPU 지원으로 개선) | 좋음 | 가장 좋음 |
| 격리 | 강함 | 강함 | 상대적으로 약함 |
| 예 | KVM, VirtualBox | Xen | Docker, Podman |

CPU 가 지원하는지는 /proc/cpuinfo 의 flags 에서 vmx(인텔)나 svm(AMD)을 찾는다.

## 도커 기본 명령

| 명령 | 뜻 |
|---|---|
| docker pull nginx | 이미지 받기 |
| docker run -d -p 8080:80 nginx | 뒤에서 실행, 포트 연결 |
| docker ps -a | 컨테이너 목록 |
| docker exec -it 이름 bash | 안으로 들어가기 |
| docker stop, rm | 정지, 삭제 |
| docker build -t app . | Dockerfile 로 이미지 만들기 |

## 임베디드와 IVI

| 이름 | 내용 |
|---|---|
| BusyBox | 여러 명령을 하나로 묶은 작은 프로그램 |
| uClinux | 메모리 관리 장치(MMU)가 없는 기기용 |
| 크로스 컴파일 | 다른 CPU 용 프로그램을 PC 에서 만들기 |
| AGL | 리눅스 재단의 자동차용 리눅스 |
| 라즈베리 파이 | ARM 기반 교육용 보드. Raspberry Pi OS |

## 빅데이터의 3V

양(Volume), 속도(Velocity), 다양성(Variety). 여기에 정확성(Veracity)과 가치(Value)를 더해 5V 라고도 한다.

## 사진으로 보기

![서버 여러 대를 묶은 클러스터](img/p-cluster.jpg)
사진: MEGWARE Computer GmbH, CC BY-SA 3.0, [위키미디어 공용](https://commons.wikimedia.org/wiki/File:MEGWARE.CLIC.jpg)

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 여러 대로 큰 계산을 나누는 클러스터
2. 한 대가 멈추면 이어받는 클러스터
3. 접속을 여러 서버에 나누는 클러스터
4. 커널에 들어 있는 가상화 기술
5. 커널을 함께 쓰는 컨테이너 도구

<details><summary>답 보기</summary>

1. `고계산용(HPC)`
2. `고가용성(HA)`
3. `부하분산(LB)`
4. `KVM`
5. `Docker`

</details>

6. 여러 컨테이너를 배치하고 관리하는 도구
7. 하둡의 분산 파일시스템
8. 하둡의 분산 처리 방식
9. 통계 분석용 언어
10. 리눅스로 부하분산을 만드는 프로젝트

<details><summary>답 보기</summary>

6. `Kubernetes`
7. `HDFS`
8. `맵리듀스`
9. `R`
10. `LVS`

</details>

## 기출 스타일 10문제

1. 한 서버가 멈추면 다른 서버가 서비스를 이어받게 하는 클러스터는?
   ① 베오울프 클러스터 ② 부하분산 클러스터 ③ 고가용성 클러스터 ④ 고계산용 클러스터
2. 리눅스 커널에 포함되어 CPU 의 가상화 기능을 쓰는 기술은?
   ① Docker ② LVS ③ Hadoop ④ KVM
3. 서버와 저장소 같은 기반 자원을 빌려주는 클라우드 서비스는?
   ① DaaS ② IaaS ③ SaaS ④ PaaS
4. 하둡에서 데이터를 나누어 저장하는 분산 파일시스템은?
   ① HDFS ② XFS ③ NFS ④ MapReduce
5. 차량용 인포테인먼트 플랫폼 표준을 만든 모임은?
   ① GENIVI ② Tizen ③ OpenStack ④ LVS
6. 접속이 가장 적은 서버로 새 요청을 보내는 부하분산 방식은?
   ① 가중치 라운드 로빈(wrr) ② 라운드 로빈(rr) ③ 최소 접속(lc) ④ 출발지 해시(sh)
7. CPU 가 가상화를 지원하는지 확인할 때 인텔에서 찾는 표시는?
   ① lm ② svm ③ sse2 ④ vmx
8. HA 클러스터에서 두 서버가 서로 죽은 줄 알고 동시에 주인이 되는 문제는?
   ① 핸드셰이크 ② 데드락 ③ 스플릿 브레인 ④ 캐스케이딩
9. 여러 명령을 하나의 작은 실행 파일로 묶어 임베디드에서 쓰는 것은?
   ① Kubernetes ② uClinux ③ OpenStack ④ BusyBox
10. 빅데이터의 3V 에 들어가지 않는 것은?
   ① 양(Volume) ② 속도(Velocity) ③ 다양성(Variety) ④ 가시성(Visibility)

## 외부 자료

- [KVM 공식 사이트](https://linux-kvm.org/page/Main_Page)
- [도커 시작하기](https://docs.docker.com/get-started/)
- [위키백과: 컴퓨터 클러스터](https://ko.wikipedia.org/wiki/%EC%BB%B4%ED%93%A8%ED%84%B0_%ED%81%B4%EB%9F%AC%EC%8A%A4%ED%84%B0)
- [위키백과: 클라우드 컴퓨팅](https://ko.wikipedia.org/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C_%EC%BB%B4%ED%93%A8%ED%8C%85)
- [위키백과: 가상화](https://ko.wikipedia.org/wiki/%EA%B0%80%EC%83%81%ED%99%94)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%9D%91%EC%9A%A9%20%EB%B6%84%EC%95%BC)

---

정답: 1 ③ 2 ④ 3 ② 4 ① 5 ① 6 ③ 7 ④ 8 ③ 9 ④ 10 ④

1. HA. 하트비트로 상대의 상태를 확인한다.
2. Docker 는 커널을 공유하는 컨테이너 방식.
3. PaaS 는 개발 환경, SaaS 는 완성된 프로그램.
4. 맵리듀스는 분산 처리 방식이다.
5. IVI 는 In-Vehicle Infotainment.
6. 라운드 로빈은 차례대로 보낸다.
7. AMD 는 svm. /proc/cpuinfo 의 flags 에 있다.
8. 하트비트 통로를 여러 개 두거나 제3의 판단 장치를 둔다.
9. uClinux 는 MMU 가 없는 기기용 커널.
10. 5V 로 넓히면 정확성과 가치를 더한다.
