# Day 10 · 암호, 그룹, 접속자 명령

## passwd 와 chage

| 명령 | 뜻 |
|---|---|
| passwd -l kim / -u kim | 잠금 / 해제 |
| passwd -d kim | 암호 삭제 |
| passwd -e kim | 다음 로그인 때 변경하게 함 |
| passwd -S kim | 상태 보기 |
| chage -l kim | 암호 기간 정보 보기 |
| chage -M 90 kim | 최대 90일 |
| chage -m 7 kim | 최소 7일 |
| chage -W 7 kim | 만료 7일 전 경고 |
| chage -E 2027-12-31 kim | 계정 만료일 |
| chage -d 0 kim | 다음 로그인 때 암호 변경 |

## 그룹

| 명령 | 뜻 |
|---|---|
| groupadd -g 2000 dev | GID 지정해 생성 |
| groupmod -n new old | 그룹 이름 변경 |
| groupdel dev | 삭제 (누군가의 기본 그룹이면 불가) |
| gpasswd -a kim dev / -d | 구성원 추가 / 제거 |
| newgrp dev | 현재 세션의 기본 그룹 변경 |
| groups kim | 속한 그룹 보기 |

## 접속자와 권한 전환

| 명령 | 뜻 |
|---|---|
| id | UID, GID, 그룹 |
| who / w | 접속자 / 접속자와 하는 일, 부하 |
| whoami | 현재 유효 사용자 |
| last | 접속 기록 |
| su - kim | kim 의 환경까지 불러와 전환 |
| su kim | 환경은 그대로 |
| sudo | 설정 파일 /etc/sudoers, 편집은 visudo |

## 기출 스타일 5문제

1. 사용자가 다음 로그인할 때 반드시 암호를 바꾸게 하는 명령은?
   ① chage -l kim ② chage -M 0 -l kim ③ passwd -l kim ④ chage -d 0 kim
2. 접속한 사용자와 그들이 실행 중인 명령, 시스템 부하까지 보여 주는 명령은?
   ① last ② id ③ who ④ w
3. su - kim 과 su kim 의 차이는?
   ① 차이가 없다 ② - 를 붙이면 root 만 쓸 수 있다 ③ - 를 붙이면 kim 의 로그인 환경을 새로 불러온다 ④ - 를 붙이면 암호를 묻지 않는다
4. /etc/sudoers 를 안전하게 편집하는 명령은?
   ① visudo ② vigr ③ sudoedit -l ④ vipw
5. 암호 최대 사용 기간을 90일로 정하는 명령은?
   ① chage -I 90 kim ② chage -m 90 kim ③ chage -W 90 kim ④ chage -M 90 kim

---

정답: 1 ④ 2 ④ 3 ③ 4 ① 5 ④

1. 마지막 변경일을 0 으로 만든다. passwd -e 도 같은 효과.
2. who 는 접속자 목록만 보여 준다.
3. - 가 없으면 이전 사용자의 환경변수가 많이 남는다.
4. 저장할 때 문법을 검사한다. vipw 는 passwd, vigr 는 group 파일용.
5. 대문자 M 은 최대, 소문자 m 은 최소.
