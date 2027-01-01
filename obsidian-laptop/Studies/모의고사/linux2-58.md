# Day 58 · 회독 4. 셸과 에디터

![치환 명령의 구조 (현재 줄부터 끝까지)](img/l33.svg)

![리다이렉션은 왼쪽부터 처리된다](img/m31.svg)

## 오늘 할 일

- 무료 CBT 1회분, vi 키는 직접 쳐 보기.

## 빈출 정리

| 묻는 것 | 답 |
|---|---|
| 환경변수로 내보내기 | export |
| 설정 다시 적용 | source |
| 셸 바꾸기 | chsh -s |
| 에러만 버리기 | 2>/dev/null |
| 직전 명령 | !! |
| vi 저장 종료 | :wq, :x, ZZ |
| vi 전체 치환 | :%s/a/b/g |
| vi 줄 번호 | :set nu |
| 첫 줄 / 끝 줄 | gg / G |
| 빈 줄 찾기 | grep '^$' |

## 셸 스크립트 기초

| 표기 | 뜻 |
|---|---|
| #!/bin/bash | 첫 줄. 실행할 셸 지정 |
| chmod +x a.sh | 실행 권한 |
| bash a.sh / ./a.sh | 실행 |
| [ -f 파일 ] | 일반 파일이 있으면 참 |
| [ -d 경로 ] | 디렉토리면 참 |
| [ $a -eq 5 ] | 숫자가 같으면 참 (-ne, -gt, -lt) |
| if, then, elif, else, fi | 조건 |
| for i in 1 2 3; do, done | 반복 |
| case, esac | 여러 갈래 선택 |

## 스크립트 읽기 연습

```
#!/bin/bash
dir=${1:-/var/log}
limit=100
for f in "$dir"/*.log; do
  [ -f "$f" ] || continue
  size=$(du -m "$f" | cut -f1)
  if [ "$size" -ge "$limit" ]; then
    gzip "$f" && echo "$f 압축"
  fi
done
```

| 줄 | 뜻 |
|---|---|
| ${1:-/var/log} | 첫 인자가 없으면 /var/log |
| "$dir"/*.log | 그 안의 log 파일마다 |
| [ -f ] 다음의 세로줄 두 개 | 일반 파일이 아니면 다음으로 |
| $(...) | 명령의 결과를 값으로 |
| -ge | 크거나 같으면 |

## 비교 연산자

| 숫자 | 뜻 | 글자 | 뜻 |
|---|---|---|---|
| -eq | 같다 | = | 같다 |
| -ne | 다르다 | != | 다르다 |
| -gt / -ge | 크다 / 크거나 같다 | -z | 비어 있다 |
| -lt / -le | 작다 / 작거나 같다 | -n | 비어 있지 않다 |

## 디버깅

- `bash -n a.sh` 는 실행하지 않고 문법만 본다.
- `bash -x a.sh` 는 실행하는 줄을 하나씩 보여 준다.
- `set -e` 는 오류가 나면 바로 멈추고, `set -u` 는 없는 변수를 쓰면 멈춘다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 인자마다 종류를 판단하는 스크립트

```
$ printf '#!/bin/bash\nfor f in "$@"; do\n  if [ -d "$f" ]; then echo "$f: 디렉토리"\n  elif [ -f "$f" ]; then echo "$f: 파일"\n  else echo "$f: 없음"; fi\ndone\necho "인자 $#개"\n' > c.sh; chmod +x c.sh; ./c.sh /etc /etc/hosts /none
/etc: 디렉토리
/etc/hosts: 파일
/none: 없음
인자 3개
```

**2.** 1부터 10까지 더하기

```
$ s=0; for i in {1..10}; do s=$((s+i)); done; echo $s
55
```

**3.** 조건이 맞는 동안 반복

```
$ n=5; while [ $n -gt 2 ]; do echo -n "$n "; n=$((n-1)); done; echo
5 4 3
```

**4.** 이름의 모양에 따라 갈라진다

```
$ case "a.tgz" in *.tar) echo tar;; *.tgz|*.tar.gz) echo gzip 묶음;; *) echo 모름;; esac
gzip 묶음
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 일반 파일이 있는지 검사하기
2. 디렉토리인지 검사하기
3. 빈 문자열인지 검사하기
4. 숫자가 같은지 검사하기
5. 숫자가 더 큰지 검사하기

<details><summary>답 보기</summary>

1. `[ -f a ]`
2. `[ -d a ]`
3. `[ -z "$a" ]`
4. `[ "$a" -eq 5 ]`
5. `[ "$a" -gt 5 ]`

</details>

6. 인자의 개수를 담은 변수
7. 직전 명령의 종료 값
8. 현재 셸의 PID
9. 스크립트 이름을 담은 변수

<details><summary>답 보기</summary>

6. `$#`
7. `$?`
8. `$$`
9. `$0`

</details>

## 기출 스타일 8문제

1. 셸 스크립트에서 디렉토리가 있는지 검사하는 조건은?
   ① [ -f /data ] ② [ -d /data ] ③ [ -z /data ] ④ [ -eq /data ]
2. 스크립트 첫 줄의 #!/bin/bash 가 하는 일은?
   ① 설명을 적는 주석일 뿐이다 ② 변수를 초기화한다 ③ root 권한을 준다 ④ 이 스크립트를 실행할 셸을 지정한다
3. if 문을 끝내는 키워드는?
   ① fi ② done ③ end ④ esac
4. PATH 에 /opt/bin 을 추가하는 올바른 방법은?
   ① export PATH=/opt/bin ② PATH += /opt/bin ③ export PATH=$PATH:/opt/bin ④ set PATH /opt/bin
5. vi 에서 아래로 검색한 뒤 반대 방향으로 다음 결과를 찾는 키는?
   ① ? ② n ③ * ④ N
6. 스크립트를 실행하며 각 줄을 화면에 보여 주는 방법은?
   ① bash -l a.sh ② bash -c a.sh ③ bash -n a.sh ④ bash -x a.sh
7. 첫 번째 인자가 없을 때 /var/log 를 대신 쓰는 표기는?
   ① $(1:/var/log) ② $1/var/log ③ ${1:-/var/log} ④ ${/var/log:1}
8. 두 문자열이 같은지 검사하는 올바른 조건은?
   ① [ "$a" = "b" ] ② [ "$a" -eq "b" ] ③ [ $a == ] ④ ["$a"="b"]

## 외부 자료

- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%85%B8%EA%B3%BC%20%EC%97%90%EB%94%94%ED%84%B0)

---

정답: 1 ② 2 ④ 3 ① 4 ③ 5 ④ 6 ④ 7 ③ 8 ①

1. -f 는 일반 파일, -z 는 빈 문자열.
2. # 으로 시작하지만 첫 줄의 #! 는 특별하게 처리된다.
3. for 와 while 은 done, case 는 esac.
4. 기존 값을 빼면 ls 같은 기본 명령을 찾지 못한다.
5. 소문자 n 은 같은 방향.
6. -n 은 문법만 검사한다.
7. 기본값을 주는 매개변수 확장이다.
8. -eq 는 숫자용이고, 대괄호 안쪽에는 공백이 있어야 한다.
