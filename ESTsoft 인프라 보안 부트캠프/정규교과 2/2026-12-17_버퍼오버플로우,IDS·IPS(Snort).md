# 2026-12-17 (수) 버퍼 오버플로우(BOF) · IDS/IPS(Snort 3)

> 주제: 오전 - 버퍼 오버플로우 실습 / 오후 - IDS·IPS 개념 + Snort 3 소스 빌드·설정·탐지
> 실습 구성(IDS/IPS): Kali(공격자, 192.168.10.100) ─ IDS-IPS 서버(enp0s8 10.254 / enp0s9 20.254 / enp0s3 NAT, Snort 3) ─ Web 서버(192.168.20.10, gw 20.254)
> 핵심 한 줄: **"공격(BOF)으로 메모리를 장악하는 법을 보고, 그 공격을 탐지·차단하는 장비(IDS/IPS)를 직접 세운다."**

---

## 1. 명령어 정리

### 1-1. 버퍼 오버플로우 실습 (C 컴파일 · gdb · 보호기법)

| 명령어 | 설명 |
|---|---|
| `sudo gcc -fno-stack-protector -z execstack --no-pie -g -o vuln vuln.c` | 보호기법 전부 끄고 컴파일 (실습용) |
| `python3 -c 'print("A"*100)' \| ./vuln` | 긴 입력으로 오버플로우 유발 |
| `gcc -g` (디버깅 심볼) | gdb 분석용 심볼 포함 |
| `gdb -q -batch -ex 'break vuln' -ex 'run < /dev/null' -ex 'p &buf' -ex 'info frame' ./vuln` | 중단점에서 buf 주소·rbp·rip 위치 확인 |
| gdb 안: `p $rip - $1` | return address까지의 오프셋을 gdb가 직접 계산 |
| `checksec --file=./vuln` | 바이너리의 Canary/NX/PIE/RELRO 보호 상태 확인 |
| `sysctl kernel.randomize_va_space` | ASLR 현재 값 확인 (1=켜짐, 0=꺼짐) |
| `sudo sysctl -w kernel.randomize_va_space=0` | ASLR 일시 해제 (재부팅 시 복구) |

### 1-2. 네트워크 구성 (nmcli · ip · netplan)

| 명령어 | 설명 |
|---|---|
| `nmcli con add type ethernet ifname eth0 con-name outside ipv4.method manual ipv4.addresses 192.168.10.100/24` | 고정 IP 연결 프로파일 생성 (칼리, 영구) |
| `nmcli con modify outside ipv4.gateway 192.168.10.254` | 게이트웨이 추가 |
| `nmcli con modify outside +ipv4.routes "192.168.20.0/24 192.168.10.254"` | 정적 경로 추가 (`+`로 기존 보존) |
| `nmcli con up outside` | 프로파일 활성화(즉시 적용, apply 불필요) |
| `nmcli device status` / `nmcli -g ipv4.routes con show outside` | 적용 확인 |
| `sudo ip route add 192.168.20.0/24 via 192.168.10.254` | 정적 경로 임시 추가(휘발, 재부팅 시 사라짐) |
| `sudo vi /etc/netplan/*.yaml` → `sudo netplan try` → `sudo netplan apply` | netplan: 작성 → 검증(120초 롤백) → 적용 |
| `echo 'net.ipv4.ip_forward=1' \| sudo tee /etc/sysctl.d/99-lab.conf` + `sudo sysctl --system` | IP 포워딩 영구 ON |
| `sudo iptables -t nat -A POSTROUTING -s 192.168.20.0/24 -o enp0s3 -j MASQUERADE` | 내부망 → 인터넷 NAT(마스커레이드) |
| `sudo ip link set enp0s8 up promisc on` | 인터페이스 활성화 + 프로미스큐어스 모드 ON |

### 1-3. Snort 3 소스 빌드

| 명령어 | 설명 |
|---|---|
| `sudo apt install -y build-essential cmake git ... libpcap-dev libpcre2-dev libhyperscan-dev libnetfilter-queue-dev ...` | 빌드 의존성 설치 |
| `git clone --branch v3.0.29 https://github.com/snort3/libdaq.git` | DAQ(패킷 입출력 계층) 소스 받기 |
| `cd libdaq` → `./bootstrap` → `./configure` → `make` → `sudo make install` → `sudo ldconfig` | libdaq 빌드·설치 |
| `git clone --branch v3.13.3 https://github.com/snort3/snort3.git` | Snort 3 소스 받기 |
| `cd snort3` → `./configure_cmake.sh --prefix=/usr/local --enable-jemalloc` | 빌드 환경 구성 |
| `cd build` → `make -j$(nproc)` → `sudo make install` → `sudo ldconfig` | Snort 3 빌드·설치 |
| `snort -V` | 버전 확인 (설치된 건 3.13.3.0) |

### 1-4. Snort 설정 · 실행

| 명령어 | 설명 |
|---|---|
| `snort -c /usr/local/etc/snort/snort.lua -T` | 설정 파일 문법 검증(validate), 실행 아님 |
| `snort --daq-list` | 사용 가능한 DAQ 모듈 목록 |
| `sudo snort -c snort.lua -i enp0s9 -A alert_fast -k none -l /var/log/snort` | 라이브 IDS 실행(인터페이스 지정) |
| `sudo snort -c snort.lua -r /tmp/ping.pcap -A alert_fast -k none` | pcap 파일을 읽어서 탐지(라이브 아님) |
| (IPS/인라인) `sudo snort -A console -Q -c ... -i enp0s3:enp0s8` | `-Q`=인라인(IPS) 모드, `-i a:b`=두 인터페이스 브리지 |
| `sudo ethtool -K enp0s9 gro off lro off` | 랜카드 오프로드 끄기(원본 패킷 그대로 보게) |
| `sudo tcpdump -i enp0s9 -w /tmp/ping.pcap icmp` | 특정 트래픽을 pcap 파일로 저장 |

### 1-5. 보조 (잡 컨트롤 · history · 기타)

| 명령어 | 설명 |
|---|---|
| `history` / `history \| grep snort` / `!523` | 명령 이력 보기 / 검색 / 번호로 재실행 |
| `Ctrl+R` | 과거 명령 역방향 검색 |
| `명령 &` / `bg` / `fg` / `jobs` | 백그라운드 실행 / 정지작업 재개 / 포그라운드 / 작업목록 |
| `명령 2>&1 \| tee 파일` | 화면 + 파일 동시 출력(에러 포함) |
| `sudo ip neigh show <IP>` / `sudo ip neigh replace <IP> lladdr <MAC> dev <if> nud permanent` | ARP 테이블 확인 / 정적 ARP 고정 |

---

## 2. 어려운 부분 (내가 헤맨 지점)

### 2-1. nmcli / netplan 설정 문법
- `nmcli con connection add` → `con`과 `connection`은 같은 말(줄임/전체)이라 **둘 중 하나만**.
- `EXTERNAL_NET = '!HOME_NET'` → 따옴표 안은 글자라 변수 치환 안 됨. (snort.lua는 Lua라 `$` 안 쓰고, 참조하려면 `'!' .. HOME_NET` / 보통은 `'any'`)
- netplan에서 `to: defalult` 오타(→`default`), 그리고 한 파일에 `network:`가 두 번(둘째가 첫째를 덮어씀) → `network:`는 파일당 한 번.
- 공통 교훈: **기계는 구분자(쉼표/따옴표/별표)에 엄격**하다. 적용 전 검증(`snort -T`, `netplan try`, `-g`)이 습관.

### 2-2. snort.lua의 Lua 테이블 쉼표 / include 파일
- `variables = default_variables` 뒤에 **쉼표(`,`) 누락** → 다음 `include` 앞에서 파싱 실패(`near 'include'`). Lua 테이블 항목은 쉼표로 구분.
- `include = '/usr/local/etc/rules/local.rules'`인데 **그 룰 파일이 없어서** `can't load ... near 'include'` → `mkdir -p`로 폴더 만들고 `local.rules` 생성해야 함.

---

## 3. 내용 정리

### 3-1. 버퍼 오버플로우(BOF)란
- **버퍼** = 데이터를 임시 저장하는 고정 크기 메모리(장치 간 처리속도 차를 메우는 완충). 패킷이 아니라 **메모리**.
- **오버플로우** = 버퍼 용량을 초과해 데이터가 옆 메모리로 넘침. 넘친 데이터가 **return address를 덮어쓰면** 실행 흐름이 공격자가 원하는 곳으로 바뀜 → **권한 탈취**.
- "넘친 걸 줍는" 게 아니라 "넘쳐서 옆의 중요한 값(복귀 주소)을 **바꿔치기**"하는 것.

### 3-2. 스택 BOF vs 힙 BOF, 메모리 구조
| 구분 | 영역 | 넘치는 방향 |
|---|---|---|
| 스택 BOF | 스택(지역변수·매개변수) | 높은 주소 → 낮은 주소 |
| 힙 BOF | 힙(동적 할당) | 낮은 주소 → 높은 주소 |
- 메모리 배치(높은→낮은): 스택 → 힙 → 데이터 → 코드 영역.

### 3-3. 메모리 보호 기법 (실습에선 일부러 끈 것들)
| 기법 | 설명 | 끄는 gcc 옵션 |
|---|---|---|
| ASLR | 실행 때마다 스택·힙 주소를 랜덤 배치 | (커널) `sysctl kernel.randomize_va_space=0` |
| 스택 카나리 | buf와 복귀주소 사이에 비밀값(경비병). 변조 시 실행 중단 | `-fno-stack-protector` |
| NX Bit | 특정 영역을 읽기·쓰기만 허용, 실행 금지(셸코드 차단) | `-z execstack` |
| PIE | 코드 영역 주소까지 무작위 배치(ASLR과 짝) | `--no-pie` |
- `-g`는 디버깅 심볼(gdb 분석용). 즉 실습 컴파일 옵션은 "요즘 OS의 BOF 방어를 전부 꺼서 재현 가능한 환경을 만든 것".

### 3-4. 취약 함수와 입력 검증
- **`strcpy(dest, src)`** = 길이 검증 없이 복사 → **취약**. `gets`, `sprintf`, `strcat`도 같은 계열.
- **`strncpy(dest, src, n)`** = 복사 개수(n) 지정 → **방어 가능**. `fgets(buf, sizeof(buf), stdin)`처럼 길이 제한.
- 요즘은 개발 언어·라이브러리의 입력 검증으로 대부분 막힘 → 그래서 실습에선 보호기법을 인위적으로 꺼서 "위험 상황"을 만든 것.

### 3-5. 스택 구조 - 왜 "조금 넘쳐도" 바로 안 죽나
- 스택 한 프레임: **버퍼 → 패딩(정렬용 여유) → SFP(저장된 프레임 포인터) → RET(복귀 주소)** 순.
- 비정상 동작/셸코드 실행이 일어나려면 **RET 주소 영역까지 침범**해야 함. 버퍼만 살짝 넘치면 패딩/SFP에서 흡수돼 즉시 안 죽을 수 있음.
- "정상 종료 메시지가 안 뜸" = 프로그램이 끝까지 못 감 = RET까지 덮였다는 신호. (종료코드 **139 = 128 + 11(SIGSEGV)** 로도 확인)
- 오늘 vuln.c(buf 64) 기준 오프셋 **72** (64 + SFP 8), 그 뒤 8바이트가 RET 자리.
  - 오프셋은 gdb로 확인: `-ex 'p &buf'`로 buf 주소를 `$1`에 담고, `$rip - $1`로 계산. (buf `0x...e340`, rip `0x...e388` → `0x48 = 72`)

### 3-6. BOF로 뭘 할 수 있나 (활용 3종)
- **세그폴트 유발**: `A`를 잔뜩 넣어 RET를 `0x41414141`로 덮음 → 접근 불가 주소라 SIGSEGV. (오프셋 찾는 1단계)
- **인증 우회**: `auth_status` 변수를 오버플로우로 덮어써, 올바른 비번 없이도 인증 성공시킴.
- **명령어 변조**: `system(command)`의 command 버퍼를 넘겨 뒤에 붙인 문자열(whoami, ls 등)을 실행시킴.
- 공통 원리: **데이터와 제어 정보(변수·복귀주소·명령)가 같은 메모리에 섞여 있어** 넘친 입력이 그걸 조작.

### 3-7. (개념 구분) BOF vs DoS vs 스니핑 vs 버퍼 오버리드
헷갈리기 쉬운 "넘침/탈취" 계열을 분리:
| 공격 | 무대 | 핵심 | 분류 |
|---|---|---|---|
| **버퍼 오버플로우(over-write)** | 프로그램 메모리(스택/힙) | 복귀주소 덮어 **실행 흐름 탈취** | 시스템 해킹 |
| **버퍼 오버리드(over-read)** | 메모리 | 경계 넘어 **읽어서 정보 유출** (예: 하트블리드) | 시스템 해킹 |
| **DoS/DDoS** | 네트워크/서버 자원 | 트래픽 폭주로 **서비스 마비** | 네트워크 해킹 |
| **스니핑** | 통신 경로 | 지나가는 패킷 **엿보기** | 네트워크 해킹 |
- BOF는 "쓰기(덮어쓰기)", 오버리드는 "읽기(엿보기)". 둘 다 "경계를 넘는다"가 공통. 포맷 스트링(`%x` 읽기 / `%n` 쓰기)도 이 가족.

### 3-8. IDS vs IPS
| 항목 | IDS | IPS |
|---|---|---|
| 기능 | 탐지만(alert 기록) | 탐지 + 차단 |
| 동작 모드 | 미러링/스니핑 모드 | 인라인 모드 |
| drop 룰 효과 | 탐지 기록만 남고 **패킷은 통과** | **실제 차단** |
| 비유 | CCTV(알림만) | 검문소·보안요원(제지) |
- **둘 다 내용 기반 탐지**(시그니처). 차이는 "경로 중간(인라인)에서 끊느냐 / 복사본만 보느냐".
- IDS에선 drop을 써도 탐지만 되고 통과됨. 실제 차단은 IPS(인라인)에서만.
- 탐지 방식: **시그니처 기반**(알려진 공격 지문 — 최신 업데이트 중요) / **이상 기반**(평소 패턴 이탈 — 제로데이 가능하나 오탐 多).

### 3-9. 방화벽 vs IPS vs WAF
- **방화벽**: "누가/어디로"(IP·포트) 검사 → 신원 검사. 내용(페이로드)은 안 봄.
- **IPS**: 패킷 **내용**에서 공격 패턴 검사 → 행동 검사(3~7계층).
- **WAF**: HTTP 요청 내용 검사(SQL 인젝션·XSS 등 웹 공격 특화).
- 예: 80포트는 방화벽에서 열어둬야 웹이 됨 → 그 80으로 들어온 SQL 인젝션은 방화벽은 통과시키고 **IPS/WAF가 내용 보고 차단**. 그래서 방화벽만으론 부족, 보완 관계.

### 3-10. IPS 동작 모드와 DAQ
- **DAQ(Data AcQuisition)** = Snort와 "패킷을 어디서 가져올지" 사이의 추상화 계층(어댑터). Snort 3에서 분리됨(libdaq 별도 빌드).
- **af_packet DAQ**: 인라인(IPS) 모드. **iptables 불필요**, 두 인터페이스를 **브리지**해서 그 사이에서 탐지·차단(최신 방식).
- **nf_packet(nfq) DAQ**: iptables와 연동하는 구형 방식(커널 netfilter 큐).
- **pcap DAQ**: 수동(passive) 캡처 = IDS. 복사본만 보므로 차단 불가.
- 인라인 트래픽 흐름: 외부(Kali) → enp0s3 → 인터셉트(가로채기)+인스펙트(감시) → af_packet DAQ → 룰 검사(drop=차단 / pass=포워드) → enp0s8 → 내부망.
- IPS 실행의 핵심 옵션: **`-Q`** (인라인 모드), `-i enp0s3:enp0s8` (브리지할 두 인터페이스를 콜론으로).

### 3-11. Snort 설치 - 2.x vs 3.x
| 버전 | 설치 | 설정 파일 |
|---|---|---|
| Snort 2.x | `apt install snort` (2.9.20) | `/etc/snort/snort.conf` |
| Snort 3.x | **소스 컴파일** (저장소에 3.x 경로 없음) | `snort.lua` (Lua 기반) |
- 그래서 최신(3.x)을 쓰려면 git clone → libdaq 빌드 → snort3 빌드 순. (오늘 이걸 직접 함)
- 빌드 순서 핵심: **libdaq 먼저**(패킷 I/O), 그다음 snort3. `bootstrap`=빌드 스크립트 생성(DAQ 세팅), `configure`/`configure_cmake.sh`=환경 설정.

### 3-12. Snort 룰 구조 (헤더 7 + 옵션 1)
```
drop   icmp   any   any   ->   192.168.20.0/24   80    (msg:"..."; content:"..."; sid:1000001; rev:1;)
액션   프로토콜 출발IP 출발포트 방향   목적IP           목적포트  옵션(메시지·패턴·시그니처ID·리비전)
```
- **액션**: `alert`(경고) / `drop`(차단, IPS에서만 실제 차단) / `reject`(차단+거부응답) / `pass`.
- **방향**: `->`(단방향) / `<>`(양방향).
- **옵션**: `msg`(경고 메시지), `content`(패킷에서 찾을 문자열), `sid`(고유번호, 사용자 룰은 1000000↑), `rev`(버전).
- 룰 파일 위치: Snort2 `/etc/snort/rules/local.rules`, Snort3(이번 빌드) `/usr/local/etc/rules/local.rules`. `include`로 snort.lua에 연결.
- 괄호·세미콜론·따옴표 등 문법이 정확해야 하고, 틀리면 `-T` 검사에서 에러.

### 3-13. HOME_NET / EXTERNAL_NET
- **HOME_NET** = 내가 지키는 내부망(이번 실습 `192.168.20.0/24`), **EXTERNAL_NET** = 그 외(`!$HOME_NET` 또는 `any`).
- 룰의 `$HOME_NET`은 이 변수를 참조. HOME_NET을 실제 보호 대상에 안 맞게 잡으면 **엉뚱한 방향을 감시**하거나 공격을 놓침. (단, 룰 파일(.rules)에선 `$HOME_NET`처럼 `$` 사용이 정상 — snort.lua(Lua)와 다름)
- "룰 작성 시 변수를 안 쓰고 직접 IP를 박으면 큰 의미가 없다"(교안) → 변수화해야 환경 바뀌어도 룰 재사용.

### 3-14. 출력(outputs)과 로그
- `ips` 블록 = **무엇을 탐지할지**(룰). `outputs` 섹션 = **경보를 어디로 내보낼지**(별개).
- `alert_fast` = 한 줄 요약(`file=true`면 파일, 아니면 stdout/화면). `alert_full`·`alert_csv`·`alert_syslog`·`unified2` 등.
- `-A alert_fast` + `-l /var/log/snort` → `/var/log/snort/alert_fast.txt` 파일. `-l` 없으면 화면.
- 로그 종류: `alert`/`alert.fast`(텍스트, 탐지 내역) vs `snort.log.*`(바이너리 패킷, cat 하면 깨짐 → 와이어샤크로).

### 3-15. 네트워크 개념 모음 (실습 중 나온 것들)
- **포워딩(ip_forward)**: "내 것 아닌 패킷을 다른 망으로 흘려보냄"(라우터 역할). 서로 다른 대역을 잇는 장비에 필요.
- **NAT(마스커레이드) vs 포트포워딩**: 마스커레이드 = **나가는** 패킷 출발지를 내 IP로 둔갑(사설망→인터넷 왕복용). 포트포워딩 = **들어오는** 연결을 내부로 꽂아줌(외부→내부 접근). 방향이 반대.
- **게이트웨이 ≠ 인터넷**: 게이트웨이는 "내 서브넷 밖으로 나가는 다음 홉"일 뿐. 그 너머가 인터넷일 수도, 다른 내부망일 수도, 막혀 있을 수도.
- **배스천/점프 호스트**: 내부 전용(내부망만) 장비는 호스트에서 직접 못 닿음. 양쪽에 걸친 중간 장비(칼리/IDS)를 거쳐 접속(`ssh -J`). 보안상 내부 서버는 일부러 격리하고 관문 하나만 열어두는 게 정석.
- **DAQ ≈ libpcap**(패킷 획득 계층), **encap**(encapsulation) = 잡은 패킷의 링크계층 포맷(이더넷/와이파이 등). 둘 다 캡처 파이프라인 부품이지만 역할 다름.
- **잡 컨트롤**: `Ctrl+C`=종료, `Ctrl+Z`=일시정지(Stopped, 안 죽음), `&`/`bg`=백그라운드 실행. 센서처럼 계속 돌아야 하는 건 `&`나 systemd 서비스로.

---

## 4. 실패 기록 - Snort IDS 라이브 탐지 미작동 (미해결 → **원인 위치 확정**, 차기 프로젝트에서 이어감)

> 이 건은 완전히 해결하진 못했지만, 체계적 소거로 **"원인 불명"이 아니라 "원인 위치 = Snort 라이브 캡처(pcap-DAQ)"까지** 못 박고 중단함. 차기(부트캠프 2차 / 블루팀) 프로젝트에서 그 지점부터 이어서 진행 예정.

**증상:** 룰(`alert icmp any any -> $HOME_NET any`)을 만들고 칼리에서 웹서버로 핑을 쏴도 경보가 전혀 안 뜸 (파일·화면 모두).

**확인된 정상 요소 (하나씩 검증):**
1. HOME_NET = `192.168.20.0/24` (웹서버 20.10 포함) — grep으로 확인
2. 룰 문법·로드 정상 — `snort -T` 통과(0 warnings), 실행 시 `port rule counts: icmp 1`
3. ips 블록이 local.rules를 정상 include
4. 핑이 enp0s9를 실제로 지나감 — `tcpdump -i enp0s9 icmp`에 request/reply 다 찍힘
5. **탐지 엔진 자체는 정상** — 핑을 pcap으로 떠서 `snort -r ping.pcap`으로 먹이니 **`ips_actions alert: 6`** (경보 6건 발생!)

**→ 결론:** 룰·설정·HOME_NET·탐지는 전부 정상. 문제는 오직 **"라이브 캡처 단계에서 패킷이 탐지에 안 들어감"**.

**처음 세운 가설(promisc)과 그 기각 — 기록용:**
- 처음엔 "프로미스큐어스 모드가 OS에 적용 안 돼서 탐지 못 했다"고 의심했음(교안 108에 VirtualBox 설정만으론 자동 적용 안 되니 `ip link set <iface> promisc on`을 하라는 언급이 있어서).
- 그러나 **두 가지로 기각됨:**
  1. (하이퍼바이저 층) VirtualBox 어댑터 무작위 모드가 outside·inside **둘 다 "모두 허용"으로 이미 켜져 있었음**(설정 화면 확인). → 이 층은 범인 아님.
  2. (더 근본적) **이 구성에선 promisc 자체가 원인이 되기 어려움.** 칼리는 20.10행 패킷을 게이트웨이(enp0s8, 10.254)로 보내므로 그 프레임의 **목적지 MAC = enp0s8의 MAC** = "나에게 온 패킷". promisc가 꺼져 있어도 커널이 올려줌. 그런데 **enp0s8에서 돌려도 0건**이었으므로 promisc 여부와 무관. (교안의 promisc 요구는 미러링/브리지로 "남의 트래픽을 엿보는" IDS 구성 전용. 우리 건 라우터 포워딩 구성이라 결이 다름.)

**→ 그래서 지금 확실한 건 딱 하나:** 똑같은 인터페이스에서 **pcap 파일 읽기=6건 / 라이브=0건**, 그리고 tcpdump(라이브)는 그 패킷을 다 잡았다. 즉 문제는 **"Snort가 라이브에서 패킷을 실제로 받고 있었는가"** 하나로 수렴. 아직 근본 원인은 **미확정**.

**다음에 확정하는 결정적 한 줄 (received 숫자로 분기):**
```
sudo snort -c snort.lua -i enp0s8 -A alert_fast -k none 2>&1 | tee /tmp/s.log
# 핑 쏜 뒤 Ctrl+C → 종료 통계의 "received"(받은 패킷 수) 확인
```
- `received` ≈ 0 → **캡처 자체가 안 됨**: 인터페이스 바인딩 / DAQ 초기화 실패 / `-i` 지정 오류 의심 (스노트가 라이브 구동 중 조용히 에러났는지, 실제로 그 iface를 열었는지 로그 확인)
- `received` > 0 인데 `alert` 0 → 받았는데 매칭 안 됨 (단 pcap에서 매칭은 증명됐으므로 가능성 낮음 → 라이브/파일 DAQ 차이, TX 방향 처리 차이 의심)
- 그래도 안 되면 룰을 `<>`(양방향)로 바꾸거나 인라인(IPS, `-Q -i enp0s3:enp0s8`) 모드로 전환해 재검증

**재검증 (12/21 새벽) — 원인 위치 확정:**
- 재부팅 후 환경 복구(ip_forward, iptables MASQUERADE 재적용)하고 다시 테스트.
- **대상 확인**: 처음엔 `192.168.10.254`(= IDS 박스 자기 자신)를 핑해서 무효였음 — HOME_NET(20.0/24) 밖이고 포워딩 트래픽도 아님. 올바른 대상 `192.168.20.10`으로 재시도.
- **패킷 도달 확정**: 칼리 핑에 `From 192.168.10.254 Destination Host Unreachable` 응답 → 이 에러를 **박스가 보냈다 = echo 요청이 enp0s8에 도착했다**는 증거. 추가로 `tcpdump -ni enp0s8 icmp`에 요청·unreachable 다 찍힘(재확인). → **패킷은 분명히 enp0s8 캡처 지점까지 옴.**
- **그런데 Snort만 조용**: 경보 0건. 종료(`kill -INT`)시 `== caught int signal` → `== stopping`에서 **멈추고 Packet Statistics(received)도 안 뱉음.** (이 셧다운 멈춤 자체가 "빈 캡처에서 블로킹" = 패킷 미수신 쪽을 시사. 단정 아님.)
- **결론(범위 확정)**: tcpdump는 보는데 Snort는 못 봄 → 룰·설정·HOME_NET·promisc·대상 전부 배제되고, **남은 건 "Snort의 pcap-DAQ가 라이브에서 패킷을 탐지로 못 넘긴다" 한 곳**. (참고: 테스트 중 웹서버 20.10이 ARP 무응답 = 재부팅 후 미기동 상태였음. 탐지엔 무관하나 랩 완전 복구 시 웹서버도 재기동 필요.)

**차기 프로젝트 출발점 (여기부터 이어서):**
1. **af_packet DAQ로 교체** — `--daq afpacket` (pcap 대신). 라이브 캡처 경로가 다르니 증상 재현되는지.
2. **Suricata로 교차검증** — 같은 룰 포맷, 다른 엔진. Snort 고유 문제인지 환경 문제인지 가름.
3. **Snort pcap-DAQ 캡처 설정 재점검** — 인터페이스 promisc 상태(`ip link`), DAQ 스냅랩/타임아웃, `--daq-list`로 쓸 수 있는 모듈 확인, enp0s8 오프로드(`ethtool -K`)도 off.

**교훈:** 탐지기를 세우면 반드시 "**탐지기가 실제로 그 트래픽을 받고 있는가**"(received)부터 확인해야 함. 설정이 다 맞아도 **캡처 단계(인터페이스 바인딩·DAQ·방향)**가 어긋나면 "탐지는 되는데 아무것도 안 잡히는" 상태가 됨. pcap으로 떠서 `-r`로 먹여보는 게 "탐지 로직"과 "캡처"를 분리 검증하는 가장 확실한 방법이었음. + **가설은 증거로 기각될 때까지만 가설** — promisc처럼 그럴듯해도 토폴로지(목적지 MAC)로 따지면 처음부터 범인이 아닐 수 있음.
