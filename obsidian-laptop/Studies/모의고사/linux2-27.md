# Day 27 · 소스 설치와 라이브러리

## 설치 순서

| 단계 | 하는 일 | 결과 |
|---|---|---|
| tar zxvf | 풀기 | 소스 디렉토리 |
| ./configure | 환경 검사. --prefix=/usr/local/app 로 위치 지정 | Makefile |
| make | 컴파일 | 실행 파일 |
| make install | 복사 | 지정 위치에 설치 |
| make clean | 컴파일 결과 삭제 | 소스만 남음 |

- configure 대신 cmake 를 쓰는 프로그램도 있다 (MySQL 5.5 이후). cmake 도 Makefile 을 만든다.
- 일반 사용자로 make 까지, make install 은 root 로.

## gcc

| 명령 | 뜻 |
|---|---|
| gcc -o hello hello.c | 실행 파일 이름 지정 |
| gcc -c hello.c | 오브젝트 파일(.o)만 |
| gcc -l이름 | 라이브러리 연결 |
| gcc -I경로 / -L경로 | 헤더 위치 / 라이브러리 위치 |

- 이름을 지정하지 않으면 a.out 이 만들어진다.

## 라이브러리

| 항목 | 정적 | 공유 |
|---|---|---|
| 확장자 | .a | .so |
| 연결 | 실행 파일에 포함 | 실행할 때 불러옴 |
| 크기 | 큼 | 작음 |

| 명령, 파일 | 뜻 |
|---|---|
| ldd /bin/ls | 필요한 공유 라이브러리 보기 |
| ldconfig | 라이브러리 캐시 갱신 |
| /etc/ld.so.conf | 라이브러리 경로 설정 |
| /etc/ld.so.cache | 캐시 파일 |
| LD_LIBRARY_PATH | 임시 경로 환경변수 |

## 기출 스타일 5문제

1. 실행 파일이 사용하는 공유 라이브러리를 확인하는 명령은?
   ① ldconfig ② ldd ③ nm -a ④ lsmod
2. ./configure 가 성공하면 만들어지는 파일은?
   ① config.so ② a.out ③ Makefile ④ README
3. 소스 설치 위치를 /opt/app 으로 정하는 방법은?
   ① make --dir=/opt/app ② ./configure --target=/opt/app ③ make install -d /opt/app ④ ./configure --prefix=/opt/app
4. 이전에 컴파일한 오브젝트 파일을 지우는 명령은?
   ① make clean ② make remove ③ make install ④ make reset
5. /etc/ld.so.conf 를 고친 뒤 적용하는 명령은?
   ① updatedb ② ldconfig ③ depmod ④ ldd

---

정답: 1 ② 2 ③ 3 ④ 4 ① 5 ②

1. ldconfig 는 캐시를 갱신하는 명령이다.
2. make 는 이 파일을 읽어 컴파일한다.
3. 지정하지 않으면 보통 /usr/local 아래에 설치된다.
4. 다시 컴파일하기 전에 실행한다.
5. /etc/ld.so.cache 를 새로 만든다.
