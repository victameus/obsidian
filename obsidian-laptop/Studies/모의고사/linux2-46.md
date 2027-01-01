# Day 46 · 인터넷 서비스와 파일 공유

![메일이 전달되는 길](img/l46.svg)

![NFS 와 Samba](img/m46.svg)

## 웹과 브라우저

| 항목 | 예 |
|---|---|
| 그래픽 브라우저 | 파이어폭스, 크롬, 오페라, 컨커러 |
| 텍스트 브라우저 | lynx, w3m, links |
| 엔진 | 게코(파이어폭스), 블링크(크롬), 웹킷(사파리) |

## 메일

| 구분 | 하는 일 | 예 |
|---|---|---|
| MTA | 서버끼리 전송 | sendmail, postfix, exim |
| MDA | 우편함에 넣기 | procmail |
| MUA | 사용자가 읽고 쓰기 | 썬더버드, evolution, mutt, pine |

## NFS

| 명령, 파일 | 뜻 |
|---|---|
| /etc/exports | 공유 설정. 예: /data 192.168.0.0/24(rw,sync) |
| exportfs -ra | 설정 다시 적용 |
| showmount -e 서버 | 공유 목록 보기 |
| mount -t nfs 서버:/data /mnt | 연결 |
| no_root_squash | 클라이언트 root 를 그대로 root 로 인정 |
| root_squash | root 를 일반 계정으로 바꿈 (기본) |

## Samba

| 명령, 파일 | 뜻 |
|---|---|
| /etc/samba/smb.conf | 설정 (workgroup, path, writable) |
| smbpasswd -a kim | 사용자 추가 |
| smbclient -L 서버 | 공유 목록 |
| mount -t cifs //서버/data /mnt | 연결 |
| testparm | 설정 문법 검사 |

- NFS 는 주로 유닉스끼리, Samba 는 윈도우와 공유할 때 쓴다.

## 풀어서 이해하기

- 메일은 보내는 길(SMTP)과 읽는 길(POP3, IMAP)이 다르다. 그래서 받기는 되는데 보내기만 안 되는 일이 생긴다.
- NFS 는 UID 숫자로 사용자를 구분한다. 두 컴퓨터의 UID 가 다르면 남의 파일처럼 보인다.
- root_squash 는 클라이언트의 root 를 힘없는 계정으로 바꾸는 안전장치다. 꼭 필요할 때만 no_root_squash 를 쓴다.
- /etc/exports 에서 주소와 괄호 사이에 공백을 두면 뜻이 달라진다. `host(rw)` 는 그 호스트에 rw, `host (rw)` 는 모두에게 rw 다.

## NFS 설정부터 연결까지

| 순서 | 서버 | 클라이언트 |
|---|---|---|
| 1 | dnf install nfs-utils | dnf install nfs-utils |
| 2 | /etc/exports 작성 | showmount -e 서버 |
| 3 | systemctl enable --now nfs-server | mkdir /mnt/data |
| 4 | exportfs -ra | mount -t nfs 서버:/data /mnt/data |
| 5 | 방화벽에서 nfs 허용 | fstab 에 _netdev 로 추가 |

| exports 옵션 | 뜻 |
|---|---|
| rw / ro | 읽기쓰기 / 읽기만 |
| sync / async | 디스크에 쓴 뒤 응답 / 먼저 응답 |
| root_squash | root 를 nobody 로 바꿈 (기본) |
| all_squash | 모든 사용자를 nobody 로 |
| anonuid=1000 | nobody 대신 쓸 UID |

## Samba 공유 만들기

1. smb.conf 에 공유를 적고 `testparm` 으로 검사한다.
2. 리눅스 계정을 만들고 `smbpasswd -a kim` 으로 삼바 암호를 따로 정한다.
3. `systemctl enable --now smb nmb`
4. 윈도우 탐색기에서 `\\서버\data` 로 접속한다.

| 항목 | 뜻 |
|---|---|
| path | 공유할 디렉토리 |
| writable = yes | 쓰기 허용 (read only = no 와 같음) |
| valid users | 접속할 사용자. @dev 는 그룹 |
| browseable = no | 목록에서 숨김 |
| guest ok = yes | 암호 없이 허용 |

## 메일 주소의 길

kim@example.com 으로 보낼 때: 내 MUA → 내 MTA(25) → DNS 에서 example.com 의 MX 조회 → 상대 MTA → MDA 가 우편함에 저장 → 상대가 IMAP(143) 이나 POP3(110) 로 읽기.

| 파일 (sendmail) | 내용 |
|---|---|
| /etc/mail/sendmail.cf | 기본 설정 |
| /etc/mail/access | 허용, 거부 목록 |
| /etc/aliases | 별명. newaliases 로 적용 |
| /var/spool/mail | 받은 메일 |
| /var/spool/mqueue | 보낼 메일 대기열 (mailq 로 보기) |
| ~/.forward | 개인 전달 주소 |

## 터미널에서 해 보기

실제로 실행한 결과다. 명령을 먼저 읽고 결과를 예상해 본 뒤 확인하자.

**1.** NFS 공유 두 줄. 주소와 괄호 사이에 공백이 없다

```
$ printf '/data 192.168.0.0/24(rw,sync,root_squash)\n/pub *(ro)\n' > exports; cat exports
/data 192.168.0.0/24(rw,sync,root_squash)
/pub *(ro)
```

**2.** Samba 공유 하나의 기본 설정

```
$ printf '[global]\n workgroup = HOME\n security = user\n[data]\n path = /data\n writable = yes\n valid users = kim\n' > smb.conf; grep -A3 '^\[data' smb.conf
[data]
 path = /data
 writable = yes
 valid users = kim
```

**3.** 지메일의 메일 서버 목록(MX)이다

```
$ host -t MX gmail.com 2>/dev/null | sort | head -2
gmail.com mail is handled by 10 alt1.gmail-smtp-in.l.google.com.
gmail.com mail is handled by 20 alt2.gmail-smtp-in.l.google.com.
```

## 바로 답하기

답을 가리고 말해 본 뒤 펼친다.

1. NFS 공유 디렉토리를 적는 파일
2. Samba 설정 파일
3. NFS 설정 다시 적용하기
4. 원격 서버의 NFS 공유 목록 보기
5. NFS 연결하기

<details><summary>답 보기</summary>

1. `/etc/exports`
2. `/etc/samba/smb.conf`
3. `exportfs -ra`
4. `showmount -e host`
5. `mount -t nfs host:/data /mnt`

</details>

6. 윈도우 공유 연결하기
7. Samba 사용자 더하기
8. Samba 설정 문법 검사하기

<details><summary>답 보기</summary>

6. `mount -t cifs //host/data /mnt`
7. `smbpasswd -a kim`
8. `testparm`

</details>

## 기출 스타일 10문제

1. NFS 서버의 공유 디렉토리를 적는 파일은?
   ① /etc/exports ② /etc/samba/smb.conf ③ /etc/nfs.allow ④ /etc/fstab
2. 원격 NFS 서버가 공유한 목록을 보는 명령은?
   ① exportfs -ra 서버 ② mount -t nfs 서버 ③ showmount -e 서버 ④ smbclient -L 서버
3. 메일 서버 사이에서 메일을 전달하는 프로그램은?
   ① MUA ② MDA ③ MTA ④ MIME
4. 터미널에서 쓰는 텍스트 웹 브라우저는?
   ① mutt ② evolution ③ konqueror ④ lynx
5. 리눅스와 윈도우 사이에 파일과 프린터를 공유하게 하는 프로그램은?
   ① Samba ② NFS ③ vsftpd ④ LDAP
6. Samba 공유에서 dev 그룹만 접속하게 하는 설정은?
   ① write list = dev ② hosts allow = dev ③ valid users = @dev ④ guest ok = dev
7. 보내려고 기다리는 메일을 확인하는 명령은?
   ① mailq ② postmap ③ mail ④ newaliases
8. /etc/aliases 를 고친 뒤 적용하는 명령은?
   ① sendmail -bd ② mailq ③ newaliases ④ makemap
9. NFS 에서 클라이언트의 모든 사용자를 익명 계정으로 바꾸는 옵션은?
   ① no_root_squash ② root_squash ③ all_squash ④ secure
10. 리눅스 사용자에게 Samba 접속용 암호를 따로 만들어 주는 명령은?
   ① testparm ② smbclient -L ③ passwd ④ smbpasswd -a

## 외부 자료

- [Samba smb.conf 설명서](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [위키백과: 네트워크 파일 시스템](https://ko.wikipedia.org/wiki/%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC_%ED%8C%8C%EC%9D%BC_%EC%8B%9C%EC%8A%A4%ED%85%9C)
- [exports 설명서](https://man7.org/linux/man-pages/man5/exports.5.html)
- [nfs 설명서](https://man7.org/linux/man-pages/man5/nfs.5.html)
- [유튜브에서 강의 찾기](https://www.youtube.com/results?search_query=%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0%202%EA%B8%89%20%EC%9D%B8%ED%84%B0%EB%84%B7%20%EC%84%9C%EB%B9%84%EC%8A%A4%EC%99%80%20%ED%8C%8C%EC%9D%BC%20%EA%B3%B5%EC%9C%A0)

---

정답: 1 ① 2 ③ 3 ③ 4 ④ 5 ① 6 ③ 7 ① 8 ③ 9 ③ 10 ④

1. 고친 뒤 exportfs -ra 로 적용한다.
2. smbclient -L 은 Samba 용.
3. sendmail 과 postfix 가 대표적이다.
4. mutt 는 텍스트 메일 프로그램이다.
5. SMB/CIFS 프로토콜을 쓴다.
6. 골뱅이가 그룹을 뜻한다.
7. 대기열은 /var/spool/mqueue.
8. 데이터베이스 파일로 바꿔 준다.
9. 누구나 쓰는 공용 디렉토리에 알맞다.
10. 리눅스 암호와 별개로 관리된다.
