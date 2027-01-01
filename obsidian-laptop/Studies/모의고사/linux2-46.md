# Day 46 · 인터넷 서비스와 파일 공유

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

## 기출 스타일 5문제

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

---

정답: 1 ① 2 ③ 3 ③ 4 ④ 5 ①

1. 고친 뒤 exportfs -ra 로 적용한다.
2. smbclient -L 은 Samba 용.
3. sendmail 과 postfix 가 대표적이다.
4. mutt 는 텍스트 메일 프로그램이다.
5. SMB/CIFS 프로토콜을 쓴다.
