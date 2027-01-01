# Day 30 · 셸 설정 파일, alias, history

## 설정 파일

| 파일 | 적용 | 시점 |
|---|---|---|
| /etc/profile | 모든 사용자 | 로그인 |
| /etc/bashrc | 모든 사용자 | 새 셸마다 |
| ~/.bash_profile | 개인 | 로그인 |
| ~/.bashrc | 개인 | 새 셸마다 |
| ~/.bash_logout | 개인 | 로그아웃 |
| ~/.bash_history | 개인 | 명령 기록 저장 |

- 환경변수는 profile 쪽, 별칭과 함수는 bashrc 쪽에 둔다.
- 우분투는 /etc/bash.bashrc 와 ~/.profile 을 쓴다.
- 고친 뒤 바로 적용: `source ~/.bashrc` 또는 `. ~/.bashrc`

## alias

| 명령 | 뜻 |
|---|---|
| alias | 목록 |
| alias ll='ls -l' | 만들기 |
| unalias ll | 지우기 |
| \rm | 별칭을 무시하고 원래 명령 실행 |

## history

| 입력 | 뜻 |
|---|---|
| history 10 | 최근 10개 |
| !! | 바로 전 명령 |
| !25 | 25번 명령 |
| !-3 | 3번째 전 명령 |
| !ls | ls 로 시작하는 가장 최근 명령 |
| !?txt | txt 가 들어 있는 최근 명령 |
| ^a^b | 직전 명령에서 a 를 b 로 바꿔 실행 |
| history -c | 지우기 |
| Ctrl+R | 검색 |

## 기출 스타일 5문제

1. ~/.bashrc 를 고친 뒤 다시 로그인하지 않고 적용하는 명령은?
   ① source ~/.bashrc ② exec ~/.bashrc ③ export ~/.bashrc ④ bash -n ~/.bashrc
2. 히스토리에서 바로 전 명령을 다시 실행하는 것은?
   ① !! ② !1 ③ $$ ④ !?
3. 직전 명령의 오타 cta 를 cat 으로 고쳐 실행하는 것은?
   ① %cta%cat ② !cta!cat ③ /cta/cat ④ ^cta^cat
4. 로그아웃한 뒤에도 명령 기록이 저장되는 bash 의 기본 파일은?
   ① ~/.bash_history ② ~/.profile ③ ~/.bash_logout ④ /var/log/history
5. 등록된 별칭 ll 을 해제하는 명령은?
   ① alias -d ll ② unset ll ③ unalias ll ④ rm ll

---

정답: 1 ① 2 ① 3 ④ 4 ① 5 ③

1. 점 명령(. ~/.bashrc)과 같다.
2. !1 은 1번 명령, $$ 는 현재 셸의 PID.
3. 직전 명령에서 처음 나온 문자열 하나를 바꾼다.
4. 저장 개수는 HISTFILESIZE 로 정한다.
5. unset 은 변수나 함수를 지운다.
