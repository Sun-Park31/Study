# 📅 2026-12-07 수업 노트 — ASA ACL · 라우팅 재분배 · HSRP · 포트 시큐리티 · NAT/PAT · 루프백

> 오늘 한 줄 요약: **"에러가 안 나도 틀릴 수 있다"**를 세 번 체험한 날 😂 (`extend`, `WORD`, `network 5.5.5.0`)

---

## 🧰 명령어 정리

### 1. ASA 방화벽 ACL

```
ciscoasa(config)# access-list 100 extended permit tcp host 10.10.10.10 host 172.16.100.10
ciscoasa(config)# access-group 100 in interface outside
ciscoasa# show nameif                  ← 물리 포트 ↔ 이름(inside/outside) 매칭 확인
ciscoasa# show run access-group        ← ACL이 어디에 붙었는지
ciscoasa# show access-list 100         ← 규칙 + hitcnt(몇 번 걸렸는지)
ciscoasa# show conn                    ← 현재 맺어진 세션(상태 테이블)
```

| 구분 | 라우터(IOS) | ASA |
|---|---|---|
| ACL 종류 | 번호 범위로 구분 (1~99 standard, 100~199 extended) | 번호도 **이름** 취급 → `extended` / `standard` 직접 적기 |
| 대역 표기 | 와일드카드 `0.0.0.255` | 서브넷 마스크 `255.255.255.0` |
| 적용 | 인터페이스 안에서 `ip access-group 100 in` | 전역에서 `access-group 100 in interface outside` |
| 인터페이스 지정 | 물리 포트 | **nameif**(inside / outside / dmz) |

### 2. 스태틱 라우팅 + 재분배

```
R14(config)# ip route 200.200.200.0 255.255.255.0 4.4.4.2      ← 목적지 대역 / 마스크 / next-hop
R16(config)# ip route 172.16.100.0 255.255.255.0 192.168.1.1

R14(config)# router ospf 1                    ← 프로세스 번호는 sh run | section ospf 로 확인
R14(config-router)# redistribute static subnets   ← static 경로를 OSPF 전체에 광고

R13# show ip route                             ← O E2 로 뜨면 재분배 성공
R13# show ip route 200.200.200.0               ← 특정 목적지 경로만 보기
```

- pfSense 스태틱 라우팅: **System > Routing** 에서 Gateway 먼저 만들고 → Static Routes 추가

### 3. HSRP (게이트웨이 이중화)

```
R7(config)# interface gi0/2                    ← 게이트웨이를 쓰는 장비들이 있는 쪽
R7(config-if)# standby 10 ip 180.119.100.254   ← 그룹 10, 가상 IP
R7(config-if)# standby 10 priority 105         ← 높은 쪽이 Active (기본 100)
R7(config-if)# standby 10 preempt              ← 우선순위 높아지면 Active 뺏어 오기
R7(config-if)# standby 10 track gi0/1          ← gi0/1이 죽으면 priority 10 감소 (숫자 붙이면 그만큼)
R7# show standby brief                         ← P = preempt, Active/Standby, Virtual IP
R7# show standby                               ← Virtual MAC 등 자세히
```

- **그룹 번호는 두 라우터가 같아야 함** (같은 그룹이라는 표시)
- 가상 MAC(v1): `0000.0c07.ac` + 그룹 번호(16진수) → 그룹 10 = `0000.0c07.ac0a`

### 4. 포트 시큐리티

```
SW(config)# interface fa0/3
SW(config-if)# switchport mode access                       ← access 포트여야 설정 가능
SW(config-if)# switchport port-security                     ← 켜기
SW(config-if)# switchport port-security maximum 1           ← 허용 MAC 개수
SW(config-if)# switchport port-security mac-address xxxx.xxxx.xxxx   ← 직접 등록 (오늘 한 방식)
SW(config-if)# switchport port-security mac-address sticky  ← 자동 학습 방식
SW(config-if)# switchport port-security violation shutdown  ← shutdown / restrict / protect
SW# show port-security interface fa0/3
SW# show port-security address

SW(config)# interface fa0/3
SW(config-if)# shutdown
SW(config-if)# no shutdown                                  ← err-disabled 복구
SW(config)# interface range fa0/1 - 10                      ← 여러 포트 한 번에
```

### 5. 동적 NAT / PAT / Static NAT

```
Router(config)# access-list 99 permit 180.119.100.0 0.0.0.255        ← ① 변환 대상 명단 (표준 ACL, 와일드카드!)
Router(config)# ip nat pool test 3.3.3.5 3.3.3.254 netmask 255.255.255.0   ← ② 공인 IP 풀
Router(config)# ip nat inside source list 99 pool test               ← ③ 명단 + 풀 연결 (동적 NAT)
Router(config)# ip nat inside source list 99 pool test overload      ←    overload 붙이면 PAT
Router(config)# ip nat inside source list 1 interface gi0/1 overload ←    인터페이스 IP로 PAT (공유기 방식)
Router(config)# ip nat inside source static 192.168.200.10 1.1.1.2   ← Static NAT (1:1 고정)
Router(config)# ip nat inside source static tcp 192.168.200.10 80 1.1.1.2 80  ← 포트포워딩 (Static PAT)

Router(config)# interface gi0/2
Router(config-if)# ip nat inside                ← ④ 내부 쪽
Router(config)# interface gi0/0
Router(config-if)# ip nat outside               ← ⑤ 외부 쪽 (빼먹는 게 단골 실수!)

Router# show ip nat translations                ← 실제 변환 테이블
Router# show ip nat statistics                  ← 설정 상태, Hits/Misses, 풀 사용량
Router# clear ip nat translation *              ← 변환 테이블 비우기
Router# show run | include ip nat               ← NAT 설정 전부 보기
```

**삭제 순서** (거꾸로 지우기): `no ip nat inside source ...` → `no ip nat pool ...` → `no access-list ...` → 인터페이스 `no ip nat inside/outside`

### 6. 루프백 + OSPF 광고

```
R5(config)# interface loopback 0
R5(config-if)# ip address 8.8.8.8 255.255.255.0   ← no shutdown 필요 없음
R5(config)# router ospf 10
R5(config-router)# network 8.8.8.0 0.0.0.255 area 0
R5# show ip int brief
R6# show ip route                                  ← 다른 라우터에선 /32로 보일 수 있음
```

### 7. 리눅스 (우분투)

```bash
sudo apt update
sudo apt install -y iputils-ping       # 명령어 이름(ping) ≠ 패키지 이름(iputils-ping)
apt search iputils                     # 패키지 이름 찾기
type ping / command -v ping            # bash가 명령어를 어디서 찾는지
ping 8.8.8.8
traceroute 5.5.5.5                     # 실제로 거쳐 간 라우터 확인
```

### 8. 트러블슈팅 확인 루틴

```
show ip int brief      ← 링크 문제인지 (down?)
show ip route          ← 라우팅 문제인지 (목적지가 테이블에 있나?)
traceroute / tracert   ← 어디서 끊기는지
L3(ping) → L4(포트) → L7(웹) 순서로 올라가며 확인
```

---

## 🔥 어려운 부분 (내가 헤맨 것들)

### ① pfSense 경유 스태틱 라우팅 후 PC11 → SRV10 웹 접속 실패
- **증상**: R14 · R16 · pfSense에 static은 오타 없이 다 넣었는데 웹 접속 안 됨. R13 라우팅 테이블에 `200.200.200.0/24`가 없음
- **원인**: static 경로는 OSPF 이웃들에게 **자동으로 전달되지 않음**. 재분배 설정을 깜빡함
- **해결**: R14에서 `redistribute static subnets` → R13 · R15에 `O E2 200.200.200.0/24`로 올라오고 접속 성공 ✅
- **배운 점**
  - "13이랑 14 사이에서 끊긴다"가 아니라 **R13이 길을 몰라서 버린 것**. 링크 문제(인터페이스 down)와 라우팅 문제(테이블에 목적지 없음)를 구분하기
  - 가는 길에 있는 **모든 장비**가 목적지를 알아야 함 (그리고 돌아오는 길도!)
  - `redistribute static`은 "내 **static 경로**를 OSPF 전체에 광고" — 바로 옆 이웃만이 아니라 OSPF 참여 라우터 전부에 퍼짐
- pfSense는 통신 확인을 위해 **일부러 다 열어 둔 상태** → 라우팅 문제만 깔끔하게 남아서 원인 찾기 쉬웠음. 나중에 꼭 다시 좁혀서 닫기!

### ② ASA ACL 생성 · 적용에서 헷갈린 부분
- `access-list extend permit ...` → 에러. ASA는 `access-list` 바로 뒤에 **ACL 이름**(번호도 이름 취급)이 와야 하는데 빼먹어서 `extend`가 이름으로 해석돼 버림
  - 수정: `access-list 100 extended permit tcp host 10.10.10.10 host 172.16.100.10`
- `access-group 100 in interface gi0/1` → ASA는 물리 포트 번호가 아니라 **nameif(inside/outside)** 를 씀
  - 수정: `access-group 100 in interface outside`
- **배운 점**: 도움말에 `WORD`가 나오면 "이름을 넣으라"는 뜻. 아무 문자열이나 받아 주니까 **에러가 안 나도 틀릴 수 있음** → 적용 후 `show run access-group`, `show access-list`(hitcnt)로 꼭 확인
- Cisco의 `^` 마커는 "여기서부터 이해 못 함" 위치일 뿐, 원인이 그 앞부분일 수 있음

### ③ HSRP track — "깎이는 건 누구 priority?"
- Gi0/0 안에서 `standby 1 track gi0/1`을 설정 → Gi0/1을 shutdown 하니 **Gi0/0의 HSRP priority**가 105 → 95로 떨어짐
- **Gi0/1은 감시 기준일 뿐**, priority는 HSRP가 돌아가는 인터페이스(Gi0/0)의 것
- `standby` 명령은 **HSRP를 설정한 인터페이스 안에서** 쳐야 함 (아무 데서나 들어가면 그 인터페이스에 엉뚱한 HSRP 설정이 생김)
- 이 시뮬레이터는 `standby 1 track interface gi0/1`(긴 문법)은 안 받고 `standby 1 track gi0/1`만 받았음

### ④ HSRP 응답 패킷이 Standby 라우터로 돌아옴
- PC → 바깥은 Active(R7)로 나가는데, 응답은 Standby(R9)로 들어옴
- **HSRP는 "나가는 방향"만 책임짐.** 돌아오는 길은 바깥 라우터(R6)의 라우팅 테이블이 결정 → **비대칭 라우팅**
- 맞추려면 OSPF cost 조정 → 📌 도전과제로

### ⑤ 동적 NAT ACL 만들기 삽질
- `access-list 180.119.100.0 255.255.255.0` → **번호 · permit 빠짐 + 서브넷 마스크 씀** (라우터는 와일드카드!)
- `access-list 100 permit 180.119.100.0 0.0.0.255` → `Invalid protocol`. 100번대는 **extended**라서 permit 다음에 프로토콜(tcp/ip 등)을 기대함
- 수정: `access-list 99 permit 180.119.100.0 0.0.0.255` (NAT 명단은 출발지만 고르면 되니 **standard**)
- 에러 메시지는 **"뭘 기대했는데 뭐가 왔다"** 로 읽기

### ⑥ R19 NAT — 다이나믹이 안 뜨던 이유
1. **static NAT가 먼저 걸려 있었음** → 같은 출발지에 static이 있으면 static이 우선. `sh ip nat translations`에서 `Pro`가 `---`이고 **포트 없는 줄** = static
   - `no ip nat inside source static 192.168.200.10 1.1.1.2` → `clear ip nat translation *`
2. **ping 방향이 반대였음** → 바깥에서 LNX15로 쏘면 변환 항목이 안 생김. **inside 장비에서 바깥으로** 쏴야 함
3. 목적지(192.168.100.10)로 가는 길이 **outside가 아닌 Gi0/1**로 나가서 NAT를 안 탐 → NAT는 **inside 인터페이스로 들어와서 outside 인터페이스로 나갈 때만** 작동
- 그 외: 풀을 `1.1.1.1 ~ 254`로 잡으면 R17(1.1.1.1), 자기 자신(1.1.1.2) IP와 겹침 → 풀은 **실제 장비 IP를 피해서** 잡기 (R7 과제에선 3.3.3.5부터 잡아서 해결 👍)
- 성공하면 PAT는 `icmp 1.1.1.2:숫자 192.168.200.10:숫자` 처럼 **IP:포트 쌍**으로 보임

### ⑦ 🤦‍♀️ "내가 깐 5.5.5.5를 내가 찾아간 사건"
- R4에는 예전에 내가 직접 5.5.5.0 대역을 줬고, 퀴즈에서는 R5 루프백에 **8.8.8.8**을 줌
- 그런데 OSPF에는 `network 5.5.5.0 0.0.0.255 area 0`을 넣고, ping도 5.5.5.5로 쏨 → **ping 성공** (R4가 대답한 것 😂)
- 시뮬레이터에서 ping이 R4까지 갔다 오는 게 이상해서 traceroute → 마지막 홉이 R5가 아님 → 8.8.8.8로 ping → `Destination Host Unreachable` → 범인 발견
- 수정: `no network 5.5.5.0 ...` → `network 8.8.8.0 0.0.0.255 area 0` → 성공 ✅
- **배운 점**
  - OSPF `network` 명령은 "이 대역을 광고해라"가 아니라 **"이 범위에 IP가 있는 내 인터페이스를 OSPF에 참여시켜라"**. 매칭되는 인터페이스가 없으면 **에러 없이 조용히 아무 일도 안 함**
  - **ping 성공 ≠ 원하는 장비가 대답함.** traceroute로 마지막 홉 확인하기
  - TTL로 거리 계산: Cisco 시작값 255 → 5.5.5.5는 TTL 252(라우터 3개), 8.8.8.8은 TTL 254(라우터 1개) → 다른 장비라는 걸 TTL만으로도 알 수 있음
  - "어디에 뭘 줬는지" 머리로만 기억하면 꼬임 → 실무는 **IP 관리 대장(IPAM)**

### ⑧ 우분투 ping 설치
- `sudo apt -y iputils` → `sudo apt -y iputils-ping`(Invalid operation) → `sudo apt install -y iputils-ping` ✅
- apt 뒤에는 **동작(install/update/remove)** 이 먼저, 패키지 이름은 **명령어 이름과 다를 수 있음**

---

## 📚 내용 정리

### 1. VPN: 사이트 투 사이트 vs 리모트 액세스
| | 사이트 투 사이트 | 리모트 액세스 |
|---|---|---|
| 연결 | **네트워크 ↔ 네트워크** (본사 ↔ 지사) | **사용자 1명 ↔ 네트워크** (재택근무자 노트북 → 회사) |
| 터널을 맺는 주체 | 양쪽 라우터/방화벽끼리. 사용자는 VPN을 쓰는지도 모름 | 사용자 PC의 VPN 클라이언트 |
| 실습 | 강사님이 만든 사이트에서 | pfSense로 |

### 2. 라우터 ACL과 ASA ACL의 문법 차이
- 라우터(IOS)는 **번호 범위로 종류를 구분**하기 때문에 `extended` / `standard`를 적지 않아도 됨 (1~99 standard, 100~199 extended)
- ASA는 `100`도 그냥 **이름**이라 종류를 알 수 없음 → `extended`를 직접 적어야 함 (위 명령어 표 참고)
- ASA는 **stateful**: 나간 세션의 응답은 상태 테이블 덕분에 자동 통과. 라우터 ACL은 패킷을 따로따로 봐서(stateless) 응답도 따로 허용해야 함
- ASA **security-level**: ACL이 없으면 높은 레벨 → 낮은 레벨(inside 100 → outside 0)은 기본 허용, 반대는 차단. ACL을 붙이는 순간 마지막에 **암묵적 deny** 작동

### 3. pfSense WAN · LAN
- 기본 할당: **em0 = WAN(외부), em1 = LAN(내부, 기본 192.168.1.1)**. 할당은 바꿀 수 있으니 콘솔 첫 화면이나 **Interfaces > Assignments**에서 확인
- LAN/WAN은 **역할 이름**이고, 진짜 외부/내부는 그 너머에 뭐가 연결됐는지로 정해짐
- 흐름: 내부 → 외부는 기본 허용 + Outbound NAT(PAT), 외부 → 내부는 기본 차단 + 필요한 것만 **포트포워딩**
- LAN 기본 규칙: LAN → any 허용 + **Anti-Lockout Rule**(관리 페이지 접속 보호) / WAN: 들어오는 것 **전부 차단**(default deny)
- WAN 설정 맨 아래 **Block private networks / Block bogon networks** 체크박스 → 사설 IP로 된 실습망에서는 막힘의 원인이 될 수 있음

### 4. 스태틱 라우팅 정리
- 형식: `ip route [목적지 네트워크] [서브넷 마스크] [next-hop IP 또는 나가는 인터페이스]`
- next-hop은 **바로 옆에 붙은 장비의 IP**
- **경로 위의 모든 라우터**가 목적지를 알아야 하고, **돌아오는 길**도 있어야 함
- 방법 두 가지: 전부 static으로 넣기(무식하지만 확실) vs 한 곳에서 **재분배**(깔끔, 자동 페일오버)
- 라우터는 "장비"를 찾아가는 게 아니라 **목적지 IP가 속한 네트워크**를 찾아감 → 같은 장비라도 어느 IP로 가느냐에 따라 경로가 다름 (LNX15 → R18이 코앞에 두고 R17로 돌아간 이유)

### 5. FHRP 3종류 — HSRP · VRRP · GLBP
**FHRP(First Hop Redundancy Protocol)** = 첫 번째 홉(게이트웨이) 이중화 프로토콜의 총칭

| | HSRP | VRRP | GLBP |
|---|---|---|---|
| 이름 | Hot Standby Router Protocol | Virtual Router Redundancy Protocol | Gateway Load Balancing Protocol |
| 표준 | Cisco 전용 | **국제 표준**(RFC) → 타사 장비와 섞어 쓸 수 있음 | Cisco 전용 |
| 역할 이름 | Active / Standby | Master / Backup | AVG / AVF |
| 특징 | 한 대만 일하고 한 대는 대기 | HSRP와 비슷. preempt가 **기본 켜짐** | **여러 대가 동시에 일함**(부하 분산) |
| 가상 MAC | `0000.0c07.acXX` | `0000.5e00.01XX` | `0007.b400.XXYY` |

### 6. HSRP 동작 정리
- PC의 게이트웨이 = **가상 IP + 가상 MAC** → 라우터가 바뀌어도 PC는 모름. 새 Active가 **Gratuitous ARP**로 "이 MAC 이제 내 거야"를 스위치에 알림
- `standby` 명령으로 게이트웨이 이중화 설정
- `track` 뒤에 숫자를 붙이면 그만큼, 안 붙이면 **10** 떨어짐
- **track이 필요한 이유**: 바깥으로 나가는 길(Gi0/1)이 죽어도 LAN 쪽(Gi0/0)은 멀쩡해서 Active를 계속 붙잡고 있음 → 패킷이 다 버려짐(블랙홀). track이 "나갈 길 없으면 물러나라"를 해 줌
- 상대에 **preempt**가 있어야 priority가 높아진 순간 Active를 가져감 (로그: `Active → Speak → Standby`)
- HSRP는 **게이트웨이를 쓰는 장비들이 있는 쪽**에 설정 (꼭 "내부"는 아님. 서버망, DMZ, L3 스위치 SVI 등)
- HSRP는 **나가는 길만** 책임짐. 돌아오는 길은 라우팅(OSPF cost 등)이 결정
- 방화벽 이중화: pfSense는 **CARP**(LAN · WAN 양쪽 가상 IP), ASA는 failover(**상태 테이블까지 동기화**)

### 7. 포트 시큐리티
- 스위치도 보안 설정이 필요함 → 포트에 허용 MAC을 짝지어서 **등록된 장비만 통신 가능**하게 만들기 (허용 MAC 여러 개 등록도 가능)
- 등록 안 된 장비를 꽂으면 포트 자체가 shutdown(err-disabled)
- 복구는 `shutdown` → `no shutdown` (일부러 **사람이 확인하게** 만든 설계). `errdisable recovery`로 자동 복구도 가능

**sticky 정리**
- sticky = "지금 꽂힌 장비의 MAC을 자동으로 학습해서 등록"
- 학습한 MAC은 **running-config에 자동으로 적힘** (`sh run`에서 보임)
- **저장(`write memory` / `copy run start`)을 안 하면** 재부팅 시 사라짐 → sticky를 쓰면 **꼭 저장**하기
- 처음 꽂힌 장비를 그대로 학습하기 때문에, 의도하지 않은 장비가 먼저 꽂혀 있으면 그 장비가 등록됨

| | 직접 등록 (오늘 한 방식) | sticky |
|---|---|---|
| 방식 | MAC을 확인해서 직접 적음 | 처음 꽂힌 장비 MAC 자동 학습 |
| 장점 | 정확함, 의도한 장비만 허용 | 편함 |
| 단점 | 장비 많으면 노가다 | 처음 꽂힌 장비가 의도와 다르면 그대로 등록됨 |

### 8. 바이올레이션 3가지 모드와 남는 로그
| 모드 | 위반 패킷 | 포트 | 로그(syslog) · SNMP 알림 | 위반 카운터 |
|---|---|---|---|---|
| **shutdown** (기본값) | 버림 | **err-disabled로 꺼짐** | ✅ 남음 | ✅ 증가 |
| **restrict** | 버림 | 살아 있음 (허용 MAC은 계속 통신) | ✅ 남음 | ✅ 증가 |
| **protect** | 버림 | 살아 있음 | ❌ **조용히 버리기만** | ❌ |

**남는 로그 예시**
- `%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address xxxx.xxxx.xxxx on port FastEthernet0/3.`
- shutdown이면 추가로 `%PM-4-ERR_DISABLE: psecure-violation error detected on Fa0/3, putting Fa0/3 in err-disable state`

### 9. 같은 네트워크 안에서 프레임이 전달되는 원리 (IP와 MAC의 역할)
**출발은 IP, 실제 배달은 MAC**

1. PC가 목적지 **IP**와 자기 IP/서브넷 마스크를 비교 → **같은 네트워크인가?**
   - 같으면: 목적지 IP의 MAC을 **ARP**로 물어봄 ("192.168.1.20 누구야? MAC 알려줘")
   - 다르면: **게이트웨이 IP**의 MAC을 ARP로 물어봄 (다른 네트워크는 게이트웨이에게 맡김)
2. 알아낸 MAC을 목적지로 적어서 **프레임**을 만들어 보냄
3. **스위치는 IP를 안 봄**(L2). 프레임의 MAC만 봄
   - 들어온 프레임의 **출발지 MAC**을 보고 "이 MAC은 이 포트에 있구나" 학습 → MAC 테이블
   - **목적지 MAC**을 테이블에서 찾아 그 포트로만 보냄. 모르면 모든 포트로 뿌림(flooding)

→ "어디로 갈지" 판단은 IP로 시작하고, 같은 구간 안에서 옆 노드에게 건네주는 건 MAC으로 함. 첫 ping이 `Request timeout` 한 번 나고 성공한 것도 이 **ARP** 과정 때문

### 10. interface range
여러 포트에 **같은 설정을 한 번에** 넣을 때 사용
```
SW(config)# interface range fa0/1 - 10              ← 연속 범위 (하이픈 앞뒤 띄어쓰기 주의)
SW(config)# interface range fa0/1 - 5 , fa0/10      ← 쉼표로 섞기도 가능
SW(config-if-range)# switchport port-security
```

### 11. NAC (Network Access Control)
네트워크에 접속하기 전에 **기기와 사용자를 검사**하는 시스템
- **인증**: 허가된 사용자/기기인지 확인 (주로 **802.1X** — 아이디·비밀번호나 인증서)
- **상태 검사**: 백신 설치, OS 패치, 회사가 허용한 기기인지
- **통과 못 하면**: 차단하거나 격리 VLAN(제한된 접속만 가능한 곳)으로 보냄
- 포트 시큐리티와 차이: 포트 시큐리티는 **MAC만 확인** → MAC은 변경 가능하므로 한계가 있음. NAC는 **인증 정보와 기기 상태까지** 확인
- 국내에선 지니언스(Genian NAC) 같은 제품이 많이 쓰임

### 12. NAT 기본 개념
- **원래 목적: IPv4 주소 부족 해결**. 내부 IP가 외부에 안 보이는 건 **부수 효과**
- NAT 자체는 방화벽이 아니므로, 접근 제어는 ACL · 방화벽 정책으로 따로 해야 함

| 종류 | 방식 | 주소 절약 | 비유 |
|---|---|---|---|
| **Static NAT** | 사설 1 ↔ 공인 1 **고정** | ❌ | 전용 출입증 |
| **Dynamic NAT** | 풀에서 빌려줌. 1:1이지만 **그때그때**, 한 번에 한 명 | 🔺 | 공용 우산 대여 |
| **PAT** | 공인 1개를 **IP + 포트**로 쪼개서 **동시에** 여러 명 | ✅ | 대표번호 + 내선번호 |

- **동적 NAT vs PAT 핵심 차이**: **IP만 바꾸냐, IP + 포트까지 바꾸냐**
- Dynamic NAT 한계: 풀이 바닥나면 새로 나가려는 PC는 실패 (PDF 예: 사설 254대, 공인 62개 → 처음 62대만)
- PAT는 "PC 수"가 아니라 **"연결 수"** 만큼 테이블에 줄이 생김
- 집 공유기 = PAT. 통신사가 한 번 더 묶는 **CGNAT**도 있음
- 테이블 해석: **local = 변환 전(사설)**, **global = 변환 후(공인)**

### 13. PAT와 포트포워딩의 차이
둘 다 포트를 쓰지만 **방향과 목적이 반대**

| | PAT | 포트포워딩 (Static PAT) |
|---|---|---|
| 방향 | 안 → 밖 | **밖 → 안** |
| 목적 | 여러 PC가 공인 IP 하나로 **나가기** | 공인 IP 하나로 내부 서버에 **들어오기** |
| 매핑 | 자동, 그때그때 | 관리자가 **미리 고정** |
| 예시 | 집 PC · 폰 · TV가 동시에 인터넷 | "공인IP:80으로 오면 192.168.1.10:80으로" |

- PAT · Dynamic NAT는 **안에서 먼저 나간 것만** 테이블에 있어서, 바깥에서 먼저 오면 누구한테 줄지 몰라서 버림 → 서버를 공개하려면 **static 계열(Static NAT 또는 포트포워딩)** 이 필요

### 14. NAT 설정에서 ACL을 쓰는 이유
- NAT에서 ACL은 트래픽을 막는 용도가 아니라 **변환 대상 명단(리스트)을 만드는 용도**
- Cisco가 명단 전용 문법을 따로 두지 않고 기존 ACL 문법을 재사용한 것 → 명령어에도 `source list 99`처럼 "list"가 들어감
- 인터페이스에 거는 게 아니므로 `access-group` / `ip access-group`은 사용하지 않음

| | 인터페이스에 건 ACL (필터) | NAT에 쓴 ACL (명단) |
|---|---|---|
| `permit` | 통과 | **변환함** |
| `deny` | 버림 | **변환 안 함** (버리는 게 아님!) |

- ACL은 여러 곳에서 **트래픽 선택 도구**로 재활용됨: NAT 대상, VTY 접속 제한(`access-class`), route-map 필터링, QoS 등 → ACL을 보면 **"어디에 붙어 있나?"** 부터 확인
- 최신 장비(ASA 등)는 명단 전용 문법 **object**(`object network ...`)를 따로 씀

### 15. PDF 추가 정리
- **동적 NAT 3요소**: ① ACL(변환할 사설 IP 범위) ② NAT 풀(변환될 공인 IP 범위) ③ 연결 명령 + inside/outside 지정
- **NAT가 필요 없는 상황**: 패킷 트레이서 · GNS3 같은 시뮬레이터는 공인/사설을 구분 안 해서 NAT 없이도 통신됨. 실제 필드에서는 사설망끼리 NAT 없이 통신 불가
- **의도적 IP 변환**: 사설 → 공인만 있는 게 아니라 **공인 → 다른 공인** 변환도 정책에 따라 함
- **IPv6**: IPv4 32비트(약 43억 개, IoT 시대에 부족) → IPv6 **128비트**, 주소 부족 해결, 자동 설정, IPSec 기본 내장. 기기마다 공인 주소를 줄 수 있어서 원래는 NAT가 필요 없도록 설계됨

### 16. 루프백 인터페이스
- 라우터 안의 **가상 인터페이스**. 케이블 없이, 절대 down 안 됨. 컴퓨터를 안 붙여도 "라우터 뒤에 네트워크가 있는 것처럼" 만들 수 있음
- ping을 받으면 **라우터 자신**이 대답
- 다른 라우터 테이블엔 `/24`로 줘도 **`/32`** 로 보일 수 있음 (OSPF가 루프백을 호스트 1개로 취급)
- 실무 용도: **장비 관리 IP**, **OSPF Router-ID**, **syslog · SNMP 출발지**(관리 시스템에서 "이 IP = 이 장비"가 고정되게)
- 리눅스의 `lo`(127.0.0.1, localhost)도 같은 개념

### 17. 우분투 설치 & Zabbix
- 우분투 설치 완료 ✅ (호스트명 `ks-nms` — **NMS = Network Management System**)
- **Zabbix**: 오픈소스 통합 모니터링(NMS) 도구. 서버 · 네트워크 장비 · 서비스 상태를 한 화면에서 감시
  - **수집 방식**: 서버엔 **Zabbix Agent** 설치, 네트워크 장비(라우터 · 스위치)는 **SNMP**로 수집, 그 외 ICMP ping · 웹 체크 등
  - **트리거**: "CPU 90% 넘으면", "인터페이스 down 되면" 같은 조건 → **알림**(메일 · 메신저)
  - **대시보드 · 그래프**: 트래픽, 사용률을 시간별로 시각화
  - 구성: Zabbix Server + DB(MySQL/PostgreSQL) + 웹 프런트엔드
