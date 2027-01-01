# Day 27 · 소스 설치와 라이브러리

![소스 설치 세 단계](img/l27.svg)

![소스 코드가 실행 파일이 되기까지](img/m27.svg)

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

## 풀어서 이해하기

- configure 는 이 컴퓨터에 컴파일러와 라이브러리가 있는지 검사하고 그 결과로 Makefile 을 쓴다. 오류가 나면 대부분 개발용 패키지(-devel)가 없는 것이다.
- make 는 파일의 수정 시간을 비교해 바뀐 것만 다시 컴파일한다.
- 공유 라이브러리를 찾지 못한다는 오류가 나면 ldd 로 not found 를 찾고, 경로를 /etc/ld.so.conf 에 넣고 ldconfig 를 실행한다.
- 소스로 깐 프로그램은 rpm 목록에 나오지 않는다. 그래서 --prefix 로 한 디렉토리에 모으면 지우기 쉽다.

## Makefile 읽기

```
app: main.o util.o
	gcc -o app main.o util.o
main.o: main.c
	gcc -c main.c
clean:
	rm -f app *.o
```

| 부분 | 뜻 |
|---|---|
| app | 만들 대상 |
| main.o util.o | 필요한 재료. 대상보다 새로우면 다시 만든다 |
| 탭으로 시작하는 줄 | 실행할 명령. 공백이 아니라 탭이어야 한다 |
| clean | 파일이 아닌 작업 이름 |

## 컴파일 네 단계

| 단계 | 결과 | gcc 옵션 |
|---|---|---|
| 전처리 | .i | -E |
| 컴파일 | 어셈블리 .s | -S |
| 어셈블 | 오브젝트 .o | -c |
| 링크 | 실행 파일 | (없음) |

## 공유 라이브러리를 못 찾을 때

`error while loading shared libraries: libfoo.so.1: cannot open shared object file`

1. `ldd 프로그램` 에서 not found 를 확인한다.
2. `find / -name "libfoo.so*"` 로 파일이 있는지 본다.
3. 없으면 패키지를 설치한다. 있으면 그 디렉토리를 /etc/ld.so.conf.d/foo.conf 에 적는다.
4. `ldconfig` 를 실행한다.
5. 급하면 `LD_LIBRARY_PATH=/opt/lib 프로그램` 으로 한 번만 지정한다.

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 가장 단순한 컴파일. 이름을 주지 않으면 a.out 이 된다

```
$ printf '#include <stdio.h>\nint main(){puts("hello");return 0;}\n' > hello.c; gcc hello.c; ls a.out; ./a.out
a.out
hello
```

**2.** 오브젝트 파일을 만든 뒤 실행 파일로 연결한다

```
$ gcc -c hello.c; gcc -o hello hello.o; file hello | cut -c1-60
hello: ELF 64-bit LSB executable, x86-64, version 1 (SYSV),
```

**3.** 이 프로그램이 필요로 하는 공유 라이브러리

```
$ ldd hello | sed 's/(0x.*//'
        linux-vdso.so.1
        libc.so.6 => /lib64/libc.so.6
        /lib64/ld-linux-x86-64.so.2
```

**4.** 바뀐 것이 없으면 make 는 다시 컴파일하지 않는다

```
$ printf 'hello: hello.c\n\tgcc -o hello hello.c\nclean:\n\trm -f hello\n' > Makefile; make clean; make; make
rm -f hello
gcc -o hello hello.c
make: 'hello' is up to date.
```

**5.** 라이브러리 경로 설정과 캐시

```
$ cat /etc/ld.so.conf; ldconfig -p | head -1
include ld.so.conf.d/*.conf
295 libs found in cache `/etc/ld.so.cache'
```

**6.** 공유(.so)와 정적(.a) 라이브러리를 직접 만든다

```
$ printf 'int add(int a,int b){return a+b;}' > add.c; gcc -shared -fPIC -o libadd.so add.c; gcc -c add.c; ar rcs libadd.a add.o; file libadd.so libadd.a | cut -c1-50
libadd.so: ELF 64-bit LSB shared object, x86-64, v
libadd.a:  current ar archive
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 설치 위치를 /opt/app 으로 정하기
2. 컴파일하기
3. 컴파일한 결과를 시스템에 복사하기
4. 컴파일 결과 지우기
5. hello.c 를 hello 라는 이름으로 컴파일하기

<details><summary>답 보기</summary>

1. `./configure --prefix=/opt/app`
2. `make`
3. `make install`
4. `make clean`
5. `gcc -o hello hello.c`

</details>

6. 오브젝트 파일까지만 만들기
7. 필요한 공유 라이브러리 보기
8. 라이브러리 캐시 새로 만들기

<details><summary>답 보기</summary>

6. `gcc -c hello.c`
7. `ldd /bin/ls`
8. `ldconfig`

</details>

## 기출 스타일 10문제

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
6. Makefile 에서 명령 줄 앞에 반드시 와야 하는 것은?
   ① 콜론 ② 탭 문자 ③ 샵 기호 ④ 공백 4개
7. 링크까지 하지 않고 오브젝트 파일만 만드는 gcc 옵션은?
   ① -S ② -c ③ -E ④ -o
8. 한 번만 라이브러리 경로를 지정해 프로그램을 실행할 때 쓰는 환경변수는?
   ① PATH ② LIBS ③ LD_LIBRARY_PATH ④ LDCONFIG
9. make 가 다시 컴파일할지 판단하는 기준은?
   ① 재료 파일이 결과 파일보다 새로운지 ② 파일 소유자가 바뀌었는지 ③ 컴퓨터가 재부팅됐는지 ④ 파일 크기가 커졌는지
10. 실행 파일 안에 라이브러리 코드가 포함되어 크기가 커지지만 단독으로 실행되는 방식은?
   ① 심볼릭 링크 ② 정적 링크 ③ 하드 링크 ④ 동적 링크

## 외부 자료

- [Makefile 배우기](https://makefiletutorial.com/)
- [ldd 설명서](https://man7.org/linux/man-pages/man1/ldd.1.html)
- [ldconfig 설명서](https://man7.org/linux/man-pages/man8/ldconfig.8.html)
- [gcc 설명서](https://man7.org/linux/man-pages/man1/gcc.1.html)
- [make 설명서](https://man7.org/linux/man-pages/man1/make.1.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%86%8C%EC%8A%A4%20%EC%84%A4%EC%B9%98%EC%99%80%20%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC)

---

정답: 1 ② 2 ③ 3 ④ 4 ① 5 ② 6 ② 7 ② 8 ③ 9 ① 10 ②

1. ldconfig 는 캐시를 갱신하는 명령이다.
2. make 는 이 파일을 읽어 컴파일한다.
3. 지정하지 않으면 보통 /usr/local 아래에 설치된다.
4. 다시 컴파일하기 전에 실행한다.
5. /etc/ld.so.cache 를 새로 만든다.
6. 공백을 쓰면 missing separator 오류가 난다.
7. -E 는 전처리, -S 는 어셈블리까지.
8. 계속 쓰려면 /etc/ld.so.conf.d 에 적고 ldconfig.
9. 수정 시간을 비교한다.
10. 라이브러리를 고치면 다시 컴파일해야 한다.
