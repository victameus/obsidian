# Day 35 · sed, awk, 여러 에디터

![awk 가 한 줄을 나누는 방법 (-F: 를 쓰면 콜론 기준)](img/l35.svg)

![awk 가 일하는 순서](img/m35.svg)

## sed

| 명령 | 뜻 |
|---|---|
| sed 's/a/b/g' file | 모두 치환해 화면에 출력 |
| sed -i 's/a/b/g' file | 파일을 직접 수정 |
| sed -n '3,5p' file | 3~5번째 줄만 출력 |
| sed '3d' file | 3번째 줄 빼고 출력 |
| sed '/^#/d' file | 주석 줄 제거 |

## awk

| 명령 | 뜻 |
|---|---|
| awk '{print $1}' file | 첫 필드 |
| awk -F: '{print $1,$7}' /etc/passwd | 구분자 지정 |
| awk 'NR==3' file | 3번째 줄 |
| awk -F: '$3>=1000' /etc/passwd | UID 1000 이상 |
| $0 / NF / NR | 줄 전체 / 필드 수 / 줄 번호 |

## tr

| 명령 | 뜻 |
|---|---|
| tr a-z A-Z | 대문자로 |
| tr -d '\r' | 문자 삭제 |
| tr -s ' ' | 연속된 공백을 하나로 |

## 에디터

| 에디터 | 특징 |
|---|---|
| vi | 빌 조이. 유닉스 기본 |
| vim | 브람 물레나르. vi 를 확장 |
| emacs | 리처드 스톨먼. 저장 Ctrl+X Ctrl+S, 종료 Ctrl+X Ctrl+C |
| pico | 메일 프로그램 Pine 의 편집기 |
| nano | pico 를 본뜬 GNU 편집기. 저장 Ctrl+O, 종료 Ctrl+X |
| gedit | GNOME 그래픽 편집기 |
| kwrite, kate | KDE 그래픽 편집기 |

## 풀어서 이해하기

- sed 는 한 줄씩 읽어 고치고 내보내는 편집기다. -i 가 없으면 원본은 바뀌지 않는다.
- awk 는 `조건 { 동작 }` 구조다. 조건만 쓰면 그 줄을 출력하고, 동작만 쓰면 모든 줄에 적용한다.
- 열을 뽑을 때 구분자가 하나의 글자로 일정하면 cut, 공백이 여러 개 섞여 있으면 awk 가 편하다.

## awk 로 보고서 만들기

sales.txt 에 `지점 품목 금액` 이 있을 때 지점별 합계:

`awk '{sum[$1]+=$3} END{for(k in sum) print k, sum[k]}' sales.txt`

| 부분 | 뜻 |
|---|---|
| sum[$1]+=$3 | 첫 칸을 이름표로 셋째 칸을 더해 쌓는다 |
| END | 모든 줄을 읽은 뒤 한 번 |
| for(k in sum) | 이름표마다 반복 |

BEGIN 은 시작 전에 한 번 실행된다. `awk 'BEGIN{FS=":"; OFS="\t"} {print $1,$7}' /etc/passwd` 처럼 구분자를 정할 때 쓴다.

## sed 주소와 명령

| 표기 | 뜻 |
|---|---|
| 3s/a/b/ | 3번째 줄만 |
| /start/,/end/d | 두 패턴 사이 삭제 |
| $d | 마지막 줄 삭제 |
| 2i\글 | 2번째 줄 앞에 끼워 넣기 |
| 2a\글 | 2번째 줄 뒤에 넣기 |
| s/a/b/2 | 두 번째 a 만 |
| s/\(..\)\(..\)/\2\1/ | 두 묶음의 순서 바꾸기 |
| -i.bak | 고치면서 원본을 .bak 으로 남기기 |

## 같은 일을 하는 여러 방법

| 일 | cut | awk | sed |
|---|---|---|---|
| 첫 필드 | cut -d: -f1 | awk -F: '{print $1}' | sed 's/:.*//' |
| 3~5줄 | | awk 'NR>=3&&NR<=5' | sed -n '3,5p' |
| 빈 줄 제거 | | awk 'NF' | sed '/^$/d' |

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 이름과 두 점수

```
$ printf 'kim 90 80\nlee 70 60\npark 50 95\n' > s
```

**2.** 두 점수를 더해 출력

```
$ awk '{print $1, $2+$3}' s
kim 170
lee 130
park 145
```

**3.** 조건에 맞는 줄만, 그리고 평균 내기

```
$ awk '$2>=70{print $1}' s; awk '{t+=$2} END{print "평균", t/NR}' s
kim
lee
평균 70
```

**4.** 줄 번호와 필드 수

```
$ awk 'NR==2{print NR": "$0, "필드", NF}' s
2: lee 70 60 필드 3
```

**5.** 2~3번째 줄만 보기와 2번째 줄 빼기

```
$ sed -n '2,3p' s; sed '2d' s
lee 70 60
park 50 95
kim 90 80
park 50 95
```

**6.** 끝의 0 을 5 로, 앞에 꺾쇠 붙이기

```
$ sed 's/0$/5/; s/^/> /' s
> kim 90 85
> lee 70 65
> park 50 95
```

**7.** 파일을 직접 고치고 차이를 확인

```
$ cp s s2; sed -i 's/kim/choi/' s2; diff s s2
1c1
< kim 90 80
---
> choi 90 80
```

**8.** 일반 계정과 root 만 고르기

```
$ awk -F: '$3>=1000 && $3<60000 || $3==0{print $1, $3}' /etc/passwd
root 0
```

**9.** 연속 공백을 줄이고 대문자와 밑줄로 바꾸기

```
$ echo 'hello   world' | tr -s ' ' | tr 'a-z ' 'A-Z_'
HELLO_WORLD
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. a 를 b 로 모두 바꿔 화면에만 보이기
2. 파일을 직접 고치며 바꾸기
3. 3번째에서 5번째 줄만 보기
4. 주석 줄을 빼고 보기
5. 첫 번째 필드만 보기

<details><summary>답 보기</summary>

1. `sed 's/a/b/g' f`
2. `sed -i 's/a/b/g' f`
3. `sed -n '3,5p' f`
4. `sed '/^#/d' f`
5. `awk '{print $1}' f`

</details>

6. 마지막 필드만 보기
7. 콜론으로 나눈 일곱 번째 필드 보기
8. 소문자를 대문자로 바꾸기

<details><summary>답 보기</summary>

6. `awk '{print $NF}' f`
7. `awk -F: '{print $7}' f`
8. `tr a-z A-Z < f`

</details>

## 기출 스타일 10문제

1. 파일의 3번째에서 5번째 줄만 출력하는 명령은?
   ① sed -n '3,5p' file ② sed '3,5d' file ③ head -n 3,5 file ④ sed -i '3,5p' file
2. awk 에서 현재 줄의 필드 개수를 뜻하는 변수는?
   ① $0 ② NR ③ NF ④ FS
3. nano 에서 파일을 저장하는 단축키는?
   ① Ctrl+O ② Ctrl+S Ctrl+X ③ Ctrl+W ④ :w
4. vi 를 확장한 vim 을 만든 사람은?
   ① 빌 조이 ② 리누스 토르발스 ③ 브람 물레나르 ④ 리처드 스톨먼
5. 소문자를 대문자로 바꾸는 명령은?
   ① cut a-z A-Z ② uniq a-z A-Z ③ sort a-z A-Z ④ tr a-z A-Z
6. awk 에서 모든 줄을 처리한 뒤 마지막에 한 번 실행되는 부분은?
   ① FS ② END ③ BEGIN ④ NR
7. 원본을 .bak 파일로 남기면서 직접 수정하는 sed 옵션은?
   ① -n ② -r ③ -i.bak ④ -e
8. sed '$d' 파일 의 결과는?
   ① 달러 기호를 지운다 ② 모든 줄을 지운다 ③ 첫 줄을 지운다 ④ 마지막 줄을 빼고 출력한다
9. awk 'NF' 파일 이 출력하는 것은?
   ① 필드 개수 ② 첫 번째 필드 ③ 필드가 하나라도 있는 줄(빈 줄 제외) ④ 줄 번호
10. awk 에서 입력 구분자를 정하는 변수는?
   ① RS ② NR ③ OFS ④ FS

## 외부 자료

- [awk 튜토리얼](https://www.grymoire.com/Unix/Awk.html)
- [sed 튜토리얼](https://www.grymoire.com/Unix/Sed.html)
- [sed 설명서](https://man7.org/linux/man-pages/man1/sed.1.html)
- [gawk 설명서](https://man7.org/linux/man-pages/man1/gawk.1.html)
- [tr 설명서](https://man7.org/linux/man-pages/man1/tr.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20sed%2C%20awk%2C%20%EC%97%AC%EB%9F%AC%20%EC%97%90%EB%94%94%ED%84%B0)

---

정답: 1 ① 2 ③ 3 ① 4 ③ 5 ④ 6 ② 7 ③ 8 ④ 9 ③ 10 ④

1. -n 이 없으면 모든 줄에 더해 3~5줄이 두 번 나온다.
2. NR 은 줄 번호, FS 는 구분자.
3. Ctrl+X 는 종료, Ctrl+W 는 검색.
4. 빌 조이는 vi, 스톨먼은 emacs 를 만들었다.
5. 표준 입력을 받으므로 파이프나 < 와 함께 쓴다.
6. 합계나 평균을 출력할 때 쓴다.
7. -i 만 쓰면 원본이 남지 않는다.
8. 주소 자리의 $ 는 마지막 줄이다.
9. 빈 줄은 NF 가 0 이라 거짓이 된다.
10. OFS 는 출력 구분자. -F 옵션과 같은 역할이 FS 다.
