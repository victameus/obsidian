# Day 29 · 셸 종류와 변수

![export 한 변수만 자식에게 전달된다](img/l29.svg)

![변수에서 일부를 잘라 내기 (a=report.txt)](img/m29.svg)

## 셸

| 셸 | 특징 |
|---|---|
| sh | 본 셸. 가장 기본 |
| csh | C 문법과 비슷. 히스토리, 별칭을 처음 도입 |
| tcsh | csh 확장 |
| ksh | 본 셸 호환에 csh 기능 추가 |
| bash | 리눅스 기본 셸 |
| zsh | 여러 셸의 장점을 모은 확장 셸 |

- 현재 로그인 셸: `echo $SHELL`, 바꾸기: `chsh -s /bin/zsh`, 사용 가능 목록: /etc/shells

## 변수

| 명령 | 뜻 |
|---|---|
| a=10 | 셸 변수 (= 앞뒤 공백 없음) |
| echo $a | 값 보기 |
| export a | 자식 프로세스에도 전달되는 환경변수로 |
| unset a | 삭제 |
| set | 셸 변수까지 모두 보기 |
| env, printenv | 환경변수만 보기 |

## 주요 환경변수

| 이름 | 내용 |
|---|---|
| PATH | 명령을 찾는 경로 |
| HOME / PWD | 홈 / 현재 디렉토리 |
| LANG | 언어 |
| PS1 / PS2 | 기본 / 이어지는 줄 프롬프트 |
| HISTSIZE | 히스토리 개수 |
| TMOUT | 입력 없을 때 자동 로그아웃까지 초 |
| UID, USER | 사용자 번호, 이름 |

## PS1 기호

| 기호 | 뜻 |
|---|---|
| \u / \h | 사용자 / 호스트명 |
| \w / \W | 전체 경로 / 마지막 디렉토리만 |
| \t / \d | 시간 / 날짜 |
| \$ | 일반 사용자 $, root # |

## 풀어서 이해하기

- 변수에 값을 넣을 때 = 양쪽에 공백을 두면 셸은 첫 단어를 명령으로 읽는다. `a = 10` 은 a 라는 명령을 찾다가 실패한다.
- 자식 프로세스는 부모의 환경변수를 복사해 받는다. 자식에서 바꿔도 부모에게는 영향이 없다.
- PATH 에는 콜론으로 나눈 디렉토리가 들어 있고 앞에서부터 찾는다. 현재 디렉토리는 보안 때문에 빠져 있어 `./a.sh` 로 실행한다.

## 변수 다루기 더 알아보기

| 표기 | 뜻 | 예 (a=report.txt) |
|---|---|---|
| ${a} | 값 | report.txt |
| ${#a} | 길이 | 10 |
| ${a%.txt} | 뒤에서 지우기 | report |
| ${a#rep} | 앞에서 지우기 | ort.txt |
| ${a/r/R} | 첫 번째만 바꾸기 | Report.txt |
| ${b:-없음} | 비었으면 대신 쓸 값 | 없음 |
| ${b:=없음} | 비었으면 넣고 쓴다 | 없음 |

## 배열과 계산

- `f=(a b c); echo ${f[0]} ${#f[@]}` 는 첫 요소와 개수.
- `echo $((7/2)) $((7%2))` 는 3 과 1. 셸 계산은 정수만 된다.
- 소수 계산은 `echo "scale=2; 7/2" | bc` 로 한다.

## 프롬프트 바꾸기

`PS1='[\u@\h \W]\$ '` 는 레드햇 기본 모양이다.

| 상황 | 보이는 모양 |
|---|---|
| kim 이 /var/log 에서 | [kim@web log]$ |
| root 가 /root 에서 | [root@web ~]# |
| \w 로 바꾸면 | [kim@web /var/log]$ |

## PATH 를 망가뜨렸을 때

`PATH=/opt` 처럼 덮어쓰면 ls 도 안 된다. `/bin/ls` 처럼 전체 경로는 되므로 `export PATH=/usr/bin:/usr/sbin:/bin:/sbin` 으로 되살린다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** export 한 b 만 자식 셸에 보인다

```
$ a=10; export b=20; bash -c 'echo "a=[$a] b=[$b]"'
a=[] b=[20]
```

**2.** = 양쪽에 공백을 두면 a 라는 명령을 찾는다

```
$ a = 10
bash: a: command not found
```

**3.** PATH 와 명령의 종류. cd 는 셸 내장이다

```
$ echo $PATH; type ls cd ll 2>&1
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
ls is /usr/bin/ls
cd is a shell builtin
bash: type: ll: not found
```

**4.** 한 번만 적용되는 변수라 다음 명령에서는 원래 값

```
$ b=99 bash -c 'echo $b'; echo $b
99
20
```

**5.** 지운 변수는 빈 값이 된다

```
$ unset b; echo "[$b]"; env | grep -c =
[]
11
```

**6.** 중괄호가 없으면 name_x 라는 다른 변수로 읽는다

```
$ name=kim; echo "$name_x|${name}_x"
|kim_x
```

**7.** 현재 셸과 쓸 수 있는 셸

```
$ echo $SHELL; cat /etc/shells | head -4
/bin/bash
/bin/sh
/bin/bash
/usr/bin/sh
/usr/bin/bash
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 변수를 환경변수로 만들기
2. 변수 지우기
3. 환경변수만 보기
4. 셸 변수까지 모두 보기
5. 로그인 셸 바꾸기

<details><summary>답 보기</summary>

1. `export a`
2. `unset a`
3. `env`
4. `set`
5. `chsh -s /bin/zsh`

</details>

6. 현재 로그인 셸 확인하기
7. PATH 에 /opt/bin 더하기
8. 5분 동안 입력이 없으면 로그아웃되게 하기

<details><summary>답 보기</summary>

6. `echo $SHELL`
7. `export PATH=$PATH:/opt/bin`
8. `export TMOUT=300`

</details>

## 기출 스타일 10문제

1. 셸 변수를 자식 프로세스도 쓰는 환경변수로 만드는 명령은?
   ① unset ② export ③ set ④ declare -r
2. 사용자의 로그인 셸을 바꾸는 명령은?
   ① chage ② newgrp ③ chfn ④ chsh
3. 30초 동안 입력이 없으면 자동 로그아웃되게 하는 환경변수는?
   ① PS2 ② TIMEOUT ③ TMOUT ④ HISTSIZE
4. 히스토리와 별칭 기능을 처음 도입했고 C 언어와 비슷한 문법을 쓰는 셸은?
   ① ksh ② dash ③ csh ④ sh
5. 명령이 여러 줄로 이어질 때 나오는 프롬프트를 정하는 변수는?
   ① PS2 ② LANG ③ PATH ④ PS1
6. a=report.txt 일 때 ${a%.txt} 의 값은?
   ① txt ② report ③ report.txt ④ .txt
7. 셸에서 echo $((7/2)) 의 결과는?
   ① 7/2 ② 3 ③ 4 ④ 3.5
8. 변수 b 가 비어 있을 때 대신 쓸 값을 주는 표기는?
   ① ${#b} ② $(b) ③ ${b#기본값} ④ ${b:-기본값}
9. 프롬프트에 현재 디렉토리의 전체 경로를 보이게 하는 기호는?
   ① \u ② \h ③ \w ④ \W
10. PATH 를 잘못 바꿔 ls 가 실행되지 않을 때 할 수 있는 방법은?
   ① alias 를 지운다 ② /bin/ls 처럼 전체 경로로 실행한다 ③ ls 를 다시 설치한다 ④ 재부팅 외에는 방법이 없다

## 외부 자료

- [위키백과: 배시 (유닉스 셸)](https://ko.wikipedia.org/wiki/%EB%B0%B0%EC%8B%9C_%28%EC%9C%A0%EB%8B%89%EC%8A%A4_%EC%85%B8%29)
- [bash 설명서](https://man7.org/linux/man-pages/man1/bash.1.html)
- [chsh 설명서](https://man7.org/linux/man-pages/man1/chsh.1.html)
- [env 설명서](https://man7.org/linux/man-pages/man1/env.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%85%B8%20%EC%A2%85%EB%A5%98%EC%99%80%20%EB%B3%80%EC%88%98)

---

정답: 1 ② 2 ④ 3 ③ 4 ③ 5 ① 6 ② 7 ② 8 ④ 9 ③ 10 ②

1. 하지 않으면 그 셸 안에서만 쓸 수 있다.
2. chfn 은 설명 정보(finger)를 바꾼다.
3. TMOUT=30 으로 지정한다.
4. 이후 tcsh, ksh, bash 가 이 기능을 이어받았다.
5. 기본값은 > 다.
6. % 는 뒤에서, # 은 앞에서 지운다.
7. 정수 나눗셈이다. 소수는 bc 를 쓴다.
8. := 는 변수에 넣기까지 한다.
9. 대문자 \W 는 마지막 디렉토리 이름만.
10. 그다음 PATH 를 다시 export 한다.
