# Day 30 · 셸 설정 파일, alias, history

![bash 가 설정 파일을 읽는 순서 (레드햇 계열)](img/l30.svg)

![느낌표 확장 (직전: cp /etc/hosts /tmp/h)](img/m30.svg)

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

## 풀어서 이해하기

- 로그인할 때 한 번만 필요한 것(환경변수)은 profile, 새 창마다 필요한 것(별칭, 함수)은 bashrc 에 둔다.
- 별칭은 자식 셸에 전달되지 않는다. 그래서 새 셸마다 읽히는 bashrc 에 적는다.
- source 는 지금 셸에서 파일을 실행하고, `bash 파일` 은 자식 셸에서 실행한다. 설정을 적용하려면 source 를 써야 한다.
- 히스토리에는 명령에 적은 암호도 남는다. 줄 앞에 공백을 두면 기록하지 않는 설정(HISTCONTROL=ignorespace)이 있다.

## 어디에 적어야 할까

| 하고 싶은 것 | 파일 |
|---|---|
| 모든 사용자의 JAVA_HOME | /etc/profile.d/java.sh |
| 모든 사용자의 ll 별칭 | /etc/bashrc |
| 내 PATH 에 ~/bin 추가 | ~/.bash_profile |
| 내 별칭과 함수 | ~/.bashrc |
| 새 계정에 기본으로 넣을 설정 | /etc/skel/.bashrc |
| 로그아웃할 때 임시 파일 삭제 | ~/.bash_logout |

/etc/profile 을 직접 고치기보다 /etc/profile.d 에 파일을 추가하는 편이 좋다. 패키지를 업데이트해도 사라지지 않는다.

## 히스토리 관련 변수

| 변수 | 뜻 |
|---|---|
| HISTSIZE | 메모리에 두는 개수 |
| HISTFILESIZE | 파일에 저장하는 개수 |
| HISTFILE | 저장 파일 경로 |
| HISTTIMEFORMAT | 시간 표시 형식 ("%F %T ") |
| HISTCONTROL | ignorespace(공백으로 시작), ignoredups(연속 중복) 제외 |

## 느낌표 확장 모음

직전에 `cp /etc/hosts /tmp/h` 를 실행했다면:

| 입력 | 바뀌는 것 |
|---|---|
| !! | cp /etc/hosts /tmp/h |
| !$ | /tmp/h (마지막 인자) |
| !* | /etc/hosts /tmp/h (모든 인자) |
| !cp:1 | /etc/hosts |
| ^hosts^passwd | cp /etc/passwd /tmp/h |

sudo 를 빠뜨렸을 때 `sudo !!` 가 가장 많이 쓰인다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 로그인 셸이 bashrc 를 불러오는 부분

```
$ cat ~/.bash_profile | grep -v '^#' | head -5

if [ -f ~/.bashrc ]; then
        . ~/.bashrc
fi
```

**2.** bash 로 실행하면 자식에서만, source 는 지금 셸에 적용된다

```
$ echo 'X=from_file' > s.sh; bash s.sh; echo "[$X]"; source s.sh; echo "[$X]"
[]
[from_file]
```

**3.** 별칭을 만들고 지운다

```
$ shopt -s expand_aliases; alias ll='ls -l'; alias; unalias ll; alias | wc -l
alias ll='ls -l'
0
```

**4.** 로그인 셸 여부를 직접 확인한다

```
$ bash -lc 'echo 로그인 셸: $(shopt login_shell)'; bash -c 'echo 일반 셸: $(shopt login_shell)'
로그인 셸: login_shell on
일반 셸: login_shell off
```

**5.** 히스토리 목록과 느낌표 확장

```
$ bash -ic 'history -s "ls /etc"; history -s "cat a"; history 3; history -p "!-2" "!ls"' 2>/dev/null
    1  ls /etc
    2  cat a
ls /etc
ls /etc
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 모든 사용자가 로그인할 때 읽는 파일
2. 개인이 새 셸을 열 때마다 읽는 파일
3. 개인이 로그인할 때 읽는 파일
4. 로그아웃할 때 실행되는 파일
5. 지난 명령이 저장되는 파일

<details><summary>답 보기</summary>

1. `/etc/profile`
2. `~/.bashrc`
3. `~/.bash_profile`
4. `~/.bash_logout`
5. `~/.bash_history`

</details>

6. 모든 사용자의 별칭과 함수를 두는 파일 (레드햇)
7. 새 계정의 홈에 복사될 설정 파일을 두는 곳

<details><summary>답 보기</summary>

6. `/etc/bashrc`
7. `/etc/skel`

</details>

## 기출 스타일 10문제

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
6. 직전 명령의 마지막 인자를 뜻하는 것은?
   ① !$ ② !! ③ !* ④ !^
7. 히스토리에 실행 시각을 함께 표시하게 하는 변수는?
   ① HISTFILE ② HISTSIZE ③ HISTCONTROL ④ HISTTIMEFORMAT
8. 모든 사용자에게 적용할 환경변수를 추가하는 가장 좋은 방법은?
   ① /etc/profile.d 에 sh 파일을 만든다 ② 각 사용자의 .bashrc 를 고친다 ③ /etc/skel 에 적는다 ④ /etc/shells 에 적는다
9. 공백으로 시작하는 명령을 히스토리에 남기지 않게 하는 설정은?
   ① HISTCONTROL=ignoredups ② HISTCONTROL=ignorespace ③ HISTFILE=/dev/null ④ HISTSIZE=0
10. 스크립트를 bash a.sh 로 실행했을 때 그 안에서 바꾼 변수는?
   ① 현재 셸에 그대로 남는다 ② 모든 사용자에게 적용된다 ③ 현재 셸에 남지 않는다 ④ 부팅 후에도 남는다

## 외부 자료

- [bash 설정 파일 (Arch Wiki)](https://wiki.archlinux.org/title/Bash)
- [bash 설명서](https://man7.org/linux/man-pages/man1/bash.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%85%B8%20%EC%84%A4%EC%A0%95%20%ED%8C%8C%EC%9D%BC%2C%20alias%2C%20history)

---

정답: 1 ① 2 ① 3 ④ 4 ① 5 ③ 6 ① 7 ④ 8 ① 9 ② 10 ③

1. 점 명령(. ~/.bashrc)과 같다.
2. !1 은 1번 명령, $$ 는 현재 셸의 PID.
3. 직전 명령에서 처음 나온 문자열 하나를 바꾼다.
4. 저장 개수는 HISTFILESIZE 로 정한다.
5. unset 은 변수나 함수를 지운다.
6. !^ 는 첫 번째 인자, !* 는 모든 인자.
7. "%F %T " 같은 형식을 넣는다.
8. skel 은 새로 만드는 계정에만 적용된다.
9. 암호가 들어간 명령을 숨길 때 쓴다.
10. 현재 셸에 적용하려면 source 를 쓴다.
