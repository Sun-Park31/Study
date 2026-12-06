# 📒 2026-12-04 | pfSense · OpenVPN(리모트 액세스) · ASA 원격 관리

> 💡 **오늘의 흐름**: VirtualBox에 pfSense ISO 설치 → 호스트 브라우저로 대시보드 접속 → CA·인증서 → OpenVPN 리모트 액세스 서버 → 클라이언트 접속 → (GNS3/시뮬레이터) ASA 웹(ASDM)·SSH 원격 관리
> 곁가지: 게이트웨이 이중화(HSRP), 방화벽 존·모드·페일오버, SSH 키, OpenSSL

---

## ⌨️ 오늘의 명령 정리

### 1. pfSense 대시보드(웹) 접속
> 오늘 실습 방식: 실습 시뮬레이터 대신 **pfSense ISO로 VirtualBox VM 구동** → **호스트 PC 브라우저**로 웹 대시보드 접속해서 전부 설정

| 단계 | 할 일 |
|---|---|
| 1 | VirtualBox에서 pfSense VM 생성 → ISO 연결 → 설치 → 재부팅 (어댑터 2개: WAN, LAN) |
| 2 | VM 화면에 뜬 **WAN/LAN IP** 확인 |
| 3 | 호스트 브라우저 → `https://[pfSense IP]` (인증서 경고 → 계속) |
| 4 | 기본 로그인 `admin` / `pfsense` |
| 5 | **Setup Wizard**: 호스트 이름·DNS → 시간대 → WAN 설정 → LAN IP → **admin 비밀번호 변경** → Reload |
| 6 | **Dashboard**: 시스템 정보(버전·Check for Updates), Interfaces 위젯(WAN/LAN IP·상태) |

### 2. pfSense 대시보드 — OpenVPN 리모트 액세스 구축 (메뉴 경로)

| 순서 | 작업 | 경로 | 포인트 |
|---|---|---|---|
| 1 | CA 생성 | System → Certificates → **Authorities** | Method: Create an internal CA → Self-signed |
| 2 | 서버 인증서 | System → Certificates → **Certificates** | ⚠️ **Certificate Type = Server Certificate** |
| 3 | VPN 사용자 + 사용자 인증서 | System → **User Manager** | Certificate 체크 → 인증서 같이 생성 / 차단만: **Lock** |
| 4 | 클라이언트 익스포트 패키지 | System → **Package Manager** → Available Packages | `openvpn-client-export` Install |
| 5 | OpenVPN 서버 | VPN → OpenVPN → **Wizards** | Local User Access / WAN / UDP 1194 / Tunnel Network ≠ LAN |
| 6 | 클라이언트 프로그램 받기 | VPN → OpenVPN → **Client Export** | 사용자별 Windows Installer / Inline .ovpn |
| 7 | 접속 테스트 | 호스트 OpenVPN GUI | 우클릭 → 연결 → 아이디/비번 → 녹색 |

| 확인 | 경로 |
|---|---|
| 접속자 목록·가상 IP·강제 종료 | Status → OpenVPN |
| 서비스 재시작 | Status → Services |
| 방화벽 로그 | Status → System Logs → Firewall |
| 방화벽 룰 | Firewall → Rules (WAN / LAN / OpenVPN 탭) → **Apply Changes** |
| 인터페이스 추가 | Interfaces → Assignments → Add → Enable |
| 라우팅 | System → Routing → **Gateways 먼저** → Static Routes |

### 3. OpenVPN 클라이언트 (Windows)
```
설정 파일 위치:   C:\Program Files\OpenVPN\config\        ← 설치 파일로 깔았을 때
                  C:\Users\[사용자]\OpenVPN\config\         ← GUI "파일 가져오기"로 넣었을 때
트레이 아이콘 우클릭 → 연결 / 끊기 / 파일 가져오기 / 로그 보기
ipconfig                         ← VPN 어댑터에 터널 IP 확인
```

### 4. ASA 원격 관리 (ASDM 웹 · SSH)
```
! 접속 허용 IP (어디서 들어올 수 있나)
http [IP] [마스크] [인터페이스이름]          ← 예: http 192.168.41.20 255.255.255.255 inside
ssh  [IP] [마스크] [인터페이스이름]          ← 예: ssh 192.168.20.20 255.255.255.255 outside

! 서비스 켜기
http server enable                          ← ASDM 웹 서버 (이름은 http지만 실제로는 HTTPS)
crypto key generate rsa modulus 2048        ← SSH 호스트 키 (조용히 끝남 → show로 확인)
ssh version 2

! 계정 + 인증 방식
enable password [비번]                      ← ASA는 secret 아님
username bunny password 1234 privilege 15
aaa authentication http console LOCAL       ← 웹(ASDM)도 로컬 계정으로
aaa authentication ssh console LOCAL        ← SSH도 로컬 계정으로 (접속 방식마다 따로!)

! 계정 지우기 (ASA는 이름까지만)
no username bunny

! ASA 정적 경로 (인터페이스 이름이 맨 앞)
route inside 192.168.41.0 255.255.255.0 5.5.5.6
```
**확인**
```
show run http / show run ssh / show run aaa / show run username
show crypto key mypubkey rsa
show route
PC 브라우저> https://[ASA IP]            ← ASDM 로그인
LNX$ ssh bunny@[ASA outside IP]
```

### 5. ASA ping 관련
```
! ASA 인터페이스 자체에 ping 허용/차단
icmp permit any outside
! ASA를 "통과하는" ping의 답장 허용 (ICMP 상태 검사)
policy-map global_policy
 class inspection_default
  inspect icmp
```

### 6. ASA 방화벽 모드
```
show firewall                    ← Firewall mode: Router / Transparent
firewall transparent             ← ⚠️ 바꾸면 설정이 초기화됨
no firewall transparent          ← 라우티드 모드로
```

### 7. L2 스위치 원격 접속 (어제 퀴즈 정답)
```
interface vlan 1                         ← 관리 IP는 SVI에
 ip address [관리 IP] [마스크]
 no shutdown
ip default-gateway [게이트웨이]          ← L2는 라우팅 못 하니까 ip route 대신
enable secret [비번]
username admin privilege 15 secret [비번]
line vty 0 4
 login local
 transport input telnet | ssh
```

### 8. 게이트웨이 이중화 (HSRP)
```
R1(config-if)# ip address 10.10.10.252 255.255.255.0
R1(config-if)# standby 1 ip 10.10.10.254          ← 가상 IP (PC 게이트웨이)
R1(config-if)# standby 1 priority 110             ← 높을수록 Active (기본 100)
R1(config-if)# standby 1 preempt                  ← 복구되면 Active 되찾기
R1(config-if)# standby 1 authentication md5 key-string [키]
R2(config-if)# ip address 10.10.10.253 255.255.255.0
R2(config-if)# standby 1 ip 10.10.10.254
show standby brief
PC> arp -a                                         ← .254 MAC = 0000.0c07.ac01
```

### 9. VTY 라인
```
line vty 0 4        ← 원격 접속 창 5개 (0,1,2,3,4)
line vty 5 15       ← 나머지 11개 (장비에 따라 0~15 = 16개)
```

### 10. SSH 키 · OpenSSL (리눅스)
```bash
ssh-keygen -t ed25519                  # 접속자: 사용자 키 생성
ssh-copy-id user@[서버]                 # 공개키를 서버 authorized_keys에 등록
chmod 700 ~/.ssh; chmod 600 ~/.ssh/id_ed25519

openssl genrsa -out server.key 2048                                   # 개인키
openssl req -new -key server.key -out server.csr                      # 인증 요청서
openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt   # 자체 서명
openssl x509 -in server.crt -text -noout                              # 인증서 읽기
openssl s_client -connect naver.com:443                               # 서버 인증서 확인
```

---

## 🧗 어려운 부분 (헤맨 기록)

### 1. OpenVPN

#### 1-1. 사용자 이름 오타 (estcamd)
- **어디서 고치나**: OpenVPN 메뉴가 아니라 **System → User Manager**
- **파일 교체 안 했는데 접속이 됨** → 설정 파일에는 **아이디·비번이 안 들어 있고** 접속할 때 입력. 인증서 이름(CN)과 사용자 이름 일치 검사(Strict User-CN Matching)도 기본은 꺼져 있음
- **파일 이름만 바꾸면 안 되는 이유**: `-config.ovpn` 안에 `.p12`, `-tls.key` **파일 이름이 적혀 있음** → 셋 다 바꾸려면 .ovpn 안의 이름도 같이(관리자 메모장 `Ctrl+H`)
- 결론: **잘 되는 건 건드리지 않기** ㅎㅎ

#### 1-2. 설치 후 생긴 파일 3개
| 파일 | 정체 |
|---|---|
| `.p12` (개인 정보 교환) | 사용자 인증서 + **개인키** + CA 인증서 |
| `-config.ovpn` | 서버 주소, UDP 1194, 암호화 방식, 위 파일 위치 |
| `-tls.key` | 서버와 공유한 HMAC 키 → 키 없는 패킷은 협상 전에 버림 |
- 다시 받을 땐 **Inline(Most Clients)** = 셋을 `.ovpn` 하나에 합친 것

### 2. pfSense

#### 2-1. LAN IP·게이트웨이 바꿨다 되돌렸는데 웹 접속 불가 (❌ 미해결 — 강사님도 넘어감)
**다시 볼 순서**
1. IP를 바꿀 때 웹 접속 방식을 **HTTP로 되돌리겠냐**는 질문에 뭐라고 답했는지 → 브라우저에서 **http / https 둘 다** 시도
2. VM 화면의 **WAN IP**가 바뀌지 않았는지 (WAN은 DHCP라 바뀔 수 있음) → 브라우저 주소와 비교
3. LAN IP로 접속한다면 **호스트가 그 LAN 대역에 붙어 있는지** (호스트 전용 어댑터 IP)
4. 들어가지면 **System → Routing → Gateways**에서 **LAN 쪽에 남은 게이트웨이** 삭제 → 게이트웨이는 WAN에만
5. **Firewall → Rules**에서 접속하려는 인터페이스에 웹(443/80) 허용 룰이 있는지 (WAN은 기본 전부 차단)

#### 2-2. `+2 more (hover)`
- hover = 마우스를 **올려두기만** 하는 것 → 숨겨진 인터페이스 IP 2개 표시 (라벨 겹침 주의!)

### 3. ASA 원격 관리

#### 3-1. ASDM 로그인 화면은 뜨는데 `Login denied` ⭐
- **원인**: `aaa authentication http console LOCAL`이 없어서 ASA가 웹 로그인을 **bunny 계정이 아니라 enable 비밀번호**로 확인 (화면의 "No enable password is set" 경고가 그 뜻)
- **해결**: `aaa authentication http console LOCAL` + `username bunny password 1234 privilege 15`
- **배운 것**: ASA는 **접속 방식마다 따로** `aaa authentication [http|ssh|telnet|serial] console LOCAL`

#### 3-2. `no username bunny password 123` → `% Invalid input`
- ASA는 **이름까지만**: `no username bunny`
- 같은 이름으로 다시 치면 **덮어쓰기** → 사실 지울 필요 없었음 (`show run username`으로 확인)

#### 3-3. `passwd`는 enable 비번이 아님
- `passwd` = 텔넷·SSH **라인 비밀번호** / enable 비번 = `enable password`

#### 3-4. `crypto key generate rsa modulus 2048` 오백년 걸림
- 큰 소수 2개를 찾는 작업이라 원래 느림 + 시뮬레이터라 더 느림
- **ASA는 끝나도 "완료" 메시지 없이 프롬프트만 돌려줌** → `show crypto key mypubkey rsa`로 확인
- 로그 `no RSA key` = 키 없어서 SSH 거부

#### 3-5. HTTPS 접속이 `Timed out`
- `http ... inside`는 **허용 목록**일 뿐 → `http server enable`로 서버를 켜야 함
- ASA가 출발지(41.x)로 **돌아갈 길**도 있어야 함 → `show route`

---

## 📖 내용 정리

### 0. 오늘 실습 환경 — 왜 VirtualBox로 바꿨나
| | 실습 시뮬레이터 (지금까지) | VirtualBox + pfSense ISO (오늘) |
|---|---|---|
| pfSense | 기능 일부만 흉내 | **진짜 pfSense** 설치 |
| 설정 방법 | 장비 창 | **호스트 브라우저 → 웹 대시보드** |
| 클라이언트 | 시뮬레이터 안 PC | **내 호스트 PC**에 OpenVPN GUI 설치 → 실제로 VPN 접속 |
- 강사님: "pfSense는 시뮬레이터로는 부족" → 패키지 설치, 인증서, 클라이언트 익스포트, 실제 VPN 접속까지 하려면 진짜 OS가 필요
- 그래서 **호스트 PC가 VPN 클라이언트** 역할 → 접속하면 호스트 네트워크가 바뀌어 줌이 끊길 수 있었던 것

### 1. VirtualBox 메모
| 항목 | 내용 |
|---|---|
| 설치 중 네트워크 끊김 경고 | 가상 네트워크 어댑터(Host-Only 등) 설치 중 잠깐 끊김 → Yes. 줌 수업·녹음 잠깐 끊길 수 있음 |
| Host-Only 어댑터 | VMware **VMnet1**과 같은 역할 (`ncpa.cpl`에서 확인) |
| NAT | VMware **VMnet8**과 같은 역할. VM은 보통 `10.0.2.15`, 게이트웨이 `10.0.2.2` |
| 브리지 | VM이 **공유기에서 직접 IP**를 받음 (호스트와 같은 대역) |
| 내부 네트워크 | VM끼리만 통신 |
| 중첩 가상화 | VM 안에서 또 VM (Vagrant·k3d를 VM 안에서 돌린 것과 비슷) |
| `.ova` | VM 설정 + 디스크를 하나로 묶은 파일. 가져오기로 복원, VMware에서도 열림 |

### 2. pfSense란
| 키워드 | 뜻 |
|---|---|
| 정체 | PC·VM에 설치하는 **방화벽 겸 라우터 운영체제** |
| 기반 | **FreeBSD** (리눅스 아님) |
| 이름 | **pf**(Packet Filter, BSD 방화벽 엔진) + Sense |
| **Netgate** | pfSense를 만드는 네트워크 장비 회사 |
| **CE** | Community Edition, 무료 오픈소스 / 유료는 **pfSense Plus** |
| 설정 | 웹 GUI (webConfigurator) — 기본 HTTPS |
| 형제 | **OPNsense** (pfSense에서 갈라져 나옴) |

#### 2-1. WAN·LAN 대역은 각각 어떻게 설정된 걸까? (노트 질문)
```
WAN (wan) -> em0 -> v4/DHCP4: 192.168.45.118/24    ← 바깥. DHCP로 자동으로 받음
LAN (lan) -> em1 -> v4: 192.168.1.1/24             ← 안쪽. 설치 기본값(고정)
```
- WAN이 `192.168.45.x`인 건 VirtualBox 어댑터가 **브리지**라서 **학원/집 공유기에서 직접 받은 것**으로 보임 (NAT였다면 `10.0.2.x`)
- LAN `192.168.1.1/24`는 pfSense 설치 시 **기본 LAN 주소**. 내부 PC는 이걸 게이트웨이로
- OpenVPN **Tunnel Network**(예: `10.10.10.0/24`)는 이 둘과 **겹치면 안 됨**

#### 2-2. WAN vs LAN
| | WAN | LAN |
|---|---|---|
| 방향 | 바깥(인터넷·상위 라우터) | 안쪽(보호 대상) |
| 기본 규칙 | 들어오는 것 **전부 차단** | 내부 → 바깥 **허용** |
| 누가 붙나 | 외부 사용자, 공격자, **VPN 접속자** | 내부 PC·서버 |
| 게이트웨이 | **있음** (상위 라우터) | **없음** (비워둠) |
- 위치: `[인터넷] ─ [라우터/공유기] ─ WAN [pfSense] LAN ─ [스위치] ─ [내부]`
- pfSense 자체도 라우터(라우팅·NAT·DHCP) → 소규모에선 라우터를 대신, 회사에선 **경계 라우터 뒤**에 방화벽

#### 2-3. pfSense 메뉴 항목별 설명
| 메뉴 | 주요 하위 항목 | 하는 일 |
|---|---|---|
| **System** | General Setup, Advanced, **Certificates**, **User Manager**, **Package Manager**, **Routing**, High Availability, Update | 장비 자체 설정, 계정, 인증서, 패키지, 라우팅 |
| **Interfaces** | Assignments, WAN, LAN, OPT1… | NIC 배정, IP 설정, 인터페이스 추가(DMZ 등) |
| **Firewall** | Aliases, **NAT**, **Rules**, Schedules, Traffic Shaper, **Virtual IPs** | 방화벽 규칙, 포트포워딩, 가상 IP(CARP) |
| **Services** | DHCP Server, DNS Resolver/Forwarder, NTP, Captive Portal, SNMP… | 네트워크 서비스 |
| **VPN** | **OpenVPN**, IPsec, L2TP (WireGuard는 패키지) | VPN 서버·클라이언트 |
| **Status** | Dashboard, **OpenVPN**, **Services**, **System Logs**, Gateways, DHCP Leases, CARP, Monitoring | 상태 확인, 로그 |
| **Diagnostics** | Ping, Traceroute, ARP Table, Routes, **Packet Capture**, States, Backup & Restore, Command Prompt | 진단 도구 |
| **Help** | 문서 링크 | |
(버전에 따라 이름이 조금 다름 — 예: 예전 "Cert. Manager" → 2.7에서 "Certificates")

### 3. 인증서와 CA

#### 3-1. 인증서 종류
| 구분 | 누가 서명 | 브라우저 | 쓰는 곳 |
|---|---|---|---|
| 자체 서명 | 나 자신 | ⚠️ 안전하지 않음 | 실습, 테스트 |
| **사설 CA** (오늘 pfSense CA) | 회사가 세운 CA | CA를 등록하면 OK | 사내, **VPN** |
| 공인 CA | DigiCert, Let's Encrypt | ✅ | 실제 서비스 |

#### 3-2. 자체 인증서는 누가 인증해?
- **아무도 안 함** → **받는 쪽이 믿기로 정하는 것**
- 공인 CA도 꼭대기(**Root CA**)는 결국 self-signed. OS·브라우저가 **미리 신뢰 목록에 넣어둬서** 믿는 것
- 그래서 사설 CA는 **상대 컴퓨터 신뢰 목록에 직접 넣어줌** → OpenVPN은 **설정 파일 안에 CA를 넣어서 배포**
- "애기 그림" 같지만: **암호화는 진짜**, **개인키 없으면 위조 불가** → "지난번 그 사람이 맞다"는 보장됨
- 같은 방식 = **SSH의 TOFU**(처음 접속 때 `yes` → `known_hosts`에 저장 → 바뀌면 `REMOTE HOST IDENTIFICATION HAS CHANGED!`)

#### 3-3. DN (Distinguished Name)
| 약자 | 뜻 |
|---|---|
| C | 국가 (KR) |
| ST | 시·도 |
| L | 도시 |
| O | 조직 |
| OU | 부서 |
| **CN** | 이름 (서버면 도메인) |

#### 3-4. OpenSSL vs 자체 인증서
- **OpenSSL = 도구 상자**(라이브러리 + `openssl` 명령) / **자체 인증서 발급 = 그 도구로 하는 일 중 하나**
- 자체 인증서는 pfSense 웹, IIS, keytool, 라우터로도 만듦
- OpenSSL을 쓰는 것: nginx, Apache, OpenVPN, curl…
- 🔐 **Heartbleed (CVE-2014-0160)**: OpenSSL 취약점으로 서버 메모리(개인키·비번) 유출 → 보안 점검 1순위가 `openssl version`
- 🐧 신뢰 목록: Rocky `/etc/pki/ca-trust/source/anchors/` + `update-ca-trust` / 윈도우 `certmgr.msc`

### 4. OpenVPN 리모트 액세스

#### 4-1. 노트 순서 ↔ PDF 순서
| 노트 | PDF |
|---|---|
| 1. 인증 설정 | CA + 서버 인증서 |
| 2. 사용자 설정 | User Manager (+ 사용자 인증서) |
| 3. 클라이언트 프로그램 배포 | Package(client-export) 설치 → Client Export |
| 4. 서버 설정 | Wizard |
| 5. 배포된 클라이언트로 접속 | OpenVPN GUI |
| 6. 확인 | Status → OpenVPN, 로그 |

#### 4-2. 위자드 주요 항목
| 항목 | 값 | 뜻 |
|---|---|---|
| Type of Server | Local User Access | pfSense 자체 계정으로 |
| Interface | **WAN** | 외부에서 접속하니까 |
| Protocol / Port | UDP / **1194** | OpenVPN 기본 |
| **Tunnel Network** | 10.10.10.0/24 | VPN 접속자가 받는 IP 대역 (**LAN과 겹치면 안 됨**) |
| Redirect IPv4 Gateway | 체크 시 | 모든 트래픽을 VPN으로 (풀 터널) / 끄면 내부망만(스플릿 터널) |
| IPv4 Local Network | 192.168.1.0/24 | VPN 접속자가 갈 수 있는 내부 대역 |
| Firewall Rule / OpenVPN Rule | 체크 | **WAN에 UDP 1194 허용**, **OpenVPN 인터페이스 any 허용** 자동 생성 |

#### 4-3. 인증 두 단계
1. **인증서**: 우리 CA가 서명한 진짜 인증서인가
2. **아이디·비번**: User Manager 계정인가
- 🔐 **Strict User-CN Matching**: 켜면 인증서 CN = 로그인 이름이어야 함 → "누가 접속했는지" 로그가 정확해짐
- 🔐 퇴사·분실 시 **인증서 폐기(Revocation)**, 계정은 **Lock**

#### 4-4. 접속 후
- 작업 표시줄 아이콘 **녹색** = 연결
- 접속자는 터널을 타고 **LAN 안에 있는 것처럼** 내부 자원 접근
- ⚠️ 접속하면 네트워크 경로가 바뀌어 **줌 등이 끊길 수 있음**

### 5. pfSense 방화벽 룰
- **인터페이스별** 탭 (WAN / LAN / OpenVPN) → 그 인터페이스로 **들어오는** 트래픽 기준
- **위에서 아래로, 처음 일치하는 룰** 적용 (ACL과 같음) → 드래그로 순서 변경
| 아이콘 | 동작 |
|---|---|
| 초록 화살표 Pass | 허용 |
| 빨간 X Block | **조용히 버림** (응답 없음) |
| Reject | 거부 + "거부했어" 응답 보냄 |
- ⚠️ **Apply Changes** 눌러야 실제 적용
- 🔐 외부엔 **Block**이 유리 (Reject는 "여기 방화벽 있음"을 알려줌 — ASA code 13과 같은 얘기)

### 6. 방화벽 존 (Zone)
| 존 | 다른 이름 | 내용 | 신뢰도 |
|---|---|---|---|
| Untrust | Outside, WAN | 인터넷 | 최저 |
| DMZ | | 외부 공개 서버 | 중간 |
| Trust | Inside, LAN | 내부 | 높음 |
| Management | | 장비 관리망 | 높음, 극소수 |
- 높은 신뢰 → 낮은 신뢰: 기본 허용 / 반대: 기본 차단 / **DMZ → 내부: 거의 차단**
| 장비 | 존 표현 |
|---|---|
| pfSense | 인터페이스 = 존 (WAN/LAN/OPT1) |
| ASA | **security-level 0~100** (outside 0, dmz 50, inside 100) |
| Cisco 라우터 | Zone-Based Firewall (`zone security`, `zone-pair`) |
| Rocky firewalld | `public`, `internal`, `trusted`, `drop` |
- 🔐 관제: **존을 넘나드는 트래픽**(DMZ 서버 → 내부 PC들) = **측면 이동** 신호

### 7. 방화벽 모드 — "라우터처럼 / 스위치처럼"
| | **라우티드 모드** (기본) | **트랜스페어런트 모드** |
|---|---|---|
| 동작 | 라우터처럼 L3 | 스위치(브리지)처럼 L2 |
| 인터페이스 대역 | **서로 달라야** 함 | **같아도** 됨 |
| 다음 인터페이스 결정 | 라우팅 테이블 | **MAC 주소 테이블** |
| 게이트웨이 역할 | ⭕ (호스트의 게이트웨이가 됨) | ❌ (라우터 홉이 아님) |
| 장점 | NAT, 라우팅, VPN 등 다 됨 | 기존 망 **IP 변경 없이 선 중간에 끼워 넣기** |
- ASA: `show firewall`, `firewall transparent` (⚠️ 모드 바꾸면 설정 초기화)

### 8. 페일오버 (Failover, 이중화)
- 장비 2대: **주(Primary/Active) + 백업(Secondary/Standby)** → 주가 죽으면 백업이 이어받음
- 노트: "라우터 두 개로 하는 느낌 (게1 쓰다가 오류 나면 게2)" ✅

| pfSense HA 구성 요소 | 역할 | 비유 |
|---|---|---|
| **CARP** | 가상 IP 공유 (주가 죽으면 백업이 가져감) | **HSRP의 가상 IP** |
| **pfsync** | 현재 연결 상태(state) 동기화 → 접속이 안 끊김 | 대화 내용 공유 |
| **XMLRPC** | 설정 동기화 (주에서 바꾸면 백업에 복사) | 설정 복붙 |
- 공식 지원은 **2대**, 서브넷마다 IP **3개**(주, 백업, CARP 가상 IP) + 별도 **Sync 인터페이스**
- ASA도 Active/Standby failover 기능이 있음

### 9. 게이트웨이 이중화 (HSRP)
- 그림의 가운데 동그라미 = **가상 라우터** (실제 장비 없음, IP .254 + 가상 MAC만)
| 역할 | 하는 일 |
|---|---|
| Active (priority 높음) | .254로 오는 트래픽 실제 처리 |
| Standby | 대기하며 Hello로 감시 → Active가 죽으면 .254·가상 MAC 인수 |
- PC는 .254만 앎 → 장애가 나도 설정 변경 없음
| 프로토콜 | 특징 |
|---|---|
| **HSRP** | 시스코 전용 |
| **VRRP** | 표준 |
| GLBP | 시스코, 두 대가 동시에 일함(부하 분산) |
| CARP | pfSense·BSD |
- 🔐 **HSRP 하이재킹**: priority 255 가짜 Hello → 트래픽 가로채기 → **인증** 필요

### 10. 방화벽은 ping이 안 돼?
**ASA**
- 기본 정책은 **ICMP를 상태 검사(inspect)하지 않음** → 안쪽 → 바깥 ping은 나가도 **답장이 막힘** → `inspect icmp` 또는 outside ACL로 echo-reply 허용
- ASA는 **ping이 들어온 그 인터페이스만 응답** → inside PC에서 **outside 인터페이스 IP**로 ping 불가 (설계상)
- ASA 자신으로 오는 ping은 `icmp permit/deny`로 제어

**pfSense**
- WAN은 기본 전부 차단 → **WAN으로 오는 ping도 막힘** / LAN은 허용

🔐 "ping 안 됨" = 고장이 아니라 **의도된 보안 기본값**인 경우가 많음

### 11. 방화벽 원격 접속 방식
| 방식 | ASA | 비고 |
|---|---|---|
| 콘솔 케이블 | ⭕ | `aaa authentication serial console LOCAL` |
| **텔넷** | inside 등 ⭕ / **가장 낮은 보안 레벨(outside) ❌** | VPN 터널 안에서만 outside 텔넷 가능 |
| **SSH** | **outside 포함** ⭕ | 키 + `aaa ... ssh` + 허용 IP |
| **ASDM(웹)** | ⭕ **HTTPS만** | `http server enable` |
- 공통: **허용 IP 목록**(`http`/`ssh`/`telnet` 줄) + **인증 방식**(`aaa authentication`) + **계정**(`username`)

#### "방화벽은 http 싫어함, https만 좋아함"
- ASA ASDM은 **HTTPS로만** 동작 — `http server enable`은 이름만 http
- `http redirect [인터페이스] 80` → HTTP로 오면 HTTPS로 넘겨줌 (`http ?`에 보였던 redirect)
- pfSense 대시보드도 기본 HTTPS (IP를 바꿀 때 HTTP로 되돌릴지 물어봄)
- 🔐 관리 화면을 평문 HTTP로 열면 **아이디·비번이 패킷에 그대로** 보임 → 장비들이 HTTPS를 강제하는 이유

### 12. SSH 키는 누가 만들어?
| 키 | 누가 | 용도 | 저장 |
|---|---|---|---|
| **호스트 키** | **피접속자(서버)** — 리눅스는 설치 시 자동, 시스코는 `crypto key generate rsa` | "이 서버가 진짜다" | 접속자 `~/.ssh/known_hosts` |
| **사용자 키** | **접속자** — `ssh-keygen` (선택) | 비번 대신 로그인 | 서버 `~/.ssh/authorized_keys` |
- RSA 키 생성이 느린 이유: 300자리 넘는 **소수 2개 찾기** / ed25519는 짧고 빠름
- 🔐 공격자가 `authorized_keys`에 자기 키 추가 = **지속성(Persistence)** → 침해 분석 시 수정 시각 확인

### 13. VTY 라인
- `line vty 0 4` = 0,1,2,3,4 → **5개** (원격 접속 동시 5명)
- `line vty 0 9` = **10개**, `0 15` = **16개** → **끝 번호 + 1**
- 시스코 장비는 보통 `vty 0 4`와 `vty 5 15`로 나뉘어 보임 → **둘 다** 설정해야 빈틈 없음

### 14. 왜 실습 망은 느리고 인터넷은 빠를까
| 실습 | 인터넷 |
|---|---|
| 장비 수십 대를 PC 한 대가 소프트웨어로 흉내 | 장비마다 전용 칩(ASIC), TCAM |
| 처음 지날 때마다 ARP | 광케이블(서울↔부산 ≈ 2ms), CDN, DNS·브라우저 캐시, HTTP/2·3 |
```bash
traceroute naver.com
curl -o /dev/null -s -w "DNS:%{time_namelookup} 연결:%{time_connect} TLS:%{time_appconnect} 전체:%{time_total}\n" https://www.naver.com
```
