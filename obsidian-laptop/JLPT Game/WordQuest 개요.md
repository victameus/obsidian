# WordQuest 개요

2026-12-25 기준

- [[WordQuest 개발 과정]]
- [[WordQuest 아이디어]]
- [[WordQuest 학습 방식]]

## 앱

| | WordQuest | Ankiquest |
|---|---|---|
| 최신 버전 | v93 | v4 |
| 학습 방식 | 회독 | 간격 복습과 회독을 섞은 방식 |
| 시작 | 2026-12-12 | 2026-12-23, WordQuest v81에서 분리 |
| APK 크기 | 약 847MB | 약 749MB |

두 앱은 따로 설치되고 진도도 따로 저장된다. 단어장, 캐릭터, 호감도는 같은 것을 쓴다.

처음 목표는 회독 JLPT 앱 같은 반복 학습에 게임의 심리적 보상을 더하는 것이었다. v17부터 미연시 형식이 됐다.

## 단어장

| 단어장 | 수 |
|---|---|
| JLPT N5 | 702 |
| JLPT N4 | 654 |
| JLPT N3 | 2,070 |
| JLPT N2 | 1,675 |
| JLPT N1 | 2,639 |
| JLPT 합계 | 7,740 |
| 빈출 확장 (JLPT 목록 밖) | 1,788 |
| 한자검정 10급~1급, 12개 | 6,353자 |

JLPT는 공식 단어 목록을 공개하지 않아서 급수는 비공식 목록(tanos)을 따랐다.

## 등장인물

모두 20세 이상 성인이다.

| 이름 | 나이 | 직업 | 성격 | 목소리 |
|---|---|---|---|---|
| 하루 | 24 | 파티시에 | 수줍음 | 冥鳴ひまり |
| 아오이 | 25 | 출판사 편집자 | 츤데레 | No.7 |
| 미오 | 23 | 밴드 기타리스트 | 장난스러움 | 春日部つむぎ |

## 호감도와 이벤트

- 하루 목표 달성 +10
- 정답 +0.5, 하루 최대 +5
- 목표를 못 채운 날 -7

이벤트는 한 명당 35개, 모두 105개다.

| 여는 조건 | 한 명당 |
|---|---|
| 호감도 10부터 100까지 10점마다 | 10 |
| 회독 완주 1~8회 | 18 |
| 목표 달성 3·7·14·21·30·45일 | 6 |
| 첫 회독 완주 (마지막 이벤트) | 1 |

지금 빌드는 테스트 모드라 이벤트가 모두 열려 있고 호감도도 직접 바꿀 수 있다.

## 구조

- Android WebView 앱. 화면과 학습 로직은 HTML, CSS, JavaScript다.
- 서버와 로그인이 없고 기록은 폰 안에만 저장된다. 앱을 지우면 기록도 사라진다.
- 작업 폴더: `C:\Users\mg0320\Documents\wordquest`
	- `src` 소스
	- `_build` 빌드 도구
	- `inbox` 새 에셋 넣는 곳
	- `assets` 에셋 원본
	- `releases` 지난 버전
	- 자세한 설명은 `폴더안내.md`

## 설치

cmd에서 실행한다. 기존 앱을 지우지 않고 덮어 설치해야 기록이 남는다.

```bat
"C:\Users\mg0320\Downloads\platform-tools-latest-windows\platform-tools\adb.exe" install -r "C:\Users\mg0320\Documents\wordquest\WordQuest-Moe-v93.apk"
"C:\Users\mg0320\Downloads\platform-tools-latest-windows\platform-tools\adb.exe" install -r "C:\Users\mg0320\Documents\wordquest\Ankiquest-v4.apk"
```

## 자료 출처

| 자료 | 출처 | 조건 |
|---|---|---|
| JLPT 단어 목록 | tanos.co.uk | CC BY |
| 빈출 단어, 영어 뜻 | JMdict | CC BY-SA 4.0 |
| 한자 읽기 | KANJIDIC2 | CC BY-SA 4.0 |
| 한자검정 급수 | kanken-json | MIT |
| 한국어 훈음 | libhangul | BSD-3-Clause |
| 획 데이터 | KanjiVG | CC BY-SA 3.0 |
| 예문 | Tatoeba | CC BY 2.0 FR |
| 일본어 글꼴 | M PLUS Rounded 1c | OFL 1.1 |
| 타격 효과 | pixelfx | MIT |
| 대사 음성 | VOICEVOX | 크레딧 표기. No.7은 비상업만 무료 |
| 짧은 반응 음성 | Pincree | 음원 단독 재배포·판매, AI 학습 금지 |
