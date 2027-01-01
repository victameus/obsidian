# Day 55 · 회독 1. 권한과 계정

![SetUID 가 걸린 4755](img/l04.svg)

![sudoers 한 줄 읽기](img/m10.svg)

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

## 모의 시나리오

**상황.** 개발팀 kim, lee 와 외부 인턴 park 가 있다. /srv/team 은 팀원만 쓰고, park 는 report.txt 만 읽어야 한다.

| 단계 | 명령 | 까닭 |
|---|---|---|
| 1 | groupadd dev; usermod -aG dev kim; usermod -aG dev lee | 팀원 묶기 |
| 2 | mkdir /srv/team; chgrp dev /srv/team; chmod 3770 /srv/team | 공유, 상속, 보호 |
| 3 | setfacl -m u:park:x /srv/team | 안으로 지나갈 수 있게 |
| 4 | setfacl -m u:park:r /srv/team/report.txt | 파일 하나만 읽기 |

3번의 x 만 주면 목록은 볼 수 없고 이름을 아는 파일에만 접근할 수 있다.

## 헷갈림 해소 표

| 질문 | 답 |
|---|---|
| 소유자가 root 이고 644 인 파일을 내 디렉토리에서 지울 수 있나 | 있다. 디렉토리가 내 것이므로 |
| chmod 777 dir 만 하면 안의 파일도 777 인가 | 아니다. -R 이 필요 |
| root 는 chattr +i 파일을 고칠 수 있나 | 속성을 풀기 전에는 안 됨 |
| 그룹에 넣었는데 적용이 안 된다 | 다시 로그인 |

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** 팀 디렉토리를 만든다. 3770 이라 그룹을 물려받고 남의 파일은 못 지운다

```
$ groupadd dev; useradd kim; useradd lee; usermod -aG dev kim; usermod -aG dev lee; mkdir -m 3770 /srv/team; chgrp dev /srv/team; ls -ld /srv/team
drwxrws--T 2 root dev 4096 Jan  1 16:34 /srv/team
```

**2.** umask 007 로 만든 파일은 팀원도 쓸 수 있다

```
$ su kim -c 'umask 007; echo k > /srv/team/k'; ls -l /srv/team
total 4
-rw-rw---- 1 kim dev 2 Jan  1 16:34 k
```

**3.** lee 는 내용을 더할 수 있지만 지우지는 못한다

```
$ su lee -c 'cat /srv/team/k; echo more >> /srv/team/k; rm -f /srv/team/k' 2>&1
k
rm: cannot remove '/srv/team/k': Operation not permitted
```

**4.** 만든 사람은 지울 수 있다

```
$ su kim -c 'rm /srv/team/k && echo 주인은 삭제 가능'
주인은 삭제 가능
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. 공동 디렉토리에서 새 파일이 그룹을 물려받게 하기
2. 공동 디렉토리에서 남의 파일을 못 지우게 하기
3. kim 을 dev 보조 그룹에 더하기
4. 새 파일을 같은 그룹도 쓸 수 있게 하기
5. 실행하는 동안 소유자 권한을 빌려주기

<details><summary>답 보기</summary>

1. `chmod g+s team`
2. `chmod +t team`
3. `usermod -aG dev kim`
4. `umask 002`
5. `chmod u+s prog`

</details>

6. 한 사람에게만 읽기를 더 주기

<details><summary>답 보기</summary>

6. `setfacl -m u:lee:r a`

</details>

## 기출 스타일 8문제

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
6. 디렉토리에 x 권한만 있고 r 이 없으면?
   ① 아무것도 할 수 없다 ② 이름을 아는 파일에는 접근할 수 있지만 목록은 볼 수 없다 ③ 목록만 볼 수 있다 ④ 파일을 만들 수 있다
7. 내 디렉토리에 root 소유의 644 파일이 있을 때 일반 사용자인 내가 할 수 있는 것은?
   ① 삭제 ② 내용 수정 ③ 권한 변경 ④ 소유자 변경
8. 팀 디렉토리 전체는 막고 파일 하나만 외부 사용자에게 읽게 하려면 파일의 ACL 외에 필요한 것은?
   ① 파일의 SetUID ② 상위 디렉토리에 그 사용자의 x 권한 ③ 디렉토리의 777 권한 ④ 그 사용자의 root 권한

## 외부 자료

- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EA%B6%8C%ED%95%9C%EA%B3%BC%20%EA%B3%84%EC%A0%95)

---

정답: 1 ② 2 ④ 3 ② 4 ② 5 ③ 6 ② 7 ① 8 ②

1. 기존 그룹을 유지하려면 -aG 를 쓴다.
2. 이름을 찾을 수 없어 inode 에 기록된 번호가 그대로 보인다.
3. -U 는 해제, 소문자 -l 은 이름 변경.
4. 2000 은 SetGID. 그룹 실행 권한이 있으므로 소문자 s.
5. 권한은 -rwsr-xr-x.
6. 들어가고 지나가는 권한이 x 다.
7. 삭제는 디렉토리 권한으로 결정된다.
8. 경로를 지나갈 수 있어야 파일에 닿는다.
