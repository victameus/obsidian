# Day 3 · find로 파일 찾기

## 조건

| 조건 | 뜻 |
|---|---|
| -name "*.txt" | 이름 (대소문자 구분) |
| -iname | 이름 (구분 안 함) |
| -type f, d, l | 파일, 디렉토리, 링크 |
| -size +10M / -10M | 10MB 초과 / 미만 |
| -mtime -7 / +7 | 7일 이내 / 7일보다 오래전 수정 |
| -mmin -30 | 30분 이내 수정 |
| -atime / -ctime | 접근 / inode 변경 기준 |
| -user kim, -group dev | 소유자, 그룹 |
| -nouser | 주인이 없는 파일 |
| -newer a | a 보다 나중에 수정된 파일 |
| -empty | 빈 파일, 빈 디렉토리 |

## -perm 세 가지

| 표기 | 뜻 |
|---|---|
| -perm 644 | 정확히 644 |
| -perm -644 | 644 비트를 모두 포함 |
| -perm /222 | 쓰기 비트가 하나라도 있음 |

## 동작

| 동작 | 뜻 |
|---|---|
| -exec rm {} \; | 찾은 파일마다 실행 |
| -ok rm {} \; | 실행 전에 물어봄 |
| -delete | 바로 삭제 |
| -ls | 자세히 출력 |

- 조건을 나란히 쓰면 그리고(-a), -o 는 또는, ! 는 부정.
- locate 는 미리 만든 DB 를 검색해 빠르다. DB 갱신은 updatedb.
- which 는 PATH 에서 실행 파일을, whereis 는 실행 파일과 매뉴얼 위치를 찾는다.

## 기출 스타일 5문제

1. find 로 찾은 파일마다 삭제 여부를 물어보고 지우는 것은?
   ① find . -name "*.bak" -exec rm {} \; ② find . -name "*.bak" -print ③ find . -name "*.bak" -delete ④ find . -name "*.bak" -ok rm {} \;
2. 계정이 삭제되어 소유자가 없는 파일을 찾는 find 조건은?
   ① -nouser ② -empty ③ -user none ④ -noowner
3. 쓰기 권한이 소유자, 그룹, 기타 중 하나라도 있는 파일을 찾는 조건은?
   ① -perm 222 ② -perm -222 ③ -perm /222 ④ -perm +w222
4. locate 명령이 검색에 쓰는 데이터베이스를 갱신하는 명령은?
   ① mandb ② locatedb ③ updatedb ④ ldconfig
5. 크기가 100MB 를 넘는 일반 파일을 전체에서 찾는 명령은?
   ① find / -type d -size +100M ② find / -type f -size 100M ③ find / -type f -size +100M ④ find / -type f -size -100M

---

정답: 1 ④ 2 ① 3 ③ 4 ③ 5 ③

1. -ok 는 -exec 와 같지만 실행 전에 확인을 받는다.
2. /etc/passwd 에 없는 UID 가 소유한 파일을 찾는다.
3. / 는 하나라도, - 는 전부 포함, 기호가 없으면 정확히 일치.
4. locate 는 DB 를 보므로 방금 만든 파일은 updatedb 후에 보인다.
5. + 는 초과, - 는 미만이다.
