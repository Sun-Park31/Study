# 2026-12-24 (수) · 웹 AES 복호화 · Redis 권한 상승 · Momentum 머신

> CTF 분석 — VulnHub **Momentum** 머신을 정찰부터 루트 플래그까지. 핵심 주제는 **클라이언트측 AES 복호화(쿠키)** 와 **Redis에 평문 저장된 비밀번호를 이용한 권한 상승**.

**환경**: 공격자(칼리) `192.168.56.71` / 타겟(Momentum) `192.168.56.108`

---

## 1. 명령어 정리

### 1-1. 정찰
| 명령어 | 의미 |
|---|---|
| `sudo nmap -sn 192.168.56.0/24` | 호스트 발견 |
| `sudo nmap -A -p- 192.168.56.108` | 전체 포트 + 서비스·OS 탐지 |
| `dirb http://192.168.56.108` | 웹 디렉터리 탐색 |
| `sudo gobuster dir -u http://192.168.56.108 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt` | 디렉터리 무차별 탐색(더 큰 워드리스트) |

### 1-2. 로컬 정찰 (셸 획득 후)
| 명령어 | 의미 |
|---|---|
| `ls` / `pwd` / `cat user.txt` | 기본 탐색·플래그 확인 |
| `ps` / `ps -h` / `ps -ely` / `ps ax` | 실행 중인 프로세스 확인 |
| `ps ax \| grep 6379` | 특정 포트/프로세스 찾기 |
| `ss -tulnp` | 열린 포트·서비스 확인 (로컬 전용 서비스까지) |

### 1-3. SSH 접속 & 권한 상승
| 명령어 | 의미 |
|---|---|
| `ssh auxerre@192.168.56.108` | SSH 로그인 |
| `su root` | root 전환 (비번 알면) |

### 1-4. Redis 명령어 (`redis-cli`)
| 명령어 | 의미 |
|---|---|
| `redis-cli` | Redis 접속 (기본 127.0.0.1:6379) |
| `KEYS *` | 저장된 모든 키 조회 |
| `GET 키` | 키의 값 조회 |
| `SET 키 "값"` | 키-값 저장 |
| `DEL 키` | 키 삭제 |
| `EXISTS 키` | 키 존재 여부 (1=있음, 0=없음) |

---

## 2. 어려운 부분 (이번에 새로 이해가 필요했던 것)

### 2-1. 쿠키가 암호문이었다 — CryptoJS AES
`opus-details.php` 접속 시 생기는 쿠키값이 `U2FsdGVkX1...` 로 시작.
→ 이 모양은 **CryptoJS가 AES 암호화할 때 붙이는 표식**이에요. base64로 풀면 앞에 **`Salted__`** 가 나와요. "암호화된 쿠키구나 → 키만 찾으면 복호화된다"를 생김새로 알아채는 게 핵심.
→ 키는 어디에? **웹 소스(`/js/main.js`)의 주석**에 그대로 있었음 (아래 4단계).

### 2-2. nmap엔 안 보이던 Redis (오늘의 핵심 교훈)
외부에서 `nmap -p-`를 돌렸을 때는 **22·80만** 열려 있었고 Redis(6379)는 **안 보였음**.
→ 셸을 잡고 들어가서 `ss -tulnp`를 보니 Redis가 **`127.0.0.1:6379`(자기 자신)에게만** 서비스 중이었음. 로컬 전용이라 외부 스캔에 안 잡힌 것.
→ **교훈**: 외부 포트 스캔이 전부가 아님. **셸을 잡은 뒤 내부에서 다시 정찰**(`ss`, `ps`)해야 로컬 전용 서비스가 보임. 권한 상승의 단서가 거기 있었음.

### 2-3. su 비밀번호 — 어느 계정 것인지
SSH로 들어온 `auxerre` 비번(`auxerre-alienum##`)으로 `su root`를 하면 당연히 실패(`Authentication failure`).
→ root 비번은 따로 — **Redis에 평문으로 저장된 `rootpass`**(`m0mentum-alienum##`)가 root 비번이었음. "어느 비번이 어느 계정 것인지" 구분이 포인트.

---

## 3. 내용 정리

### 3-1. [메모] 개발자도구(F12)로 쿠키 확인
브라우저 **F12 → 저장소(Storage) → Cookies**에서 사이트가 설정한 쿠키값을 볼 수 있음. 웹 분석의 기본 — 세션·인증 정보가 쿠키에 담기므로 공격자도 진단자도 제일 먼저 보는 곳.

### 3-2. [메모] Redis란?
- **Redis** = **RE**mote **DI**ctionary **S**erver (원격 딕셔너리 서버)
- 일반 DB(MariaDB 등)와 달리 **데이터를 메모리에 저장** → 매우 빠름
- 보통 **DB와 클라이언트 사이에서 캐시**, 또는 **메시지 브로커** 역할을 함
- 키-값(key-value) 구조 — `SET`/`GET`/`DEL`/`KEYS` 로 다룸

### 3-3. 클라이언트측 암호화의 함정 (AES)
웹이 쿠키를 AES로 암호화해 "안전해 보이게" 했지만, **복호화 키(`SecretPassphraseMomentum`)를 클라이언트가 받는 JS 파일에 그대로** 넣어뒀음.
→ 브라우저로 내려오는 코드(`main.js`)는 **누구나 볼 수 있음**. 키가 거기 있으면 암호화는 무의미.
→ 어제 Earth의 XOR, Breakout의 brainfuck과 같은 패턴 — "숨기면 안전(security through obscurity)"의 실패.

### 3-4. 암호문 생김새로 종류 간파 (이번 주 반복 주제)
| 생김새 | 종류 |
|---|---|
| `U2FsdGVkX1...` | CryptoJS AES (base64 풀면 `Salted__`) |
| 끝에 `=`, 영숫자+`/`+`+` | base64 |
| `+`, `>`, `<`, `.`, `-` 덩어리 | brainfuck |
| hex(0-9a-f)만 | 16진수 인코딩 |

---

## 4. 🗿 Momentum 머신 전체 공략 (워크스루)

### 1단계 — 정찰
1. `nmap -A -p-` → **22(SSH, OpenSSH 7.9p1)** + **80(HTTP, Apache 2.4.38)** 만 열림
2. `gobuster` → `/img`, `/css`, `/manual`, `/js`, `/server-status`(403) 발견

### 2단계 — 웹 분석 (단서 수집)
3. 웹사이트(Momentum, 천사 이미지 갤러리)에서 `opus-details.php?id=` 구조 확인
4. **`/js/main.js` 소스**에 결정적 단서 (주석):
   ```js
   var CryptoJS = require("crypto-js");
   var decrypted = CryptoJS.AES.decrypt(encrypted, "SecretPassphraseMomentum");
   console.log(decrypted.toString(CryptoJS.enc.Utf8));
   ```
   → AES 복호화 로직 + **키 `SecretPassphraseMomentum`** 노출
5. **F12 → Cookies**에서 암호화된 쿠키값 `U2FsdGVkX1...` 확보

### 3단계 — AES 복호화
6. 온라인 AES 복호화 도구(browserling)에 쿠키값 입력, 키 `SecretPassphraseMomentum` → 복호화 결과 **`auxerre-alienum##`** (SSH 자격증명)

### 4단계 — 침투 (SSH)
7. `ssh auxerre@192.168.56.108` / 비번 `auxerre-alienum##` → 로그인 성공
8. `cat user.txt` → **user flag `84157165c30ad34d18945b647ec7f647`**

### 5단계 — 로컬 정찰 (권한 상승 단서)
9. `ps ax`, `ss -tulnp` → 외부엔 안 보이던 **`redis-server 127.0.0.1:6379`**(로컬 전용) 발견
10. `ps ax | grep 6379`로 redis 프로세스 확인

### 6단계 — 권한 상승 (Redis)
11. `redis-cli` 접속 → `KEYS *` → **`rootpass`** 키 발견 → `GET rootpass` → **`m0mentum-alienum##`**
12. `su root` + 비번 `m0mentum-alienum##` → **root 획득**
13. `cat /root/root.txt` → **root flag `658ff660fdac0b079ea78238e5996e40`** (by alienum with <3) 🚩

---

## 5. 🛡️ 보안 관점

- **클라이언트측 암호화 금지 (진단)**: 복호화 키를 브라우저에 내려주는 JS에 두면 암호화가 무의미. 민감 데이터는 **서버측에서** 처리하고, 쿠키에는 예측 불가능한 세션 토큰만 담아야 함. → 웹 취약점 진단의 "민감정보 클라이언트 노출" 항목.
- **Redis 인증 미설정 (진단/관제)**: Redis가 **인증 없이**(기본값) 돌고 있었고, 거기에 **비밀번호를 평문 저장**한 게 치명적. 진단 시 `requirepass` 설정 여부, `bind` 주소, 민감정보 저장 여부를 점검. 관제 시엔 redis에 대한 비정상 접근을 감시.
- **로컬 전용 서비스도 위험**: Redis를 `127.0.0.1`에만 묶어둬서 외부 노출은 막았지만, **셸을 잡힌 순간** 로컬 전용 서비스가 권한 상승 통로가 됨. "내부도 신뢰하지 말라"(제로 트러스트)의 사례.
- **비밀번호 재사용/평문 저장**: `auxerre-alienum##`, `m0mentum-alienum##`처럼 패턴이 비슷한 비번 + 평문 저장이 겹쳐 뚫림. 자격증명은 해시로, 서비스마다 다르게.
- **셸 획득 후 내부 정찰의 중요성 (모의해킹)**: `ss -tulnp`, `ps ax`로 로컬 전용 서비스를 찾는 게 권한 상승의 출발점. 외부 스캔 결과만 믿으면 놓침.

---

## 6. 이번 주 CTF 권한 상승 루트 비교
| 머신 | 자격증명 은닉 | 침투 | 권한 상승 |
|---|---|---|---|
| Earth (12/22) | XOR 암호 | 웹 admin RCE | SUID 바이너리 |
| Breakout (12/23) | brainfuck | Usermin 로그인 | capability(tar) |
| **Momentum (12/24)** | **CryptoJS AES(쿠키)** | **SSH** | **Redis 평문 비번** |

→ 세 머신 모두 **"자격증명을 어딘가에 숨겨두고(암호화/난독화) → 그걸 찾아 복호화 → 접속 → 로컬 단서로 권한 상승"** 이라는 같은 뼈대. 숨기는 방식(XOR/brainfuck/AES)과 권한 상승 경로(SUID/capability/Redis)만 다름.
