# Day 48 · X 윈도우 구조

![X 윈도우의 서버와 클라이언트](img/l48.svg)

![로그인 화면에서 바탕화면까지](img/m48.svg)

## 구성 요소

| 요소 | 하는 일 |
|---|---|
| X 서버 | 화면, 키보드, 마우스를 관리 |
| X 클라이언트 | 프로그램 (터미널, 브라우저) |
| X 프로토콜 | 서버와 클라이언트의 통신 규칙 |
| Xlib | C 언어 기본 라이브러리 |
| XCB | Xlib 을 대신하는 가벼운 라이브러리 |
| 윈도 매니저 | 창의 배치, 크기, 테두리 |
| 디스플레이 매니저 | 그래픽 로그인 화면 |
| 데스크톱 환경 | 창 관리자, 패널, 파일 관리자 등 묶음 |
| 툴킷 | 버튼 같은 부품 모음 (GTK+, Qt) |

- 서버와 클라이언트 위치가 일반 서버와 반대다. 내 모니터 쪽이 X 서버.
- 네트워크를 통해 다른 컴퓨터의 프로그램 화면을 내 화면에 띄울 수 있다.

## 종류

| 분류 | 예 |
|---|---|
| 데스크톱 환경 | GNOME (GTK+), KDE (Qt), Xfce, LXDE, MATE, Cinnamon |
| 윈도 매니저 | fvwm, twm, Window Maker, Mutter, KWin, Metacity |
| 디스플레이 매니저 | XDM, GDM, KDM, SDDM, LightDM |
| X 서버 구현 | XFree86, X.Org |

- X.Org 설정 파일: /etc/X11/xorg.conf
- Wayland 는 X 를 대체하려고 만든 새 디스플레이 프로토콜.

## 풀어서 이해하기

- 서버라는 이름 때문에 헷갈리지만 X 에서는 **화면을 빌려주는 쪽**이 서버다. 프로그램은 화면을 쓰겠다고 요청하는 손님(클라이언트)이다.
- 윈도 매니저가 없어도 X 프로그램은 뜬다. 다만 제목 줄이 없고 창을 옮길 수 없다.
- 데스크톱 환경은 윈도 매니저에 패널, 파일 관리자, 설정 도구를 모은 완성품이다. GNOME 안에는 Mutter, KDE 안에는 KWin 이 들어 있다.
- 이름 끝 글자로 구분하자. XDM, GDM, KDM 처럼 DM 이면 디스플레이 매니저, WM 이면 윈도 매니저다.

## 로그인 화면에서 바탕화면까지

1. systemd 가 graphical.target 을 시작한다.
2. 디스플레이 매니저(GDM)가 X 서버를 켜고 로그인 창을 보여 준다.
3. 로그인하면 세션 스크립트가 데스크톱 환경을 시작한다.
4. 윈도 매니저가 창에 테두리를 달고, 패널과 파일 관리자가 뜬다.
5. 프로그램을 실행하면 X 클라이언트로 서버에 창을 그려 달라고 한다.

## 비교표로 마무리

| 구분 | GNOME | KDE Plasma |
|---|---|---|
| 툴킷 | GTK | Qt |
| 윈도 매니저 | Mutter (예전 Metacity) | KWin |
| 디스플레이 매니저 | GDM | SDDM (예전 KDM) |
| 파일 관리자 | Nautilus | Dolphin |
| 설정 | Settings, dconf | System Settings |
| 만든 까닭 | KDE 가 쓰던 Qt 의 라이선스 문제로 GNU 가 시작 | 유닉스용 통합 바탕화면 |

## X 의 역사 한눈에

| 시기 | 사건 |
|---|---|
| 1984 | MIT 의 아테나 프로젝트에서 시작 |
| 1987 | X11 발표 |
| 1990년대 | 리눅스에서 XFree86 사용 |
| 2004 | 라이선스 변경으로 X.Org 로 이동 |
| 2008 이후 | Wayland 개발 |

## 장점과 단점

| 장점 | 단점 |
|---|---|
| 네트워크로 화면을 보낼 수 있음 | 오래된 구조라 복잡함 |
| 서버와 프로그램이 분리되어 이식성이 좋음 | 프로그램끼리 입력을 엿볼 수 있어 보안이 약함 |
| 윈도 매니저를 마음대로 고를 수 있음 | 화면 찢어짐 같은 문제 |

## 사진으로 보기

![GNOME 데스크톱](img/p-gnome.png)
사진: Guilieb (formerly Filorinwiki), CC BY-SA 4.0, [위키미디어 공용](https://commons.wikimedia.org/wiki/File:GNOME_Shell.png)

![KDE Plasma 데스크톱](img/p-kde.png)
사진: Software: KDE PlasmaWallpaper: Krystian ZajdelScre, GPL, [위키미디어 공용](https://commons.wikimedia.org/wiki/File:KDE_Plasma_6.4.5_Light.png)

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. GNOME 의 툴킷
2. KDE 의 툴킷
3. GNOME 의 윈도 매니저
4. KDE 의 윈도 매니저
5. GNOME 의 디스플레이 매니저

<details><summary>답 보기</summary>

1. `GTK+`
2. `Qt`
3. `Mutter`
4. `KWin`
5. `GDM`

</details>

6. X 의 C 언어 기본 라이브러리
7. 지금 널리 쓰는 X 서버 구현
8. X 를 대신하는 새 프로토콜
9. X.Org 설정 파일

<details><summary>답 보기</summary>

6. `Xlib`
7. `X.Org`
8. `Wayland`
9. `/etc/X11/xorg.conf`

</details>

## 기출 스타일 10문제

1. KDE 데스크톱 환경이 사용하는 툴킷은?
   ① GTK+ ② Motif ③ Qt ④ Xaw
2. 창의 위치와 크기, 테두리를 담당하는 것은?
   ① Xlib ② X 프로토콜 ③ 디스플레이 매니저 ④ 윈도 매니저
3. X 윈도우에서 화면 출력과 키보드, 마우스 입력을 맡는 것은?
   ① X 서버 ② 윈도 매니저 ③ 툴킷 ④ X 클라이언트
4. 다음 중 데스크톱 환경에 해당하는 것은?
   ① X.Org ② Xfce ③ GDM ④ fvwm
5. X 를 대체하려고 개발된 디스플레이 프로토콜은?
   ① XFree86 ② VNC ③ Wayland ④ Motif
6. X 윈도우 시스템이 처음 개발된 곳은?
   ① MIT 의 아테나 프로젝트 ② 버클리 대학 ③ 핀란드 헬싱키 대학 ④ 벨 연구소
7. GNOME 프로젝트가 시작된 까닭은?
   ① 리눅스 커널의 라이선스 ② 윈도우와의 호환 ③ X 서버의 속도 문제 ④ KDE 가 쓰던 Qt 의 라이선스 문제
8. 최근 KDE Plasma 가 기본으로 쓰는 디스플레이 매니저는?
   ① GDM ② SDDM ③ LightDM ④ XDM
9. X 윈도우의 특징이 아닌 것은?
   ① 커널에 포함되어 있어 분리할 수 없다 ② 서버와 클라이언트 구조다 ③ 윈도 매니저를 바꿀 수 있다 ④ 네트워크로 화면을 보낼 수 있다
10. XFree86 에서 X.Org 로 옮겨 간 계기는?
   ① 그래픽 카드의 단종 ② 개발 중단 선언 ③ 라이선스 변경 ④ 커널과의 충돌

## 외부 자료

- [X.Org 공식 문서](https://www.x.org/wiki/Documentation/)
- [위키백과: X 윈도 시스템](https://ko.wikipedia.org/wiki/X_%EC%9C%88%EB%8F%84_%EC%8B%9C%EC%8A%A4%ED%85%9C)
- [위키백과: 창 관리자](https://ko.wikipedia.org/wiki/%EC%B0%BD_%EA%B4%80%EB%A6%AC%EC%9E%90)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20X%20%EC%9C%88%EB%8F%84%EC%9A%B0%20%EA%B5%AC%EC%A1%B0)

---

정답: 1 ③ 2 ④ 3 ① 4 ② 5 ③ 6 ① 7 ④ 8 ② 9 ① 10 ③

1. GNOME 은 GTK+ 를 쓴다.
2. 디스플레이 매니저는 로그인 화면을 담당한다.
3. 프로그램 쪽이 X 클라이언트다.
4. GDM 은 디스플레이 매니저, fvwm 은 윈도 매니저, X.Org 는 X 서버 구현.
5. GNOME 과 KDE 가 지원한다.
6. 벨 연구소는 유닉스, 버클리는 BSD 로 알려져 있다.
7. 자유 소프트웨어만으로 된 환경을 만들려고 했다.
8. 예전에는 KDM 을 썼다.
9. 커널과 별개로 도는 프로그램이다.
10. 2004년 XFree86 4.4 의 라이선스가 GPL 과 맞지 않았다.
