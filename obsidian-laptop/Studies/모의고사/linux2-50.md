# Day 50 · X 응용 프로그램

![GNOME 과 KDE 짝 맞추기](img/l50.svg)

![LibreOffice 프로그램과 확장자](img/m50.svg)

## 사무와 문서

| 프로그램 | 용도 | 비교 |
|---|---|---|
| LibreOffice Writer | 문서 | 워드 |
| Calc | 표 계산 | 엑셀 |
| Impress | 발표 자료 | 파워포인트 |
| Base | 데이터베이스 | 액세스 |
| Draw | 그림, 도형 | |
| Math | 수식 | |
| evince, okular | PDF 보기 (GNOME, KDE) | |

## 그래픽과 개발

| 프로그램 | 용도 |
|---|---|
| GIMP | 이미지 편집 |
| ImageMagick | 명령줄 이미지 변환 |
| Inkscape | 벡터 그림 |
| Blender | 3D |
| eog (Eye of GNOME) | 이미지 보기 |
| gwenview | KDE 이미지 보기 |
| gthumb | 이미지 보기와 정리 |
| Eclipse | 통합 개발 환경 |

## 미디어와 기타

| 프로그램 | 용도 |
|---|---|
| totem, VLC, mplayer | 동영상 |
| rhythmbox, audacious | 음악 |
| audacity | 소리 녹음과 편집 |
| cheese | 웹캠 |
| brasero, k3b | CD, DVD 굽기 |
| nautilus / dolphin | 파일 관리자 (GNOME / KDE) |
| gnome-terminal / konsole | 터미널 (GNOME / KDE) |

## 풀어서 이해하기

- 이름으로 소속을 알 수 있는 경우가 많다. K 로 시작하면 대개 KDE, G 로 시작하면 대개 GNOME 이다. 다만 GIMP 처럼 데스크톱과 무관한 것도 있다.
- 시험은 프로그램과 용도를 짝짓는 문제가 대부분이다. 아래 바로 답하기를 통째로 외우면 된다.

## 용도별로 한 번에 정리

| 용도 | GNOME 계열 | KDE 계열 | 공통 |
|---|---|---|---|
| 파일 관리 | nautilus | dolphin, konqueror | |
| 터미널 | gnome-terminal | konsole | xterm |
| 글 편집 | gedit | kwrite, kate | vim, emacs |
| 그림 보기 | eog, gthumb | gwenview | ImageMagick display |
| PDF | evince | okular | |
| 음악 | rhythmbox | amarok, juk | audacious |
| 동영상 | totem | dragon player | VLC, mplayer |
| 굽기 | brasero | k3b | |
| 화면 캡처 | gnome-screenshot | spectacle (예전 ksnapshot) | import |
| 메일 | evolution | kmail | 썬더버드 |
| 메신저 | empathy | kopete | pidgin |

## 명령줄로 그림 다루기 (ImageMagick)

| 명령 | 하는 일 |
|---|---|
| convert a.png a.jpg | 형식 바꾸기 |
| convert -resize 50% a.png b.png | 반으로 줄이기 |
| convert -rotate 90 a.png b.png | 돌리기 |
| identify a.png | 크기와 형식 보기 |
| montage *.jpg out.jpg | 여러 장 이어 붙이기 |

## LibreOffice 파일 형식

| 프로그램 | 기본 확장자 | 마이크로소프트 |
|---|---|---|
| Writer | .odt | .docx |
| Calc | .ods | .xlsx |
| Impress | .odp | .pptx |
| Draw | .odg | |
| Base | .odb | .accdb |

문서를 명령으로 PDF 로 바꾸기: `soffice --headless --convert-to pdf a.odt`

## 사진으로 보기

![GIMP 화면](img/p-gimp.png)
사진: Aryeom Han, CC BY-SA 4.0, [위키미디어 공용](https://commons.wikimedia.org/wiki/File:The_GIMP_icon_-_v3.0.svg)

![Inkscape 화면](img/p-inkscape.png)
사진: Andrew Michael Fitzsimon, CC BY-SA 3.0, [위키미디어 공용](https://commons.wikimedia.org/wiki/File:Inkscape_Logo.svg)

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. PDF 보기 (GNOME)
2. PDF 보기 (KDE)
3. 이미지 편집
4. 벡터 그림 편집
5. 3D 모델링

<details><summary>답 보기</summary>

1. `evince`
2. `okular`
3. `GIMP`
4. `Inkscape`
5. `Blender`

</details>

6. 명령줄 이미지 변환
7. 표 계산
8. 문서 작성
9. 발표 자료
10. 소리 녹음과 편집

<details><summary>답 보기</summary>

6. `ImageMagick`
7. `LibreOffice Calc`
8. `LibreOffice Writer`
9. `LibreOffice Impress`
10. `audacity`

</details>

11. 동영상 재생 (GNOME)
12. CD 굽기 (KDE)
13. 이미지 보기 (GNOME)
14. 웹캠 사진

<details><summary>답 보기</summary>

11. `totem`
12. `k3b`
13. `eog`
14. `cheese`

</details>

## 기출 스타일 10문제

1. LibreOffice 에서 발표 자료를 만드는 프로그램은?
   ① Calc ② Impress ③ Draw ④ Writer
2. 리눅스에서 사진 편집에 쓰는 대표 프로그램은?
   ① nautilus ② totem ③ evince ④ GIMP
3. KDE 의 기본 파일 관리자는?
   ① Nautilus ② Okular ③ Dolphin ④ Konsole
4. CD 나 DVD 를 굽는 프로그램은?
   ① eog ② cheese ③ k3b ④ rhythmbox
5. GNOME 에서 이미지를 보는 프로그램은?
   ① eog ② gedit ③ evince ④ totem
6. LibreOffice Calc 의 기본 파일 확장자는?
   ① .odp ② .ods ③ .odg ④ .odt
7. PNG 그림을 명령 한 줄로 JPG 로 바꿀 수 있는 도구는?
   ① eog ② GIMP ③ Inkscape ④ ImageMagick
8. KDE 계열 프로그램끼리 짝지은 것은?
   ① konsole, okular ② totem, kate ③ nautilus, dolphin ④ gedit, evince
9. 다음 중 벡터 그림을 편집하는 프로그램은?
   ① Blender ② Inkscape ③ audacity ④ GIMP
10. 소리를 녹음하고 잘라 편집하는 프로그램은?
   ① totem ② audacious ③ audacity ④ rhythmbox

## 외부 자료

- [LibreOffice 공식 소개](https://ko.libreoffice.org/discover/libreoffice/)
- [위키백과: 리브레오피스](https://ko.wikipedia.org/wiki/%EB%A6%AC%EB%B8%8C%EB%A0%88%EC%98%A4%ED%94%BC%EC%8A%A4)
- [위키백과: 김프](https://ko.wikipedia.org/wiki/%EA%B9%80%ED%94%84)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20X%20%EC%9D%91%EC%9A%A9%20%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8)

---

정답: 1 ② 2 ④ 3 ③ 4 ③ 5 ① 6 ② 7 ④ 8 ① 9 ② 10 ③

1. 파워포인트에 해당한다.
2. evince 는 PDF, totem 은 동영상, nautilus 는 파일 관리자.
3. Nautilus 는 GNOME, Konsole 은 KDE 터미널.
4. GNOME 쪽은 brasero.
5. Eye of GNOME 의 줄임.
6. t 는 글(text), s 는 표(spreadsheet), p 는 발표(presentation).
7. convert a.png a.jpg 처럼 쓴다.
8. evince 와 gedit, totem, nautilus 는 GNOME 계열.
9. 확대해도 깨지지 않는 SVG 를 다룬다.
10. audacious 는 음악 재생기라 이름이 헷갈리기 쉽다.
