# Day 1 · 파일과 디렉토리 권한

## 권한 핵심 표

| 구분 | 숫자 | 기호 | 위치 | 효과 |
|---|---|---|---|---|
| 읽기 | 4 | r | | 파일 내용 보기, 디렉토리 목록 보기 |
| 쓰기 | 2 | w | | 파일 수정, 디렉토리 안 파일 생성·삭제 |
| 실행 | 1 | x | | 파일 실행, 디렉토리 들어가기(cd) |
| SetUID | 4000 | s | 소유자 x 자리 | 실행하는 동안 소유자 권한 (예: /usr/bin/passwd) |
| SetGID | 2000 | s | 그룹 x 자리 | 실행 시 그룹 권한, 디렉토리면 새 파일이 그 그룹을 물려받음 |
| Sticky | 1000 | t | 기타 x 자리 | 자기 파일만 삭제 가능 (예: /tmp 1777) |

- x 없이 특수권한만 있으면 대문자 S, T 로 보인다.
- chmod u+s, g+s, o+t 또는 chmod 4755, 2755, 1777.

## chown · chgrp · umask

| 명령 | 뜻 |
|---|---|
| chown kim file | 소유자 변경 |
| chown kim:dev file | 소유자와 그룹 변경 |
| chown -R kim dir | 하위까지 |
| chgrp dev file | 그룹만 변경 |
| umask | 현재 값 보기 (보통 0022) |
| umask 027 | 새 파일 640, 새 디렉토리 750 |

- 새 파일 = 666 - umask, 새 디렉토리 = 777 - umask.

## 필수 명령어·옵션 TOP 10

| 명령 | 자주 나오는 옵션 |
|---|---|
| ls | -l 자세히, -a 숨김, -i inode, -R 재귀, -d 디렉토리 자체 |
| find | -name, -type f/d/l, -perm -4000, -user, -size +10M, -mtime -7, -exec cmd {} \; |
| grep | -i 대소문자, -v 제외, -c 개수, -n 줄번호, -r 재귀, -l 파일명만 |
| tar | c 묶기, x 풀기, t 목록, z gzip, j bzip2, J xz, f 파일, C 경로 |
| df | -h 단위, -T 종류, -i inode |
| du | -s 요약, -h 단위, --max-depth=1 |
| ln | 하드 링크, -s 심볼릭 |
| cp | -r 재귀, -p 속성 유지, -a 보관(아카이브) |
| mv | -i 덮어쓰기 확인, -f 강제 |
| chmod | -R 재귀, 숫자·기호 모드 |

## 기출 스타일 5문제

1. chmod 2755 dir 결과로 옳은 것은?
   ① drwsr-xr-x ② drwxr-sr-x ③ drwxr-xr-t ④ drwxr-Sr-x
2. umask 027 에서 새 파일 권한은?
   ① 750 ② 640 ③ 644 ④ 755
3. 다음 중 Sticky bit 가 설정된 디렉토리의 권한 표시는?
   ① drwxrwxrwx ② drwxrwxrwt ③ drwsrwxrwx ④ drwxrwsrwx
4. 현재 디렉토리 아래에서 7일 이내에 수정된 일반 파일을 찾는 것은?
   ① find . -type f -mtime +7 ② find . -type f -mtime -7 ③ find . -type d -mtime 7 ④ find . -mtime -7 -type l
5. 원본을 지워도 내용이 남는 링크를 만드는 명령은?
   ① ln -s a b ② ln a b ③ cp -s a b ④ link -s a b

## 무료 CBT 회독 루틴

- 1회독: 최근 5개년 기출을 회차별로 풀고 틀린 번호만 표시.
- 2회독: 틀린 문제만 다시, 오답 이유를 한 줄로 적기.
- 3회독: 시험 2주 전부터 하루 1회분 시간 재고 풀기.
- 이 앱의 오답노트에 쌓인 문제는 자기 전 5분 복습.

---

정답: 1 ② 2 ② 3 ② 4 ② 5 ②

1. 2000 은 SetGID, 그룹 x 자리 s. 2. 666-027 = 640. 3. 기타 x 자리 t. 4. -mtime -7 은 7일 이내. 5. 하드 링크는 inode 를 공유.
