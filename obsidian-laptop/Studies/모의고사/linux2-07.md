# Day 7 · 1주차 정리와 파일 속성

## chattr, lsattr

| 명령 | 뜻 |
|---|---|
| chattr +i file | 수정, 삭제, 이름 변경 금지 (root 도) |
| chattr +a file | 추가만 가능 (로그 보호) |
| chattr -i file | 해제 |
| lsattr file | 속성 보기 |

## ACL

| 명령 | 뜻 |
|---|---|
| getfacl file | ACL 보기 |
| setfacl -m u:kim:rw file | kim 에게 rw |
| setfacl -m g:dev:r file | dev 그룹에 r |
| setfacl -x u:kim file | kim 항목 제거 |
| setfacl -b file | 모두 제거 |

- ACL 이 있으면 ls -l 권한 끝에 + 가 붙는다.

## 1주차 헷갈리는 짝

| 짝 | 구분 |
|---|---|
| chmod / chown / chgrp | 권한 / 소유자 / 그룹 |
| s / S | 실행 권한 있음 / 없음 |
| -mtime -7 / +7 | 이내 / 이전 |
| mtime / ctime | 내용 / inode |
| which / whereis | 실행 파일 / 매뉴얼까지 |
| df / du | 파일시스템 / 디렉토리 |

## 기출 스타일 5문제

1. root 도 지울 수 없게 파일을 잠그는 명령은?
   ① chmod 000 file ② lsattr -i file ③ chattr +a file ④ chattr +i file
2. 파일에 내용을 덧붙이는 것만 허용하는 속성은?
   ① i ② a ③ t ④ s
3. ls -l 권한 표시 끝에 + 가 붙어 있다면?
   ① 읽기 전용이다 ② ACL 이 설정되어 있다 ③ 파일이 압축되어 있다 ④ SetUID 가 설정되어 있다
4. 사용자 kim 에게만 읽기와 쓰기를 추가로 허용하는 명령은?
   ① chmod kim+rw file ② getfacl -m kim:rw file ③ setfacl -m u:kim:rw file ④ setfacl -x u:kim:rw file
5. 파일에 걸린 chattr 속성을 확인하는 명령은?
   ① ls -Z ② getfacl ③ lsattr ④ stat -f

---

정답: 1 ④ 2 ② 3 ② 4 ③ 5 ③

1. i 는 immutable. chmod 000 은 root 에게 통하지 않는다.
2. chattr +a. 로그 파일 보호에 쓴다.
3. getfacl 로 확인한다.
4. -m 은 수정, -x 는 제거.
5. chattr 로 바꾸고 lsattr 로 본다.
