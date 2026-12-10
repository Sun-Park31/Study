# 2026-12-10 nftables · SELinux · NAC (802.1X / MAB / RADIUS / IDS 연동)

> 오늘 흐름: firewalld 끄고 nftables 직접 설정(문법 검사, 자동 되돌리기 타이머, include) → firewalld 다시 켜고 HTTP 접속 장애(어제 리치 룰) → SELinux(라벨, mv/cp 403, restorecon, 포트 라벨, 불리언, audit) → NAC 이론(판서 한 장) → NAC 실습(R1 · SW1 · NAC1 · IDS1 · PRN)

---

## 1. 명령어 정리

### 1-1. nftables (Rocky)

```bash
sudo systemctl disable --now firewalld          # firewalld 끄기 (관리 도구는 하나만)
sudo nft list ruleset                           # 커널 규칙 전부 (firewalld 끄면 비어 있음)
sudo nft list tables                            # 테이블 목록만
sudo vi /etc/nftables/lab.nft                   # 규칙 파일 작성
sudo nft -c -f /etc/nftables/lab.nft            # 문법 검사만 (적용 X, dry run)
sudo nft -c -f /etc/nftables/lab.nft && echo OK # 성공(종료 코드 0)일 때만 OK 출력

# 안전장치: 60초 뒤 자동으로 테이블 삭제 (SSH 잠김 대비)
sudo systemd-run --unit=lab-undo --on-active=60 nft delete table inet lab
systemctl list-timers                           # 타이머 남은 시간 확인
sudo systemctl stop lab-undo.timer              # 규칙이 괜찮으면 타이머 취소

sudo nft -f /etc/nftables/lab.nft               # 실제 적용 (파일 전체가 원자적으로)
sudo nft delete table inet lab                  # 테이블 통째로 삭제

# 부팅 시 자동 적용: 설정 파일에 include
# (Rocky) /etc/sysconfig/nftables.conf 에
#   include "/etc/nftables/lab.nft"
sudo systemctl enable --now nftables
```

### 1-2. firewalld 복구 · 점검 (오늘 장애)

```bash
sudo systemctl start firewalld
sudo firewall-cmd --permanent --add-service=http      # 이미 있으면 ALREADY_ENABLED
sudo firewall-cmd --reload
sudo firewall-cmd --list-rich-rules                   # 리치 룰까지 꼭 확인
sudo firewall-cmd --permanent --remove-rich-rule='<list 출력 그대로 복사>'
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --permanent --add-port=8081/tcp
```

### 1-3. SELinux

```bash
# 상태 / 모드
getenforce                         # Enforcing / Permissive / Disabled
sestatus                           # 자세히 (현재 모드 vs 설정 파일 모드)
sudo setenforce 0 | 1              # 지금만 바꿈 (재부팅하면 원래대로)
# 영구: /etc/selinux/config 의 SELINUX=

# 라벨 보기 (-Z)
ls -Z /var/www/html
ls -lZ /var/www/html               # 권한(DAC) + 라벨(MAC) 한 번에
ps -eZ | grep httpd
id -Z
ss -tlnpZ

# 파일 라벨 고치기
sudo restorecon -v /var/www/html/moved1.html     # 정책에 정해진 라벨로 되돌림
sudo restorecon -Rv /var/www/html                # 디렉터리 전체
sudo chcon -t httpd_sys_content_t 파일            # 임시 변경 (restorecon 하면 날아감)
sudo semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?"   # 영구 규칙 등록
sudo restorecon -Rv /web                                          # 등록한 규칙 적용

# 포트 라벨
sudo semanage port -l | grep -w http_port_t
sudo semanage port -l | grep -w 8081
sudo semanage port -a -t http_port_t -p tcp 8081   # 추가 (이미 있으면 modify로 처리)
sudo semanage port -m -t http_port_t -p tcp 8081   # 다른 type → 변경
sudo semanage port -d -t http_port_t -p tcp 8081   # 내가 추가한 것 삭제
sudo semanage port -l -C                           # 이 서버에서 바꾼 것만 (Customized)

# 불리언
getsebool -a | grep httpd
sudo setsebool httpd_can_network_connect on        # 지금만
sudo setsebool -P httpd_can_network_connect on     # 영구 (-P)

# 거부 로그 (AVC)
sudo ausearch -m AVC -ts recent
sudo ausearch -m AVC -ts recent | audit2why        # 왜 막혔는지 + 해결 방법
sudo sealert -a /var/log/audit/audit.log           # setroubleshoot 설치 시, 설명 + 해결책
sudo tail -f /var/log/audit/audit.log
```

### 1-4. Apache 포트 변경 실습

```bash
echo 'Listen 8081' | sudo tee /etc/httpd/conf.d/lab8081.conf   # echo에는 sudo 불필요
sudo systemctl restart httpd
sudo journalctl -u httpd -n 20
sudo journalctl -xeu httpd
```

### 1-5. 로그 확인

```bash
systemctl status <서비스>             # 1순위: 상태 + 최근 로그 몇 줄
journalctl -u <서비스> -xe           # 서비스 로그 + 설명
journalctl -k -f                     # 커널 (방화벽 LOG, 드라이버)
sudo tail -f /var/log/messages       # Rocky 일반 로그 (rsyslog)
sudo tail -f /var/log/secure         # Rocky 인증
sudo tail -f /var/log/audit/audit.log   # 감사 로그 (SELinux AVC 등)
sudo tail -f /var/log/httpd/error_log   # 앱 자체 로그
```

### 1-6. R1 (Cisco ISR 2911) — Router-on-a-stick + DHCP + ACL

```
en
conf t
int gi0/0
 no shutdown
int gi0/0.10
 encapsulation dot1Q 10
 ip addr 192.168.10.1 255.255.255.0
int gi0/0.20
 encapsulation dot1Q 20
 ip addr 192.168.20.1 255.255.255.0
int gi0/0.99
 encapsulation dot1Q 99
 ip addr 192.168.99.1 255.255.255.0
exit

ip dhcp excluded-address 192.168.10.1 192.168.10.99
ip dhcp excluded-address 192.168.20.1 192.168.20.9
ip dhcp pool STAFF
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
ip dhcp pool GUEST
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
exit

ip access-list extended GUEST-IN
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255
 permit ip any any
exit
int gi0/0.20
 ip access-group GUEST-IN in
end

show access-lists
show ip int brief
show ip route
show ip dhcp binding | pool | conflict
```

### 1-7. SW1 (Cisco 2960) — VLAN · 트렁크 · 관리 IP

```
conf t
vlan 2
 name REGISTRATION
vlan 3
 name ISOLATION
vlan 10
 name STAFF
vlan 20
 name GUEST
vlan 99
 name MGMT
exit

int gi0/1                                  ! R1 연결
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99

int vlan99                                 ! 스위치 관리 IP
 no shutdown
 ip addr 192.168.99.2 255.255.255.0
exit
ip default-gateway 192.168.99.1

int fa0/1                                  ! NAC1 eth0 (관리)
 switchport mode access
 switchport access vlan 99
int fa0/2                                  ! NAC1 eth1 (등록망)
 switchport mode access
 switchport access vlan 2
int fa0/3                                  ! NAC1 eth2 (격리망)
 switchport mode access
 switchport access vlan 3
int fa0/5                                  ! IDS1 mgmt0
 switchport mode access
 switchport access vlan 99
int fa0/6                                  ! SRV1
 switchport mode access
 switchport access vlan 10
end

show vlan brief
show interfaces trunk
show ip int brief
show run | include default-gateway
ping 192.168.99.1
```

### 1-8. SW1 — AAA · RADIUS · 802.1X · MAB

```
conf t
aaa new-model
aaa authentication dot1x default group radius
aaa authorization network default group radius
aaa accounting dot1x default start-stop group radius
dot1x system-auth-control

radius server NAC1
 address ipv4 192.168.99.10 auth-port 1812 acct-port 1813
 key Nac#Key1
exit

aaa server radius dynamic-author           ! CoA 받기
 client 192.168.99.10 server-key Nac#Key1
exit

int range fa0/11 - 14                      ! 사용자 포트
 switchport mode access
 authentication port-control auto
 mab
 dot1x pae authenticator
 dot1x timeout tx-period 3
 authentication event fail action authorize vlan 2
 authentication event server dead action authorize vlan 10
end

test aaa group radius alice P@ssl legacy   ! privileged EXEC에서 (config 모드면 do 붙이기)
show aaa server radius dynamic-author
show run
```

### 1-9. SW1 — SPAN (IDS로 트래픽 복사)

```
conf t
monitor session 1 source vlan 10
monitor session 1 destination interface fa0/4   ! IDS1 eth0
end
show monitor session 1
```

### 1-10. NAC1 (PacketFence 스타일 + FreeRADIUS)

```bash
ping 192.168.99.2 / 192.168.10.10 / 192.168.10.50
radius client add 192.168.99.2 Nac#Key1 SW1       # 스위치를 RADIUS 클라이언트로 (키 일치 필수)

pfcmd role add staff vlan 10       # (화면에선 staff는 add, guest는 vlan으로 설정)
pfcmd role vlan guest 20
radius user add alice P@ssl role staff
radius user add bob BOB!pw role staff

pfcmd vlan registration 2
pfcmd vlan isolation 3
pfcmd interface eth1 192.168.2.1/24 registration   # 등록망: DHCP + DNS + 포털
pfcmd interface eth2 192.168.3.1/24 isolation      # 격리망: DHCP + DNS + 포털
pfcmd vlan view
pfcmd interface view

cat /var/log/freeradius/radius.log
pfcmd security_event view
pfcmd security_event disable 1100001
pfcmd security_event add 1200001 ids:1000002 IDS1 telnet attack alert
radius mac add 00-0C-29-BE-67-C6 vlan 10 printer   # MAB 허용 목록
pfcmd node view all
pfcmd reevaluate_access <MAC>
tail -f /usr/local/pf/logs/packetfence.log
```

### 1-11. IDS1 (Snort 3)

```bash
mgmt 192.168.99.30/24 192.168.99.1     # 관리 IP + 게이트웨이
syslog 192.168.99.10                   # 알람을 NAC1:514/udp로 전송
```

```
# local.rules — action proto src sport -> dst dport (options;)
alert icmp any any -> $HOME_NET any (msg:"ICMP Ping detected"; itype:8; sid:1000001; rev:1;)
alert tcp any any -> $HOME_NET 23 (msg:"Telnet connection attempt"; flags:S; sid:1000002; rev:1;)
alert tcp any any -> $HOME_NET 22 (msg:"SSH connection attempt"; flags:S; sid:1000003; rev:1;)
alert tcp any any -> $HOME_NET any (msg:"Possible port scan (many SYNs)"; flags:S; detection_filter:track by_src, count 8, seconds 10; sid:1000004; rev:1;)
alert tcp any any -> $HOME_NET 80 (msg:"Directory traversal pattern in URI request"; content:"../"; sid:1000005; rev:1;)
alert tcp any any -> $HOME_NET 80 (msg:"SQL injection attempt in URI"; http_uri; content:"' or "; nocase; sid:1000006; rev:1;)
alert tcp any any -> $HOME_NET 80 (msg:"XSS attempt in URI"; http_uri; content:"<script"; nocase; sid:1000007; rev:1;)
```

### 1-12. PRN (Windows)

```powershell
ipconfig /all
ping 192.168.10.1
```

---

## 2. 어려운 부분 (오늘 헤맨 곳)

### 2-1. firewalld 다시 켰더니 HTTP 접속 실패 → 범인은 어제 리치 룰

**증상**
```
curl: (7) Failed to connect to 192.168.56.30 port 80 after 0 ms: Couldn't connect to server
```

**따라간 순서**
1. httpd는 1시간 넘게 정상 동작 중(`listening on: port 80`) → 서비스 문제 아님
2. 직전에 `systemctl start firewalld` → 방화벽 의심
3. `--add-service=http` → `Warning: ALREADY_ENABLED: http` → 서비스는 이미 열려 있음
4. `nft list tables` → `table inet firewalld`만 있음 → 아침에 만든 lab 테이블은 없음
5. `--list-rich-rules` → **어제 넣은 `source address="192.168.56.20/32" port port="80" protocol="tcp" reject`** 발견
6. 제거 + reload → 해결

**원리**
- `0 ms`에 바로 거절 = **REJECT**(회신을 보냄). DROP이었으면 타임아웃까지 기다렸을 것 (어제 3-9)
- firewalld는 존 안에서 **deny 계열 리치 룰을 allow(서비스·포트)보다 먼저** 평가함 (어제 3-7의 ③ → ④). 그래서 http 서비스를 열어도 .20에서 오는 80 접속은 reject가 이김
- 리치 룰은 `--permanent`로 넣었기 때문에 firewalld를 껐다 켜도 **설정 파일에서 그대로 되살아남**
- 교훈: "서비스 목록에 있으니 열려 있다"로 끝내지 말고 **`--list-all`의 rich rules 줄까지** 볼 것. 실습이 끝나면 테스트용 룰은 지우기

### 2-2. lab 테이블이 왜 없었을까 → 자동 되돌리기 타이머

- 아침에 `systemd-run --on-active=60 nft delete table inet lab`으로 **60초 뒤 테이블 삭제** 타이머를 걸고 적용함
- 규칙이 잘 동작해도 **타이머를 취소하지 않으면 60초 뒤 그대로 삭제됨** → 그래서 나중에 `nft list tables`에 lab이 없었을 가능성이 가장 큼
- 정석 흐름: 타이머 걸기 → 적용 → SSH 살아 있는지 확인 → **`systemctl stop lab-undo.timer`로 취소**
- SSH가 끊겼다면? 아무것도 안 해도 60초 뒤 자동 복구 → 이게 dead man's switch
- 네트워크 장비에도 같은 개념이 있음: 시스코 `reload in 5`, 주니퍼 `commit confirmed`

### 2-3. nft 문법 에러 `falgs timeout`

```
/etc/nftables/lab.nft:9:3-7: Error: syntax error, unexpected string
                falgs timeout
```
- `flags` 오타. 에러의 `9:3-7` = **9번째 줄 3번째부터 7번째 글자**
- `nft -c`로 적용 전에 잡아서 피해 없음. 실서버 설정은 항상 **검사 → 적용**
- 같은 역할을 하는 검사 명령: `nginx -t`, `sshd -t`, `visudo -c`, `apachectl configtest`

### 2-4. SELinux 포트 실습 (Listen 8081) — 원리 다시 보기

**일어난 순서**
1. `Listen 8081` 추가 → `systemctl restart httpd` **실패**
2. `journalctl -u httpd`:
   ```
   (13)Permission denied: AH00072: make_sock: could not bind to address ...:8081
   no listening sockets available, shutting down
   ```
3. `firewall-cmd --add-port=8081/tcp` + reload → 재시작 **또 실패**
4. `semanage port -a -t http_port_t -p tcp 8081` → `Port tcp/8081 already defined, modifying instead`
5. `semanage port -l | grep -w http_port_t` → 목록 맨 앞에 8081 추가됨
6. 재시작 **성공**

**왜 방화벽을 열어도 안 됐나**
- 실패 지점은 **httpd가 포트를 여는(bind) 순간**. 아직 패킷은 한 개도 오가지 않았음
- 방화벽은 "들어오는 패킷"을 거르는 문지기라 bind와 무관
- bind를 막은 건 SELinux: `httpd_t` 프로세스는 `http_port_t` 라벨이 붙은 포트에만 bind 가능. 8081은 그 목록에 없었음
- `(13)` = 리눅스 에러 번호 13번 **EACCES(Permission denied)**. root로 돌아도 MAC(SELinux)은 통과 못 함

| 단계 | 막는 주체 | 증거 | 해결 |
|---|---|---|---|
| httpd가 포트를 연다 (bind) | **SELinux** | journal의 `Permission denied ... bind`, `ausearch -m AVC` (name_bind) | `semanage port -a -t http_port_t` |
| 클라이언트 패킷이 들어온다 | **방화벽** | curl이 `0 ms`에 거절, `--list-all` | `--add-port` + reload |

→ 둘은 서로 다른 문. **둘 다 열어야** 밖에서 접속됨

**`already defined, modifying instead`의 뜻**
- 8081은 원래 **다른 type으로 이미 등록**된 포트였음 (RHEL 계열 기본 정책에선 보통 `transproxy_port_t`. `semanage port -l | grep -w 8081`로 확인)
- 포트 하나에 type 하나라서 semanage가 "새로 추가" 대신 "기존 등록을 http_port_t로 변경"으로 처리
- 원래 8081을 쓰던 서비스(투명 프록시 등)가 있었다면 그쪽이 깨질 수 있다는 뜻 → 실무에선 **이미 정의된 포트를 빼앗기보다 비어 있는 포트를 쓰는 게** 안전
- 에러처럼 보여서 헷갈리기 쉽지만 **정상 처리 메시지**임

**왜 reload 없이 바로 적용됐나**
- `semanage`는 정책 저장소를 고치고 **커널 정책도 즉시 다시 로드**함 → 한 번에 **즉시 + 영구**
- 그만큼 명령 하나가 몇 초씩 걸림 (정책을 다시 빌드해서 올림)

### 2-5. `tee` 뒤에 `Listen 8081`을 또 붙인 실수

```bash
sudo echo 'Listen 8081' | sudo tee /etc/httpd/conf.d/lab8081.conf Listen 8081
```
- `tee`는 뒤의 인자를 **전부 파일 이름**으로 받음 → 파일 3개에 같은 내용이 써짐
  - `/etc/httpd/conf.d/lab8081.conf` (의도)
  - 현재 위치의 `Listen`, `8081` (쓰레기 파일) → 홈 디렉터리(/root)에서 `rm Listen 8081`로 정리
- 어제 `nc - lk 8080`과 같은 원리: **셸은 공백으로 인자를 자르고(word splitting), 프로그램은 받은 인자를 자기 방식대로 해석**. 에러 없이 조용히 엉뚱한 일을 하는 오타가 제일 위험
- `sudo echo`의 sudo는 불필요. 권한이 필요한 건 파일에 쓰는 `tee` 쪽
- `sudo echo ... > /etc/...`가 안 되는 이유: `>` 리다이렉션은 **sudo가 아니라 지금 내 셸이** 일반 권한으로 처리 → Permission denied. 그래서 `| sudo tee`로 우회
- `tee -a` = 덮어쓰기 대신 이어 붙이기 (`>` vs `>>`)

### 2-6. NAC 실습 오타 · 문법 실수 모음

| 친 것 | 결과 | 원인 / 올바른 것 |
|---|---|---|
| `sh vlan brieg` | `% Invalid input` | `brief` 오타. `^`가 틀린 위치를 가리킴 |
| `cof t` | `% Invalid input` | `conf t` |
| `address ipv4 ... accept-port 1813` | `% Invalid input` | `acct-port` (accounting) |
| config 모드에서 `test aaa ...` | `% Invalid input` | exec 명령 → `end` 후 실행하거나 `do test aaa ...` |
| `monitor session 1` | `% Incomplete command` | 뒤에 `source` / `destination`이 와야 함 (`?`로 확인한 게 정답) |
| `pfcmd in eth1 ...` | 도움말만 출력 | 시스코처럼 줄여 쓰기 안 됨 → `pfcmd interface eth1 ...` |
| `pfcmd security_event_view` | 도움말만 출력 | 밑줄 아니고 띄어쓰기: `security_event view` |
| `raidius mac add ...` | `command not found` | `radius` |
| IDS `mgmt ... 192.168.99` | 게이트웨이가 `192.168.99`로 들어감 | `192.168.99.1`까지 써야 함 |

- 시스코 IOS는 **줄임말을 허용**(`sh`, `in`, `conf t`)하지만, 리눅스 기반 도구(pfcmd)는 보통 허용 안 함
- 시스코 `^` 마커 = "여기서부터 이해 못 했다". 에러 위치 찾는 단서

### 2-7. 수업을 손으로만 따라간 날

- 오후에 업무가 겹쳐서 라우터는 따라 치고, 스위치는 이해 없이 맞춰 넣는 데 급급했음
- 결과물은 강사님 화면과 **완전히 일치**(VLAN 포트 배치, 트렁크, Vlan99, 게이트웨이 ping) → 재료는 확보
- 이해는 아래 3장에서 판서 단계와 설정을 한 줄씩 맞대어 보면서 채우기

---

## 3. 내용 정리

### 3-1. nftables 직접 다루기

- firewalld를 끄자 `nft list ruleset`이 비었음 → firewalld 규칙의 정체는 **nftables 테이블(`inet firewalld`)**이었다는 걸 직접 확인 (어제 3-3, 3-16)
- 테이블 → 체인 → 규칙 구조. `inet` 패밀리 = IPv4 + IPv6를 한 테이블에서
- `nft -f`는 **원자적(atomic)** 적용: 파일 전체가 다 들어가거나 하나도 안 들어감. iptables처럼 한 줄씩 넣다가 반쯤 적용되는 상태가 없음
- **set + `flags timeout`**: 원소마다 만료 시간을 둘 수 있는 집합 → "이 IP 10분 차단" 같은 **자동 만료 차단 목록**. fail2ban, SOAR 자동 차단의 기본 재료
- 부팅 시 적용: Rocky는 `/etc/sysconfig/nftables.conf`에서 `include`로 파일을 불러오고 `nftables.service`가 부팅 때 적재. 단, **firewalld와 nftables.service를 동시에 쓰지 않기** (관리 주체는 하나)
- bash 곁가지: `A && B`(A 성공 시 B), `A || B`(A 실패 시 B), `echo $?`(직전 종료 코드). `nft -c -f 파일 && echo OK || echo FAIL`

### 3-2. SELinux는 왜 하는가

**방화벽만으로는 부족한 이유**
- 웹 서비스를 하려면 80은 열어 둬야 함. 공격은 대부분 **열린 그 포트**로 들어옴 (SQLi, 파일 업로드 취약점 등)
- 들어온 공격자는 **httpd 프로세스 권한**을 쥐게 됨. 이 시점부터 방화벽은 할 일이 없음

**DAC의 한계**
- rwx 권한은 "**누가(사용자)**"만 봄. apache 사용자가 읽을 수 있는 건 다 읽힘
- 파일 주인이 `chmod 777`로 권한을 풀 수 있음
- **root면 전부 통과**

**SELinux(MAC)가 하는 일**
- "**어떤 프로세스(type)가** 무엇에 접근하나"를 정책으로 고정
- httpd(`httpd_t`)는 웹 파일(`httpd_sys_content_t`) 읽기, 웹 포트(`http_port_t`) bind만 가능
- httpd가 털려도 `/etc/shadow` 못 읽고, 아무 포트에나 백도어 못 띄움 → **피해 범위 제한(containment)**
- 비유: DAC = 사원증만 있으면 건물 어디든 / SELinux = **부서별 출입 가능 층이 정해진 회사**

**모드**

| 모드 | 동작 |
|---|---|
| Enforcing | 위반을 막고 로그도 남김 (Rocky 기본) |
| Permissive | 막지 않고 로그만 (정책 테스트용) |
| Disabled | 꺼짐 (라벨링도 안 함) |

- 레드햇 계열 = SELinux, 우분투 = **AppArmor**. firewalld/ufw처럼 계열별로 기본 도구가 갈리는 패턴
- 역사: 미국 **NSA**가 만들어 2000년에 공개
- 실제 사례: **CVE-2019-5736**(runc 컨테이너 탈출). 레드햇은 SELinux Enforcing이면 막힌다고 공지 → 컨테이너와 호스트 파일을 라벨로 분리했기 때문

### 3-3. 라벨(보안 컨텍스트) 읽기 (질문: `-Z` 하면 라벨 볼 수 있는 거야?)

**네.** `ls -Z`, `ps -Z`, `id -Z`, `ss -Z`처럼 라벨 보는 옵션은 **`-Z`로 통일**돼 있음.

```
system_u:object_r:httpd_sys_content_t:s0  index.html
```

| 칸 | 이름 | 뜻 |
|---|---|---|
| `system_u` | user | SELinux 사용자 (리눅스 계정과 별개) |
| `object_r` | role | 역할 (파일은 거의 object_r) |
| `httpd_sys_content_t` | **type** | **허용/차단을 가르는 핵심 칸** |
| `s0` | level | 보안 등급 (MLS) |

- 정책은 "`httpd_t`는 `httpd_sys_content_t`를 읽을 수 있다"처럼 **type끼리의 관계**로 적힘 = **Type Enforcement(TE)**
- 이름 끝 관례: `_u` user, `_r` role, `_t` type
- 파일 라벨은 파일 시스템 **확장 속성(xattr)**에 저장 → `getfattr -n security.selinux 파일`. xattr 미지원 파일 시스템으로 옮기면 라벨 소실
- 관제: `ps -eZ`에서 **`httpd_t` 아래에서 bash/sh가 돈다** = 웹셸 침투의 대표 신호

### 3-4. mv vs cp — 타입에 따라 403 (메모: "옮겨도 보고 복사도 해 봤는데 403 나오기도 하네")

| 명령 | 라벨 | 홈에서 만든 html을 `/var/www/html`로 |
|---|---|---|
| `mv` | **원래 라벨을 들고 감** (`user_home_t`) | httpd가 못 읽음 → **403** |
| `cp` | **도착 위치의 라벨을 새로 받음** (`httpd_sys_content_t`) | 정상 |
| `cp -a`, `cp --preserve=context` | 원래 라벨 유지 | 403 |

- `mv`는 파일 내용을 옮기는 게 아니라 **이름표(디렉터리 항목)만 옮김** (같은 파일 시스템이면 inode 그대로) → 라벨(xattr)도 그대로
- `cp`는 **새 파일을 만드는 것** → 새 파일은 디렉터리 기본 라벨을 받음
- 해결: `restorecon -v 파일` → 정책(`semanage fcontext`)에 정의된 "이 경로의 원래 라벨"로 되돌림
- `chcon` vs `semanage fcontext`: chcon은 임시(다음 restorecon이나 전체 relabel에서 날아감), semanage fcontext + restorecon이 영구
- 403의 원인이 DAC(rwx)인지 MAC(SELinux)인지는 `ls -lZ` 한 줄로 같이 확인

### 3-5. 포트 라벨

- 자주 쓰는 포트는 **이미 type이 정의**돼 있음: `http_port_t` = 80, 81, 443, 488, 8008, 8009, 8443, 9000
- 웹 서버를 다른 포트에 띄우려면 그 포트를 `http_port_t`로 등록해야 함 (2-4 참고)
- `semanage port -l -C` = 기본 정책 말고 **이 서버에서 손댄 것만**. 침해 점검 때 "누가 정책을 바꿨나" 확인용
- 관제: 공격자가 백도어 포트를 쓰려고 SELinux 포트 정책을 슬쩍 바꿀 수도 있음 → `-C` 목록 + 정책 변경 audit 기록(`ausearch -m MAC_POLICY_LOAD`, `USER_MAC_POLICY_LOAD`)

### 3-6. 불리언

- 정책을 새로 짜지 않고 **미리 만들어 둔 스위치를 켜고 끄는** 기능
- 예: `httpd_can_network_connect`(httpd가 다른 서버로 접속 → 리버스 프록시에 필요), `httpd_enable_homedirs`(사용자 홈 디렉터리 웹 공개), `httpd_can_network_connect_db`(DB 접속)
- `setsebool`은 지금만, **`-P`를 붙여야 영구**. firewalld `--permanent`처럼 빼먹기 쉬운 단골 실수

**지금만 vs 영구 패턴에 추가 (어제 3-17 이어서)**

| 도구 | 지금만 | 영구 |
|---|---|---|
| SELinux 모드 | `setenforce` | `/etc/selinux/config` |
| 불리언 | `setsebool` | `setsebool -P` |
| 파일 라벨 | `chcon` | `semanage fcontext` + `restorecon` |
| 포트 라벨 | (없음) | `semanage port` (즉시 + 영구) |

### 3-7. audit — "문제부터 해결법까지 적혀 있네" (메모: audit 뭐여)

- **auditd** = 커널의 감사(audit) 기능이 남기는 기록을 받아 `/var/log/audit/audit.log`에 쓰는 데몬
- SELinux가 막으면 여기에 **AVC denied** 줄이 남음:
  ```
  type=AVC msg=audit(...): avc:  denied  { name_bind } for  pid=3288 comm="httpd" src=8081
  scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:transproxy_port_t:s0 tclass=tcp_socket
  ```
  → 누가(`scontext` httpd_t), 무엇을(`tcontext` 포트 type), 어떤 행동을(`name_bind`) 하려다 막혔는지
- 사람이 읽기 어려워서 도구가 있음:
  - `audit2why`: 왜 막혔는지 + "이 불리언을 켜라" 같은 해결책
  - `sealert`(setroubleshoot): 문장으로 설명 + 해결 명령까지 제시. 설치돼 있으면 `/var/log/messages`에도 `SELinux is preventing ... run sealert -l ...` 요약이 남음 → 수업에서 본 "해결법까지 적힌" 화면이 이것
- `audit2allow`: 막힌 기록으로 **허용 정책 모듈을 자동 생성**. 편하지만 "막힌 걸 전부 허용"하는 거라 공격 시도까지 허용될 수 있음 → 원인을 이해한 뒤에만
- 관제: AVC는 "하면 안 되는 걸 시도했다"는 증거. 정상 서비스에서 AVC가 쏟아지면 침투 신호일 수 있음. 공격자의 `setenforce 0`은 어제 본 로그 끄기와 같은 **MITRE T1562(Impair Defenses)** → Enforcing에서 Permissive로 바뀌는 순간 자체가 탐지 포인트

### 3-8. /var/log/audit와 /var/log/messages 차이 (질문)

| | `/var/log/audit/audit.log` | `/var/log/messages` |
|---|---|---|
| 쓰는 주체 | **auditd** (커널 audit 서브시스템) | **rsyslog** (journald에서 받아서) |
| 내용 | SELinux AVC, 로그인·권한 변경, 감시 규칙(auditctl)에 걸린 시스템 콜 | 서비스 시작/종료, 커널 메시지, 일반 시스템 이벤트 |
| 목적 | **보안 감사** (누가 무엇을 했나 증거) | **운영** (무슨 일이 있었나) |
| 조회 도구 | `ausearch`, `aureport`, `audit2why` | `tail`, `grep`, `journalctl` |
| 권한 | root만 읽기 (기본 0600) | root, 일부 그룹 |

- 감사 로그는 증거 성격이라 별도 데몬이 관리하고, 디스크가 차면 **시스템을 멈추게** 설정할 수도 있음(감사 누락 방지)
- 관제에선 둘 다 SIEM으로 보내되, audit.log는 **침해 분석의 핵심 증거**로 취급

### 3-9. 로그는 보편적으로 어떤 순서로 확인하는가 (질문)

**원칙: 좁은 범위(문제 난 서비스)에서 넓은 범위(시스템 → 보안 → 커널)로, 시간을 맞춰서**

| 순서 | 볼 것 | 명령 | 오늘 예 |
|---|---|---|---|
| 1 | 서비스 상태 요약 | `systemctl status 서비스` | httpd failed 확인 |
| 2 | 서비스 로그 | `journalctl -u 서비스 -xe`, `-n 50` | `(13)Permission denied ... bind` |
| 3 | 앱 자체 로그 | `/var/log/httpd/error_log`, `access_log` | 403이면 access_log에 기록 |
| 4 | 보안 로그 | `ausearch -m AVC -ts recent`, `/var/log/secure` | SELinux가 막았나 |
| 5 | 시스템 전체 | `journalctl --since "10 min ago"`, `/var/log/messages` | 같은 시각 다른 이벤트 |
| 6 | 커널 | `journalctl -k`, `dmesg` | 방화벽 LOG, 디스크·NIC 오류 |

- "저널시티엘로 확인이 항상 최우선"(메모) = 1·2번. systemd 시대엔 대부분 서비스 로그가 journald로 먼저 모이기 때문
- **에러 메시지 원문을 그대로 읽는 게** 가장 빠름. 오늘도 `Permission denied`에서 SELinux, `0 ms`에서 REJECT를 바로 짚을 수 있었음
- 네트워크 문제는 어제 순서와 합치면: 도착했나(tcpdump) → 방화벽(카운터, 로그) → **SELinux(AVC)** → 서비스가 받았나(ss, 서비스 로그) → 응답했나(curl -v)
- 관제 관점: 사건 하나를 여러 로그에서 **시각(timestamp)으로 이어 붙이는 것** = 타임라인 분석. SIEM이 자동으로 해 주는 일

### 3-10. NAC 큰 그림 (판서 한 장 정리)

**한 줄 정의**: "누구의 기기인지, 안전한지" 확인한 뒤 들여보내고, 필요한 곳만 열어 주는 것
- 방화벽은 **들어온 통신이 어디로 가는지**를 봄 / NAC는 그보다 먼저 **이 기기가 들어와도 되는지**를 정함
- SELinux가 "서버 안 프로세스"의 최소 권한이라면, NAC는 "네트워크에 붙는 기기"의 최소 권한

**비유 5가지 (회사 출입 통제)**

| 기능 | 비유 | NAC에서는 | 오늘 실습 |
|---|---|---|---|
| 인증 | 출입증 찍어야 게이트 열림 | 등록된 사용자·기기인가 | 802.1X(alice, bob), MAB(프린터 MAC) |
| 상태 점검 | 노트북 반입 시 보안 검사 | 백신·패치·금지 SW | (실습 범위 밖, 에이전트 방식 필요) |
| 역할별 접근 | 직원은 사무실, 방문객은 회의실만 | 부서·기기별 다른 망 | role staff → VLAN 10, guest → 20 |
| 가시성 | 출입 기록이 남음 | 언제·어떤 기기·어디에 | `radius.log`, `AUTHMGR` 로그, accounting |
| 사후 통제 | 수상하면 출입증 정지 | 연결 뒤에도 격리·차단 | IDS 알람 → security_event → CoA → VLAN 3 |

**동작 6단계 ↔ 오늘 로그**

| 단계 | 내용 | 오늘 실습에서 |
|---|---|---|
| ① 탐지 | 새 기기 연결 | 포트 up → `%AUTHMGR-5-START: Starting 'dot1x'` |
| ② 식별·인증 | 누구? 무슨 기기? | dot1x 시도 → `no response` → `Starting 'mab'` → `%MAB-5-SUCCESS` |
| ③ 상태 점검 | 백신·패치 | (생략) |
| ④ 정책 결정 | 허용 / 치료 / 게스트 / 차단 | NAC1이 "프린터 MAC → VLAN 10" 응답 |
| ⑤ 적용 | VLAN 지정·ACL | `%AUTHMGR-5-VLANASSIGN: VLAN 10 assigned to Fa0/12` |
| ⑥ 지속 감시 | 이상 시 재격리 | `%AUTHMGR-5-COA: CoA bounce-host-port received from 192.168.99.10` |

- ①-⑤ = **사전 통제**(접속 전에 막음), ⑥ = **사후 통제**(접속한 뒤에도 계속 확인)

### 3-11. 802.1X 구성 3요소

```
[Supplicant]  ──EAP(EAPoL)──  [Authenticator]  ──RADIUS(UDP 1812/1813)──  [Auth Server]
 PC·폰                         SW1                                         NAC1 (FreeRADIUS)
 출입증 내미는 직원             게이트 경비원                                 인사팀 출입 시스템
```

- **인증 전에는 포트가 닫혀 있음**. EAP 패킷만 통과시키고 나머지 트래픽은 전부 막음
- 서버가 "허용 + VLAN 20"이라고 답하면 스위치가 그 VLAN으로 포트를 엶 = **동적 VLAN 할당**
- EAP 방식: **EAP-TLS**(인증서, 가장 안전), **PEAP**(아이디·비밀번호를 TLS 터널 안에서)
- 802.1X를 못 하는 기기(프린터·CCTV) → **MAB**(MAC 주소로 인증)
- 오늘 PC들이 `no response`였던 이유: PC 쪽에 **Supplicant(802.1X 클라이언트)가 설정되지 않음** → 스위치가 EAP-Request를 보내도 대답할 주체가 없음 → MAB로 넘어감
- `dot1x timeout tx-period 3`: EAP 요청 재전송 간격(기본 30초)을 3초로 → **MAB로 빨리 넘어가게**

**SW1 AAA 설정 한 줄씩**

| 설정 | 뜻 |
|---|---|
| `aaa new-model` | AAA(인증·인가·과금) 기능 켜기. 이거 없으면 아래 전부 안 됨 |
| `aaa authentication dot1x default group radius` | 802.1X 인증은 RADIUS 서버들에게 물어봐라 |
| `aaa authorization network default group radius` | 서버가 준 **VLAN 같은 속성을 받아서 적용**해라 (동적 VLAN에 필수) |
| `aaa accounting dot1x default start-stop group radius` | 접속 시작·종료 기록을 서버로 (가시성) |
| `dot1x system-auth-control` | 스위치 전체에서 802.1X 켜기 |
| `radius server NAC1` + address + key | 서버 하나 등록. 키는 NAC1의 `radius client add ... Nac#Key1`과 **같아야** 함 |
| `aaa server radius dynamic-author` + client | NAC1이 보내는 **CoA를 받겠다** (UDP 3799) |
| `authentication port-control auto` | 이 포트는 인증해야 열림 |
| `mab` | 802.1X 실패/무응답 시 MAC으로 인증 |
| `dot1x pae authenticator` | 이 스위치가 Authenticator 역할 (PAE = Port Access Entity) |
| `authentication event fail action authorize vlan 2` | 인증 실패 기기 → **VLAN 2(등록망)** |
| `authentication event server dead action authorize vlan 10` | RADIUS 서버가 죽으면 → **VLAN 10(직원망)** (critical VLAN) |

### 3-12. VLAN 설계와 "방" (판서 4번 ↔ 실습)

| VLAN | 이름 | 판서의 방 | 게이트웨이 / 서비스 | 연결 |
|---|---|---|---|---|
| 2 | REGISTRATION | (미등록 기기 대기실) | **NAC1 eth1** 192.168.2.1: DHCP+DNS+등록 포털 | Fa0/2 |
| 3 | ISOLATION | 치료망(검역) | **NAC1 eth2** 192.168.3.1: DHCP+DNS+격리 포털 | Fa0/3 |
| 10 | STAFF | 업무망 | R1 gi0/0.10 (192.168.10.1) | SRV1 Fa0/6, 인증된 PC·프린터 |
| 20 | GUEST | 게스트망 | R1 gi0/0.20 + **GUEST-IN ACL** | 게스트 역할 |
| 99 | MGMT | (관리망) | R1 gi0/0.99 | SW1 Vlan99 .2, NAC1 eth0 .10(Fa0/1), IDS1 mgmt .30(Fa0/5) |

**오전에 던진 질문: VLAN 2, 3은 왜 트렁크(allowed 10,20,99)와 R1 서브인터페이스에 없을까? → 일부러 뺀 것**
- 등록망·격리망의 게이트웨이는 라우터가 아니라 **NAC1 자신**(eth1, eth2)
- R1은 2, 3번 망을 모름 → 그 망에 갇힌 기기는 **사내망으로 갈 길 자체가 없음**
- 그 안에서 받을 수 있는 건 NAC가 주는 IP, DNS, 포털 페이지뿐 = "포털에서 등록하거나 치료하기 전엔 아무 데도 못 감"
- 그래서 판서의 "치료망: 업데이트 서버만 → 고친 뒤 업무망"이 가능해짐. 라우팅이 없는 것 자체가 격리 장치

**IoT망은?** 판서엔 프린터·CCTV용 IoT망이 따로 있지만, 실습에선 프린터를 `radius mac add ... vlan 10`으로 **직원망**에 넣음 → 3-17 보안 포인트 참고

### 3-13. R1 설정 이해하기

**Router-on-a-stick**
- 물리 포트 하나(gi0/0)를 서브인터페이스(.10, .20, .99)로 쪼개서 VLAN마다 게이트웨이 하나씩
- `encapsulation dot1Q 10` = 이 서브인터페이스는 **802.1Q 태그 10이 붙은 프레임** 담당
- 스위치 트렁크 allowed 목록(10,20,99)과 라우터 서브인터페이스 번호가 **짝이 맞아야** 함
- 서브인터페이스 번호(.10)와 VLAN 번호(dot1Q 10)는 사실 달라도 되지만, 같게 맞추는 게 관례 (헷갈림 방지)

**DHCP**
- `excluded-address 192.168.10.1 192.168.10.99`: .1-.99는 **고정 IP용으로 비워 둠** (R1 .1, SRV1 .10, PRN .50). DHCP가 같은 주소를 나눠 주면 IP 충돌
- `excluded-address 192.168.20.1 192.168.20.9`: 게스트망은 서버가 없으니 조금만 비움
- **VLAN 99엔 DHCP 풀이 없음**: 관리망 장비(스위치, NAC, IDS)는 전부 고정 IP. 관리망에서 DHCP로 아무 기기나 주소를 받으면 안 되니까 의도적으로 없앰
- 풀에 `dns-server`가 없음 → 클라이언트가 이름 해석 불가. 실습 범위에선 문제없지만 실제론 필요
- 확인: `show ip dhcp binding`(누가 어떤 IP 받았나), `conflict`(충돌 감지)

**GUEST-IN ACL**

```
10 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255   ! 게스트 → 직원망 차단
20 deny ip 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255   ! 게스트 → 관리망 차단
30 permit ip any any                                         ! 나머지(인터넷) 허용
```
- 판서 게스트망의 "인터넷만, 사내망 차단"을 구현한 것
- **와일드카드 마스크** `0.0.0.255` = 서브넷 마스크의 반대. 0은 "맞아야 함", 255는 "상관없음" → 192.168.20.x 전체
- 위에서부터 **첫 번째로 맞는 줄**이 결정 (iptables와 같음). 끝에는 보이지 않는 **implicit deny any**가 있어서 30번 permit이 없으면 전부 막힘
- `in` 방향으로 **게스트 쪽 서브인터페이스(.20)**에 걸었음 → 출발지에서 가장 가까운 곳에서 거름 (확장 ACL은 출발지 가까이가 정석)
- 확인: `show access-lists`의 **매치 카운터** (어제 iptables `-v` 카운터와 같은 개념)

**OSPF 안 해도 되나? (질문)**
- 지금은 불필요. 라우터가 R1 하나뿐이고 세 망이 전부 **직접 연결(connected route)** → `show ip route`에 `C`, `L`로 이미 있음
- 라우팅 프로토콜은 **라우터끼리** 경로를 알려 주는 대화라 상대가 없으면 할 일이 없음
- 필요해지는 때: 라우터가 늘 때(저번 R17-R19 실습처럼). 인터넷으로 나갈 땐 보통 기본 경로 한 줄 `ip route 0.0.0.0 0.0.0.0 <ISP쪽 IP>`
- 보안: 나중에 OSPF를 켜면 사용자 VLAN 쪽엔 **`passive-interface`** + **OSPF 인증**. 안 그러면 게스트 노트북이 가짜 OSPF로 경로를 주입(라우팅 하이재킹)할 수 있음

### 3-14. SW1 설정 이해하기

- **VLAN** = 스위치 한 대를 논리적으로 여러 대로 쪼갬. 같은 VLAN끼리만 직접 통신, VLAN 간은 라우터(R1)를 거쳐야 함
- **access 포트** = VLAN 하나에만 속함. PC·서버·NAC 인터페이스용
- **trunk 포트** = 케이블 하나로 여러 VLAN을 실어 나름. 프레임마다 **802.1Q 태그(4바이트)**를 붙임
- `show int trunk`의 줄들:
  - Vlans allowed on trunk: 설정으로 허용한 것
  - allowed and active in management domain: 그중 스위치에 실제로 존재하는 VLAN
  - in spanning tree forwarding state and not pruned: 그중 STP가 막지 않고 실제로 전달 중인 것
- **Vlan99 SVI**(192.168.99.2) + `ip default-gateway 192.168.99.1` = 스위치 자신의 관리 주소. 이게 있어야 NAC1이 RADIUS·CoA로 스위치와 대화하고 SSH로 원격 관리 가능
- **Vlan1 shutdown**이 좋은 상태: VLAN 1은 모든 포트가 기본으로 속하는 VLAN이라 관리용으로 쓰면 아무 포트에 꽂은 기기가 관리망에 붙음 → 관리망은 99로 빼고 VLAN 1은 비우기
- Fa0/11-14가 `show vlan brief`에서 VLAN 1에 있던 이유: 인증 포트는 **고정 VLAN을 주지 않고** 인증 결과(동적 VLAN)로 정해지기 때문

### 3-15. NAC1 설정 이해하기

| 설정 | 의미 | 스위치 쪽 짝 |
|---|---|---|
| `radius client add 192.168.99.2 Nac#Key1 SW1` | 이 IP에서 오는 RADIUS 요청만 받음, 공유 비밀 키 | `radius server NAC1` + `key Nac#Key1` |
| `pfcmd role ... staff vlan 10`, `guest 20` | 역할 → VLAN 매핑 (정책 결정 ④) | 동적 VLAN 할당 ⑤ |
| `radius user add alice P@ssl role staff` | 802.1X 사용자 계정 | `test aaa group radius alice ...` |
| `pfcmd vlan registration 2`, `isolation 3` | 실패·격리 기기가 갈 VLAN | `fail action authorize vlan 2` |
| `pfcmd interface eth1 ... registration` | 등록망에서 DHCP·DNS·포털 제공 | Fa0/2 access vlan 2 |
| `pfcmd interface eth2 ... isolation` | 격리망에서 DHCP·DNS·포털 제공 | Fa0/3 access vlan 3 |
| `radius mac add <MAC> vlan 10 printer` | MAB 허용 목록 | `mab` |
| `security_event add 1200001 ids:1000002 ...` | IDS SID 1000002 알람 → 보안 이벤트 | `dynamic-author` (CoA 수신) |

- `radius.log`의 `Login OK: [alice] (from client SW1 port test)` = 스위치에서 친 `test aaa`가 서버 쪽에 남은 기록. **장비 양쪽 로그를 맞춰 보는 습관**이 관제의 기본
- `security_event disable 1100001`: "IDS 알람이면 무조건 격리"인 일반 이벤트를 끈 것. 안 그러면 **ping 알람(SID 1000001)만으로도 프린터가 격리**될 수 있음 → 대신 telnet(SID 1000002)만 콕 집어 연결. 탐지 룰과 대응 정책을 1:1로 엮는 건 SOAR 플레이북과 같은 발상

### 3-16. 프린터(PRN) 인증 흐름 따라가기

1. NAC1에서 `ping 192.168.10.50` → **100% 실패**
   - 이때는 아직 `radius mac add` 전 → 프린터 MAC은 미등록 → MAB 실패 → `fail action` → **VLAN 2(등록망)**에 갇혀 있었을 가능성이 가장 큼. 10번 망 주소(고정 IP .50)를 들고 2번 망에 있으니 응답할 수 없음
   - (윈도우 방화벽이 ICMP를 막는 경우도 흔함. 둘 다 의심해 볼 것)
2. `radius mac add 00-0C-29-BE-67-C6 vlan 10 printer`
3. 스위치 로그:
   ```
   %MAB-5-SUCCESS ... (000c.29be.67c6) on Fa0/12
   %AUTHMGR-5-VLANASSIGN: VLAN 10 assigned to Fa0/12
   %AUTHMGR-5-COA: CoA bounce-host-port received from 192.168.99.10
   %LINK-3-UPDOWN: Fa0/12 down → up
   %DOT1X-5-FAIL ... (no response)
   %MAB-5-SUCCESS → VLAN 10 assigned
   ```
   - **CoA bounce-host-port** = NAC가 "이 포트 한 번 껐다 켜"라고 명령. 포트가 튕기면 기기가 DHCP를 새로 받고 처음부터 재인증 → 바뀐 정책(VLAN 10)이 확실히 적용됨
   - 재인증도 dot1x(무응답) → MAB(성공) 순서
4. PRN에서 `ping 192.168.10.1` → 첫 번째만 timeout, 나머지 성공
   - **첫 패킷 손실 = ARP**. R1이 PRN의 MAC을 몰라서 `Who has 192.168.10.50? Tell 192.168.10.1`(ARP)을 보내는 동안 시스코 라우터는 첫 패킷을 버림. 시스코 ping에서 첫 글자가 `.`인 것과 같은 현상
   - IDS1은 echo request **4개를 모두** 탐지(SID 1000001) → 요청은 4번 다 나갔고, 첫 번째 응답만 ARP 처리 중에 빠진 것
5. MAC 표기: 시스코 `000c.29be.67c6` = 윈도우 `00-0C-29-BE-67-C6` (같은 MAC, 표기만 다름). `00-0C-29`는 **VMware**의 제조사 코드(OUI)

**TTL로 읽는 정보**
- PRN → R1 응답 `TTL=255`: 시스코 장비 기본값 255
- NAC1 → SRV1 `ttl=63`: 리눅스 기본 64에서 **라우터 하나(R1)를 거쳐** 1 감소 (99망 → 10망)
- NAC1 → SW1 `ttl=255`: 같은 99망, 시스코 장비
- 윈도우 기본 128. TTL만 봐도 OS와 거리(홉 수)를 대충 추정 가능 → nmap `-O`가 쓰는 단서 중 하나

### 3-17. SPAN과 IDS 연동

**SPAN (포트 미러링)**
- `monitor session 1 source vlan 10` → `destination interface fa0/4`: VLAN 10으로 들어오는 트래픽의 **복사본**을 Fa0/4(IDS1 eth0)로
- `RX Only`: 받는 방향만 복사
- destination 포트는 **평소 통신 기능을 잃고** 복사 전용이 됨
- IDS는 **수동(passive) 센서**: 복사본만 보니까 원래 통신에 영향 없음, 대신 직접 막지는 못함 → 막는 건 NAC(CoA)나 IPS(인라인)의 몫
- IDS1은 데이터용(eth0, SPAN)과 관리용(mgmt0, VLAN 99) 인터페이스를 분리 → 감시 대상 망에 관리 주소를 노출하지 않음

**IDS → NAC 연동 흐름 (판서 "EDR·백신 → NAC가 즉시 격리"와 같은 구조)**
```
SPAN 복사 → Snort 룰 매칭(SID 1000002 telnet)
→ syslog로 NAC1(192.168.99.10:514/udp) 전송
→ NAC1 security_event 1200001 발생
→ CoA로 스위치에 재인증/VLAN 변경 명령
→ 해당 기기 VLAN 3(격리망)
```
- 판서 2번 ⑥ 지속 감시가 이렇게 구현됨. 탐지(IDS) + 판단(NAC 정책) + 대응(CoA) = 작은 XDR/SOAR

**Snort 룰 읽기**
```
alert tcp any any -> $HOME_NET 23 (msg:"Telnet connection attempt"; flags:S; sid:1000002; rev:1;)
 │    │   │   │      │         │       │                          │        │            └ 룰 버전
 │    │   │   │      │         │       │                          │        └ 룰 번호
 │    │   │   │      │         │       │                          └ SYN 플래그만 (연결 시도 순간)
 │    │   │   │      │         │       └ 알람 메시지
 │    │   │   │      │         └ 목적지 포트
 │    │   │   │      └ 목적지(보호 대상)
 │    │   │   └ 출발지 포트
 │    │   └ 출발지 IP
 │    └ 프로토콜
 └ 동작 (alert / drop / pass ...)
```
- `sid` 1,000,000 이상 = **직접 만든 로컬 룰** 영역 (그 아래는 공식 룰셋용)
- `itype:8` = ICMP echo request(ping 요청)
- `detection_filter: track by_src, count 8, seconds 10` = **같은 출발지에서 10초에 8번 넘으면** 알람 → 포트 스캔 탐지. 어제 nmap 정리의 "1분에 포트 20개 이상" 룰과 같은 발상
- `content:"../"` = Directory traversal (경로 거슬러 올라가기)
- `http_uri; content:"' or "; nocase` = URI 안에서 SQL 인젝션 문자열을 대소문자 무시하고 찾기 (어제 3-1 보안 곁가지가 실제 룰로)
- `content:"<script"` = XSS
- **HOME_NET이 `any`** → 보호 대상을 "전부"로 잡은 상태. 실무에선 `192.168.10.0/24` 같은 내부 대역으로 좁혀야 오탐이 줄고 방향 판단이 정확해짐

### 3-18. 오늘 설정에 숨은 보안 포인트

1. **server dead → VLAN 10(직원망)**: RADIUS가 죽으면 인증 없이 **직원망을 열어 주는** 설정 = **fail-open**. 업무 중단은 막지만(가용성), 공격자가 NAC1을 DoS로 죽이면 아무 기기나 직원망에 들어옴. 반대로 VLAN 2로 보내면 fail-closed(안전하지만 업무 중단). 판서 한계 "너무 엄격하면 업무 중단"이 바로 이 트레이드오프. 실무에선 critical VLAN을 따로 두고 ACL로 최소 권한만 주기도 함
2. **MAB는 위조가 쉬움**: 프린터 MAC(00-0C-29-BE-67-C6)을 노트북에 복제하면 그 노트북이 **직원망 VLAN 10**을 받음. 그래서 판서가 "IoT망은 정해진 서버하고만 통신"이라고 따로 분리하는 것. 실습처럼 프린터를 직원망에 넣으면 MAC 위조 = 직원망 진입
3. **RADIUS 키가 `show run`에 평문**: `no service password-encryption` 상태라 `key Nac#Key1`이 그대로 보임. `service password-encryption`을 켜면 type 7로 가려지지만 **type 7은 쉽게 복호화되는 단순 난독화**. 결국 `show run` 접근 권한 통제와 설정 백업 파일 관리가 핵심
4. **RADIUS 자체의 약점**: 비밀번호 필드만 공유 비밀 + MD5로 숨기는 오래된 구조. 2024년 **Blast-RADIUS(CVE-2024-3596)** 위조 공격 → 요즘 권장은 **RadSec**(RADIUS over TLS), EAP-TLS
5. **native VLAN 1**: 트렁크 Native vlan이 1 → **VLAN 호핑(double tagging)** 공격 여지. 아무도 안 쓰는 VLAN 번호로 바꾸는 게 정석
6. **비밀번호를 명령줄에**: `test aaa ... P@ssl`, `radius user add ... P@ssl`은 명령 기록(history)·AAA 명령 로그에 남을 수 있음. 실습이니 괜찮지만 실서버에선 주의
7. **ISMS-P 2.6.1 네트워크 접근**: 판서 하단 기준. IP 관리, 단말 인증으로 비인가 접근 통제 → NAC가 이 인증 기준을 맞추는 대표 수단

### 3-19. RADIUS — `group radius`는 우리가 붙인 이름? (질문)

**아니요.** `group radius`의 `radius`는 IOS에 정해진 **키워드**로, "설정된 RADIUS 서버 전부"를 뜻함.

| 어디 | 정체 |
|---|---|
| `aaa ... group radius` | IOS 기본 그룹 (등록된 RADIUS 서버 전체) |
| `radius server NAC1` | 서버 하나에 **우리가 붙인 이름** |
| `aaa group server radius <이름>` | 서버 여러 대를 묶어 **우리가 만든 그룹** |

- RADIUS = Remote Authentication Dial-In User Service (전화 모뎀 시절 출신이라 Dial-In)
- 포트: 인증 1812, 과금 1813, CoA 3799 (모두 UDP)
- `test aaa ... legacy` 성공 = **Authenticator(SW1) ↔ Auth Server(NAC1)** 구간 정상 확인
- `dynamic-author` = **CoA(Change of Authorization)**. 서버가 나중에 "이 기기 격리해" 같은 명령을 스위치에 보내는 기능 → ⑥ 지속 감시의 실제 구현

### 3-20. dot은 뭐야? (질문) + 802.1X 같은 숫자들은 뭐야? (질문)

**dot = IEEE 802.1의 "점(.)"**. 802.1을 "에잇오투 **닷** 원"이라 읽어서 명령어에 `dot1`이 붙음.

| 명령어 | 표준 | 뜻 | 오늘 |
|---|---|---|---|
| `encapsulation dot1Q 10` | 802.1Q | VLAN 태그 | R1 서브인터페이스, 트렁크 |
| `dot1x ...` | 802.1X | 포트 인증 | SW1 NAC 설정 |

- 둘은 NAC에서 만남: **X가 방(VLAN)을 정하고, Q가 그 방까지 데려다줌**

**IEEE 802 번호 읽는 법**
```
802 . 1 X
 │    │ └ 그 그룹의 문서 이름
 │    └── 작업 그룹 (주제)
 └─────── IEEE 802 위원회 (LAN/MAN 표준)
```

| 그룹 | 주제 | 예 |
|---|---|---|
| 802.1 | 브리지·관리 (스위치) | 802.1Q VLAN, 802.1X 인증, 802.1D/802.1w STP/RSTP |
| 802.3 | 유선 이더넷 | 802.3af/at PoE, 802.3ad 링크 묶기(LACP, 지금은 802.1AX) |
| 802.11 | 무선 LAN | 802.11n/ac/ax |

- **대문자**(Q, X) = 독립 표준 / **소문자**(ac, af) = 기존 표준의 개정판
- 회사 와이파이에 계정으로 로그인하는 **WPA2/3-Enterprise** = 802.1X를 무선에 쓴 것
- "1980년 2월 시작이라 802"라는 설이 유명 (그냥 다음 순번이었다는 시각도 있음)
- 관제: 로그 속 `%DOT1X-5-FAIL`(802.1X 실패), 무선 802.11 deauthentication 프레임 폭주(강제 연결 끊기 공격) → 번호를 알면 어느 층의 사건인지 바로 보임

### 3-21. NDR · XDR · ZTNA는 뭐야? (질문)

**기준점 EDR**: 단말(PC·서버)에 에이전트를 깔고 프로세스·파일·연결을 감시, 탐지·대응(격리, 종료). `httpd_t` 밑의 bash를 잡는 게 EDR의 일

| | NDR | XDR | ZTNA |
|---|---|---|---|
| 한 줄 | 네트워크 트래픽으로 탐지 | 여러 출처를 묶어 하나의 사건으로 | 매번 검사, 필요한 앱만 연결 |
| 분류 | 탐지 | 탐지·대응 통합 | 접근 통제 |
| 오늘과 연결 | SPAN으로 트래픽 받는 IDS1의 진화형 | IDS → NAC → CoA 연동 | NAC + 최소 권한의 확장 |

- **NDR**: SPAN/TAP 트래픽 분석. 에이전트 못 까는 장비도 보임. 암호화 트래픽은 내용 대신 패턴(누가·언제·얼마나)만. 시그니처 IDS의 진화형(행위 분석, ML)
- **XDR**: EDR + NDR + 이메일 + 클라우드 + 계정 로그를 엮어 "피싱 메일 → 첨부 실행 → 내부 스캔 → 관리자 로그인"을 한 흐름으로. SIEM은 범용 수집 + 룰 직접 작성, XDR은 벤더 탐지·대응 내장. SIEM + SOAR를 직접 조립하면 XDR이 하려는 일
- **ZTNA**: 제로 트러스트("내부라서 믿지 않음"). VPN은 한 번 붙으면 내부망 전체 → ZTNA는 사용자·기기 상태를 매번 검사하고 허용된 앱 하나만 연결. 판서 "NAC가 출발점, 재택·클라우드는 ZTNA로 확장"
- 덤: **MDR** = 외부 업체가 대신 관제 (국내 보안관제 회사 업무에 가까움), **SASE** = ZTNA + 클라우드 방화벽·웹 필터 묶음
- 면접 팁: 정의보다 **"왜 나왔나"**로 답하기 (EDR·NDR만 따로 보면 공격 흐름이 끊겨 보여서 XDR)

### 3-22. 판서 5번: 구현 방식과 함께 쓰는 기술

| 구현 방식 | 특징 | 오늘 |
|---|---|---|
| 802.1X | 스위치·AP가 포트 차단, 가장 강력, 장비 지원 필요 | ✅ |
| 에이전트 | PC 프로그램으로 상태 점검, 상세하지만 설치 필요 | |
| 에이전트리스 | 트래픽·스캔으로 판단, IoT까지 가능, 점검은 얕음 | (MAB가 비슷한 위치) |
| 네트워크 센서 | ARP·DHCP로 비인가 기기 차단, 스위치 교체 불필요 | |
| 인라인 | 통신 경로 중간에서 통제, 확실하지만 장애 시 영향 큼 | |

- 네트워크 센서 방식(국내 Genian NAC가 대표)은 **ARP 스푸핑을 역이용**해서 비인가 기기의 통신을 가로막음. 공격 기법을 방어에 쓰는 사례
- 함께 쓰는 기술: 방화벽(들여보낸 뒤 통신 통제), VLAN(넣을 방), EDR·백신(감염 탐지 → 격리), IAM(사용자 인증 근거), 제로 트러스트
- 한계: 구축·예외 관리 복잡, **MAC 위조로 우회**, 너무 엄격하면 업무 중단, **허용된 기기의 내부 위협은 못 막음**
- 제품: Genian NAC(국내), Cisco ISE, Aruba ClearPass, Forescout, FortiNAC, 오픈소스 PacketFence + FreeRADIUS (오늘 NAC1이 이 스타일)

### 3-23. 오늘 채팅 질문 모음 (짧게)

- **`sudo echo ... | sudo tee`?** echo엔 sudo 불필요. `>`는 셸이 먼저 처리해서 sudo가 안 먹힘 → `| sudo tee`
- **`semanage` 추가하자마자 왜 바로 됨?** 정책 저장소 + 커널 정책을 즉시 재적재 (즉시 + 영구). firewalld처럼 reload 불필요
- **`curl`에 sudo?** 접속하는 쪽은 일반 권한으로 충분. 1024 미만 포트를 **여는** 쪽(서버)이나 설정 변경에만 sudo (최소 권한)
- **root로 SSH 비밀번호 로그인?** 실습망이라 OK. 실서버는 `PermitRootLogin no`가 점검 1순위, `/var/log/secure`의 root 직접 로그인 시도는 관제 대상
