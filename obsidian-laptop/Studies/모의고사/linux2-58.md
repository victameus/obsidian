# Day 58 · 회독 4. 셸과 에디터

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

## 기출 스타일 5문제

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

---

정답: 1 ② 2 ④ 3 ① 4 ③ 5 ④

1. -f 는 일반 파일, -z 는 빈 문자열.
2. # 으로 시작하지만 첫 줄의 #! 는 특별하게 처리된다.
3. for 와 while 은 done, case 는 esac.
4. 기존 값을 빼면 ls 같은 기본 명령을 찾지 못한다.
5. 소문자 n 은 같은 방향.
