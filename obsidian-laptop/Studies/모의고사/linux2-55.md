# Day 55 · 회독 1. 권한과 계정

## 오늘 할 일

- 무료 CBT 1회분 (100분), 틀린 문제를 오답노트에 정리.

## 빈출 정리

| 묻는 것 | 답 |
|---|---|
| SetUID 걸기 | chmod u+s, 4755 |
| SetGID 디렉토리 | chmod g+s, 2775 |
| Sticky bit | chmod o+t, 1777 |
| 하위까지 소유자 변경 | chown -R kim:dev dir |
| umask 확인 (기호로) | umask -S |
| 계정 잠그기 | usermod -L, passwd -l |
| 암호 기간 보기 | chage -l |
| 보조 그룹 추가 | usermod -aG |
| 홈까지 삭제 | userdel -r |
| sudo 편집 | visudo |

## 함정

| 함정 | 바른 내용 |
|---|---|
| usermod -G 만 쓰기 | 기존 보조 그룹이 모두 빠진다. -a 를 함께 |
| 대문자 S, T | 실행 권한이 없다는 표시 |
| chmod -R 755 | 일반 파일에도 실행 권한이 붙는다 |
| userdel 후 파일 | 소유자가 숫자(UID)로 보인다 |
| UID 0 계정 | 이름이 달라도 root 권한 |

## 기출 스타일 5문제

1. usermod -G dev kim 을 실행했을 때 생길 수 있는 문제는?
   ① kim 의 홈 디렉토리가 바뀐다 ② kim 이 원래 속한 다른 보조 그룹에서 빠진다 ③ kim 의 기본 그룹이 사라진다 ④ dev 그룹이 삭제된다
2. 삭제된 계정이 갖고 있던 파일을 ls -l 로 보면 소유자 칸에 무엇이 나오는가?
   ① nobody ② root ③ 빈칸 ④ UID 숫자
3. 사용자 계정을 잠그는 명령은?
   ① usermod -l kim ② usermod -L kim ③ chage -l kim ④ usermod -U kim
4. chmod 2775 로 만든 디렉토리의 권한 표시는?
   ① drwsrwxr-x ② drwxrwsr-x ③ drwxrwxr-t ④ drwxrwSr-x
5. 일반 사용자가 passwd 로 자기 암호를 바꿀 수 있는 이유는?
   ① Sticky bit 가 걸려 있다 ② /etc/shadow 를 누구나 쓸 수 있다 ③ /usr/bin/passwd 에 SetUID 가 있어 root 권한으로 실행된다 ④ 모든 사용자가 wheel 그룹이다

---

정답: 1 ② 2 ④ 3 ② 4 ② 5 ③

1. 기존 그룹을 유지하려면 -aG 를 쓴다.
2. 이름을 찾을 수 없어 inode 에 기록된 번호가 그대로 보인다.
3. -U 는 해제, 소문자 -l 은 이름 변경.
4. 2000 은 SetGID. 그룹 실행 권한이 있으므로 소문자 s.
5. 권한은 -rwsr-xr-x.
