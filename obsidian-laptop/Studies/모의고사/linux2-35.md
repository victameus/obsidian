# Day 35 · sed, awk, 여러 에디터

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

## 기출 스타일 5문제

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

---

정답: 1 ① 2 ③ 3 ① 4 ③ 5 ④

1. -n 이 없으면 모든 줄에 더해 3~5줄이 두 번 나온다.
2. NR 은 줄 번호, FS 는 구분자.
3. Ctrl+X 는 종료, Ctrl+W 는 검색.
4. 빌 조이는 vi, 스톨먼은 emacs 를 만들었다.
5. 표준 입력을 받으므로 파이프나 < 와 함께 쓴다.
