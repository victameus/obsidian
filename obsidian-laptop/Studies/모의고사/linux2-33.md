# Day 33 · vi ex 명령과 치환

![치환 명령의 구조 (현재 줄부터 끝까지)](img/l33.svg)

![범위를 쓰는 방법](img/m33.svg)

## 저장과 종료

| 명령 | 뜻 |
|---|---|
| :w / :w 이름 | 저장 / 다른 이름으로 |
| :q / :q! | 종료 / 저장하지 않고 종료 |
| :wq, :x, ZZ | 저장하고 종료 |
| :e! | 마지막 저장 상태로 다시 열기 |
| :r 파일 | 파일 내용을 끼워 넣기 |
| :! 명령 | 셸 명령 실행 |
| :r !date | 명령 결과를 끼워 넣기 |

## 검색

| 명령 | 뜻 |
|---|---|
| /단어 | 아래로 검색 |
| ?단어 | 위로 검색 |
| n / N | 같은 방향 / 반대 방향으로 다음 |

## 치환 `:범위s/찾기/바꾸기/옵션`

| 예 | 뜻 |
|---|---|
| :s/a/b/ | 현재 줄의 첫 번째만 |
| :s/a/b/g | 현재 줄 모두 |
| :1,10s/a/b/g | 1~10번째 줄 |
| :.,$s/a/b/g | 현재 줄부터 끝까지 |
| :%s/^a/b/ | 줄 맨 앞의 a 만 |
| :%s/a/b/gc | 하나씩 확인하며 |
| :%s/\<the\>/a/g | 단어 the 만 정확히 |

## set

| 명령 | 뜻 |
|---|---|
| :set nu / nonu | 줄 번호 켜기 / 끄기 |
| :set ts=4 | 탭 너비 |
| :set ai | 자동 들여쓰기 |
| :set ic | 대소문자 구분 없이 검색 |
| :set sw=4 | 들여쓰기 너비 |

- 늘 쓰는 설정은 ~/.vimrc (vi 는 ~/.exrc) 에 적는다.
- `vi +10 file` 은 10번째 줄, `vi + file` 은 마지막 줄에서 연다. `vi -R` 은 읽기 전용, `vi -r` 은 복구.

## 풀어서 이해하기

- 범위를 안 쓰면 현재 줄, % 는 전체다. g 가 없으면 한 줄에서 처음 나온 것 하나만 바뀐다. 이 둘을 섞은 보기가 단골이다.
- 바꿀 글자에 / 가 들어 있으면 구분자를 바꾼다. `:%s#/usr#/opt#g` 처럼 쓰면 역슬래시가 필요 없다.
- :w 로 안 되면 권한 문제다. 읽기 전용이면 :w! , 다른 이름으로 저장하려면 :w 새이름.
- 파일을 열 때 스왑 파일 경고가 나오면 다른 곳에서 편집 중이거나 지난번에 비정상 종료된 것이다.

## 범위 표현 모음

| 범위 | 대상 |
|---|---|
| (없음) | 현재 줄 |
| 5 | 5번째 줄 |
| 5,10 | 5~10번째 줄 |
| .,+3 | 현재 줄부터 세 줄 더 |
| .,$ | 현재 줄부터 끝까지 |
| % | 전체 (1,$ 와 같음) |
| /start/,/end/ | 두 단어 사이 |

치환 말고도 `:5,10d` 삭제, `:5,10co20` 20번째 줄 뒤로 복사, `:5,10m0` 맨 위로 이동, `:5,10w b.txt` 다른 파일로 저장에 쓴다.

## global 명령

`:g/패턴/명령` 은 패턴이 있는 모든 줄에 명령을 실행한다.

| 명령 | 뜻 |
|---|---|
| :g/^#/d | 주석 줄 삭제 |
| :g!/error/d 또는 :v/error/d | error 가 없는 줄 삭제 |
| :g/TODO/p | TODO 줄 보기 |

## 창과 파일 여러 개

| 명령 | 뜻 |
|---|---|
| :sp 파일, :vsp 파일 | 가로, 세로로 나누기 |
| Ctrl+W 두 번 | 다음 창으로 |
| :e 파일, :bn, :bp | 다른 파일 열기, 다음, 이전 |
| vimdiff a b | 두 파일 비교 |

## ~/.vimrc 기본 예

```
set nu
set ts=4 sw=4 et
set ai
set hlsearch ic
syntax on
```

et 는 탭을 공백으로 바꾸고, hlsearch 는 찾은 단어를 강조한다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** g 가 없으면 줄마다 첫 번째만 바뀐다

```
$ printf 'old old\nold\nx old\n' > v; cp v w; vim -es -c '%s/old/new/' -c wq w; cat w
new old
new
x new
```

**2.** g 를 붙이면 모두 바뀐다

```
$ cp v w; vim -es -c '%s/old/new/g' -c wq w; cat w
new new
new
x new
```

**3.** 2번째 줄부터 끝까지만

```
$ cp v w; vim -es -c '2,$s/old/new/g' -c wq w; cat w
old old
new
x new
```

**4.** 줄 맨 앞에 있는 것만

```
$ cp v w; vim -es -c '%s/^old/new/' -c wq w; cat w
new old
new
x old
```

**5.** 단어 경계를 써서 the 만 정확히

```
$ printf 'the other the\n' > w; vim -es -c '%s/\<the\>/a/g' -c wq w; cat w
a other a
```

**6.** 구분자를 # 으로 바꾸면 슬래시를 그대로 쓴다

```
$ printf '/usr/bin\n' > w; vim -es -c '%s#/usr#/opt#' -c wq w; cat w
/opt/bin
```

**7.** 빈 줄과 주석 줄을 지운다

```
$ printf '# c\na\n\nb\n' > w; vim -es -c 'g/^$/d' -c 'g/^#/d' -c wq w; cat w
a
b
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 저장하고 끝내기
2. 저장하지 않고 끝내기
3. 다른 이름으로 저장하기
4. 다른 파일 내용을 끼워 넣기
5. 파일 전체에서 a 를 b 로 모두 바꾸기

<details><summary>답 보기</summary>

1. `:wq`
2. `:q!`
3. `:w new.txt`
4. `:r b.txt`
5. `:%s/a/b/g`

</details>

6. 현재 줄에서만 a 를 b 로 모두 바꾸기
7. 1번부터 10번 줄까지만 모두 바꾸기
8. 줄 번호 보이기
9. 줄 번호 숨기기
10. 빈 줄을 모두 지우기

<details><summary>답 보기</summary>

6. `:s/a/b/g`
7. `:1,10s/a/b/g`
8. `:set nu`
9. `:set nonu`
10. `:g/^$/d`

</details>

11. 편집 중에 셸 명령 실행하기

<details><summary>답 보기</summary>

11. `:!ls`

</details>

## 기출 스타일 10문제

1. vi 에서 저장하지 않고 강제로 끝내는 명령은?
   ① :e! ② :wq ③ :q! ④ :x
2. 현재 줄부터 마지막 줄까지 a 를 b 로 모두 바꾸는 명령은?
   ① :s/a/b/g ② :%s/a/b/ ③ :1,.s/a/b/g ④ :.,$s/a/b/g
3. vi 를 열 때 줄 번호가 항상 보이게 하려면 set nu 를 어디에 적는가?
   ① ~/.bashrc ② ~/.profile ③ ~/.vimrc ④ /etc/vi.allow
4. 비정상 종료된 파일을 스왑 파일로 복구해 여는 명령은?
   ① vi -R file ② view file ③ vi -r file ④ vi + file
5. vi 의 치환에서 바꿀 때마다 확인을 받는 옵션은?
   ① c ② n ③ g ④ i
6. vi 에서 error 가 들어 있지 않은 줄을 모두 지우는 명령은?
   ① :g/error/d ② :d/error/ ③ :v/error/d ④ :%s/error//g
7. 5번부터 10번 줄까지를 다른 파일 b.txt 로 저장하는 명령은?
   ① :5,10d b.txt ② :w 5,10 b.txt ③ :5,10r b.txt ④ :5,10w b.txt
8. :.,+3d 가 지우는 줄은?
   ① 파일 끝까지 ② 세 줄 ③ 현재 줄만 ④ 현재 줄부터 네 줄
9. vim 에서 탭을 공백으로 바꿔 입력하게 하는 설정은?
   ① set ai ② set ts=4 ③ set list ④ set et
10. 두 파일의 차이를 나란히 비교하며 편집하는 명령은?
   ① view ② vi -r ③ cmp ④ vimdiff

## 외부 자료

- [vim 치환 도움말](https://vimhelp.org/change.txt.html#%3Asubstitute)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20vi%20ex%20%EB%AA%85%EB%A0%B9%EA%B3%BC%20%EC%B9%98%ED%99%98)

---

정답: 1 ③ 2 ④ 3 ③ 4 ③ 5 ① 6 ③ 7 ④ 8 ④ 9 ④ 10 ④

1. :x 와 ZZ 는 저장하고 끝낸다.
2. . 은 현재 줄, $ 는 마지막 줄.
3. vi 만 쓰는 환경에서는 ~/.exrc.
4. 대문자 R 과 view 는 읽기 전용.
5. c 는 confirm, g 는 줄 안의 모두.
6. v 는 g! 와 같다. 일치하지 않는 줄에 적용한다.
7. r 은 읽어서 끼워 넣기.
8. 현재 줄과 그 아래 세 줄.
9. expandtab. ts 는 탭의 너비.
10. 다른 부분이 색으로 표시된다.
