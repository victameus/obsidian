# Day 8 · 계정 만들기와 지우기

## useradd

| 옵션 | 뜻 |
|---|---|
| -u 1500 | UID 지정 |
| -g dev | 기본 그룹 |
| -G wheel,dev | 보조 그룹 |
| -d /data/kim | 홈 디렉토리 경로 |
| -m / -M | 홈 만들기 / 만들지 않기 |
| -s /bin/bash | 로그인 셸 |
| -c "설명" | 설명 |
| -e 2027-12-31 | 계정 만료일 |
| -f 7 | 암호 만료 후 7일 뒤 잠금 |
| -D | 기본값 보기, 바꾸기 |

## usermod

| 옵션 | 뜻 |
|---|---|
| -l new old | 로그인 이름 변경 |
| -d 경로 -m | 홈 변경하고 내용도 이동 |
| -aG wheel | 보조 그룹 추가 |
| -L / -U | 잠금 / 해제 |
| -s | 셸 변경 |
| -e | 만료일 변경 |

## userdel

- `userdel kim` : 계정만 삭제, 홈은 남는다.
- `userdel -r kim` : 홈 디렉토리와 메일까지 삭제.

## 기출 스타일 5문제

1. 계정과 함께 홈 디렉토리와 메일함까지 지우는 명령은?
   ① userdel kim ② userdel -r kim ③ usermod -d kim ④ userdel -f home kim
2. 로그인 이름을 kim 에서 lee 로 바꾸는 명령은?
   ① usermod -n lee kim ② useradd -l lee kim ③ usermod -l kim lee ④ usermod -l lee kim
3. useradd 의 기본 설정값을 보는 명령은?
   ① useradd -D ② useradd -d ③ useradd -g ④ useradd -l
4. 홈 디렉토리 경로를 바꾸면서 기존 파일도 옮기는 usermod 옵션은?
   ① -h 새경로 ② -m 새경로 -s ③ -d 새경로 ④ -d 새경로 -m
5. 2027년 12월 31일에 만료되는 계정을 만드는 명령은?
   ① useradd -u 2027-12-31 kim ② useradd -d 2027-12-31 kim ③ useradd -e 2027-12-31 kim ④ useradd -f 2027-12-31 kim

---

정답: 1 ② 2 ④ 3 ① 4 ④ 5 ③

1. 옵션이 없으면 홈 디렉토리가 남는다.
2. 새 이름이 먼저, 기존 이름이 나중이다.
3. /etc/default/useradd 내용을 보여 준다. 소문자 -d 는 홈 경로 지정.
4. -d 만 쓰면 경로만 바뀌고 파일은 그대로다.
5. -e 는 expire, -f 는 암호 만료 뒤 유예 일수.
