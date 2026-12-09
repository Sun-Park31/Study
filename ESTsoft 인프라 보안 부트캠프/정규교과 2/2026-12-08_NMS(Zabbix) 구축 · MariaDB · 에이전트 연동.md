# 📅 2026-12-08 | NMS(Zabbix) 구축 · MariaDB · 에이전트(Ubuntu · Windows · Rocky)

> 오늘 한 줄 요약: Zabbix 서버를 세우고 에이전트 세 대를 붙였는데, 마지막에 **자동 업데이트가 만든 교착상태**를 직접 풀었다

---

## 🧰 명령어 정리

### 1. 우분투 네트워크 (netplan) · SSH

```bash
sudo vi /etc/netplan/50-cloud-init.yaml
sudo chmod 600 /etc/netplan/50-cloud-init.yaml   # 권한 경고 방지
sudo netplan apply                               # 저장한 설정 적용
sudo netplan try                                 # 적용 후 확인 안 하면 자동 원복
ip -br a                                         # 인터페이스 / IP 한눈에 보기

sudo apt install -y openssh-server               # 우분투 서버는 SSH 서버가 기본 설치 아님
systemctl status ssh
```

```yaml
# /etc/netplan/50-cloud-init.yaml — network: 는 하나만, 인터페이스는 ethernets: 아래 형제로
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      addresses:
        - 192.168.56.10/24
```

```bash
# cloud-init이 재부팅 때 netplan 파일을 덮어쓰지 못하게
echo "network: {config: disabled}" | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

### 2. 로케일

```bash
sudo locale-gen en_US.UTF-8 ko_KR.UTF-8      # 언어 팩 생성(설치)
sudo update-locale LANG=en_US.UTF-8          # 기본값 지정 (점! en_US-UTF-8 아님)
locale -a                                    # 설치된 전체 목록
locale                                       # 지금 적용 중인 값
cat /etc/default/locale                      # 기본값 기록 파일
sudo dpkg-reconfigure locales                # 메뉴로 재설정 (PDF 방식)
timedatectl                                  # 서버 시간대 확인
```

### 3. Zabbix 저장소 + 패키지 설치 (Ubuntu 24.04 서버)

```bash
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest+ubuntu24.04_all.deb
sudo dpkg -i zabbix-release_latest+ubuntu24.04_all.deb
sudo apt update

sudo apt install -y mariadb-server zabbix-server-mysql zabbix-frontend-php \
  zabbix-apache-conf zabbix-sql-scripts zabbix-agent2 zabbix-get php-curl
```

### 4. MariaDB 초기 설정 + Zabbix DB 만들기

```bash
sudo mysql_secure_installation          # 최초 보안 설정 (y/n 질문들)
sudo mysql                              # root로 DB 접속
```

```sql
create database my_zabbix_db character set utf8mb4 collate utf8mb4_bin;
create user zabbix_user@localhost identified by '<비밀번호>';
grant all privileges on my_zabbix_db.* to zabbix_user@localhost;
set global log_bin_trust_function_creators = 1;   -- 스키마 임포트 전에 잠시 허용
```

```bash
# Zabbix 테이블 자동 생성 (스키마 임포트)
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | \
  mysql --default-character-set=utf8mb4 -uzabbix_user -p my_zabbix_db

sudo mysql -e "set global log_bin_trust_function_creators = 0;"   # 임포트 끝나면 다시 막기

# 확인
sudo mysql -e "select count(*) as tables from information_schema.tables where table_schema='my_zabbix_db';"
sudo mysql my_zabbix_db -e "select mandatory from dbversion; select username from users;"
```

```sql
-- 자주 쓰는 확인 명령
show databases;
select user, host from mysql.user;
show grants for zabbix_user@localhost;
select * from users\G          -- \G : 결과를 세로(한 줄에 한 항목)로 보기
```

### 5. Zabbix 서버 설정 · 서비스

```bash
sudo vi /etc/zabbix/zabbix_server.conf            # DBName / DBUser / DBPassword 수정
sudo grep -E '^(DBName|DBUser|DBPassword)=' /etc/zabbix/zabbix_server.conf

sudo systemctl restart zabbix-server zabbix-agent2 apache2
sudo systemctl enable zabbix-server zabbix-agent2 apache2
sudo tail -f /var/log/zabbix/zabbix_server.log    # 실시간 로그 (Ctrl+C로 종료)
```

- 웹 접속: `http://서버IP/zabbix` → 첫 설치 마법사 → 로그인 `Admin` / `zabbix`

### 6. 에이전트 (Ubuntu)

```bash
sudo apt install -y zabbix-agent2
sudo vi /etc/zabbix/zabbix_agent2.conf    # Server= / ServerActive= / Hostname=
sudo systemctl restart zabbix-agent2
sudo systemctl enable zabbix-agent2
sudo ss -tlnp | grep 10050                # 에이전트가 10050에서 듣고 있는지
```

### 7. 서버에서 에이전트 확인 (zabbix_get)

```bash
zabbix_get -s 192.168.56.30 -k agent.ping        # 1 이면 연결 성공
zabbix_get -s 192.168.56.30 -k agent.hostname    # 에이전트에 설정된 Hostname
zabbix_get -s 192.168.56.30 -k system.hostname   # 실제 OS의 hostname
```

### 8. Rocky Linux 9 에이전트

```bash
# IP 설정 (NetworkManager)
nmcli con show
nmcli dev status
sudo nmcli con mod enp0s8 \
  ipv4.method manual \
  ipv4.addresses 192.168.56.30/24
sudo nmcli con up enp0s8
sudo nmtui                                        # 메뉴 방식

# 기본 도구
sudo dnf install -y vim-enhanced nano grep iputils
dnf provides ping                                 # 명령어로 패키지 이름 찾기

# Zabbix 저장소 (EPEL이 있으면 /etc/yum.repos.d/epel.repo 의 [epel] 아래에 excludepkgs=zabbix* 추가)
ls /etc/yum.repos.d/
rpm -Uvh https://repo.zabbix.com/zabbix/7.0/rocky/9/x86_64/zabbix-release-latest-7.0.el9.noarch.rpm
dnf clean all
dnf install -y zabbix-agent2

# 방화벽 (firewalld)
systemctl status firewalld
firewall-cmd --state
firewall-cmd --list-all
firewall-cmd --permanent --add-port=10050/tcp
firewall-cmd --reload

# 서비스
systemctl restart zabbix-agent2
systemctl enable zabbix-agent2

# 커널 업데이트 후
uname -r                    # 실행 중인 커널
rpm -q kernel-core          # 설치된 커널들
cat /etc/rocky-release      # 로키 버전
```

### 9. systemd · 로그로 원인 찾기

```bash
systemctl status mariadb                 # 상태 + 최근 로그 몇 줄
systemctl list-jobs                      # systemd가 처리 중/대기 중인 작업 목록
sudo journalctl -u mariadb -f            # 특정 서비스 로그 실시간
sudo journalctl --since "06:40" --until "06:42" --no-pager   # 시간 범위 (서버 시간대 기준!)
sudo systemctl cancel <JOB번호>          # 대기열에서 작업 취소
sudo systemctl kill -s SIGKILL zabbix-server   # 서비스 프로세스 강제 종료
systemctl list-timers | grep apt         # 자동 업데이트 타이머 확인
tail -15 /var/log/apt/history.log        # apt 작업 기록 (작업이 끝난 뒤에 기록됨)
sudo tail -f /var/log/unattended-upgrades/unattended-upgrades-dpkg.log
free -h                                  # 메모리 / 스왑
df -h /                                  # 디스크
```

### 10. Zabbix 웹 메뉴 경로 (자주 쓰는 것)

| 하고 싶은 일 | 메뉴 경로 |
|---|---|
| 호스트 등록 / 수정 | Data collection → Hosts → Create host |
| 템플릿 연결 | 호스트 설정 → Templates 칸 |
| 수집된 값 확인 | Monitoring → Latest data |
| 문제 목록 | Monitoring → Problems |
| 그래프 | Monitoring → Hosts → 호스트의 Graphs |
| 대시보드 편집 | Dashboards → Edit dashboard → Add widget |
| 알림 조건 → 동작 | Data collection → Triggers / Alerts → Actions |
| 알림 수단 | Alerts → Media types |
| 받는 사람 주소 | Users → Users → Media 탭 |
| 자산 정보 | Inventory → Hosts |
| 수집 지연 확인 | Administration → Queue |
| 언어 · 비밀번호 | User settings → Profile |

---

## 🔥 어려운 부분 (내가 헤맨 것들)

### ① ⭐ MariaDB가 갑자기 꺼지고 다시 켜지지도 않음 — 자동 업데이트가 만든 교착상태

**증상**
- 에이전트 연결 확인(`zabbix_get`) 중에 갑자기 웹 화면에 `Database error: No such file or directory`
- `sudo systemctl start mariadb`를 쳐도 프롬프트가 안 돌아오고 계속 멈춰 있음
- 강사님 VM도 비슷한 시각에 같은 증상

**헛다리 짚은 순서**
1. 메모리/스왑 부족? → `free -h`에서 스왑 사용 `0B`, 메모리 여유 있음. `systemctl status`에도 `swap peak 0B` → ❌
2. 자동 업데이트? → `/var/log/apt/history.log`에 아침 설치 기록만 보여서 아닌 줄 앎 (사실은 맞았음. apt 기록은 **작업이 끝난 뒤에** 남기 때문에 진행 중인 작업은 안 보였던 것)
3. 해킹? → 정상 종료(`status=0/SUCCESS`)였고, 낯선 접속 흔적도 없음 → ❌
4. `journalctl --since "15:40"` → `No entries` → 서버 시간대가 **UTC**라서 KST로 넣으면 미래 시각이 됨. `06:40`으로 바꿔서 해결

**결정적 단서**
```
$ systemctl status mariadb
Active: inactive (dead) since 06:41:30 UTC
InnoDB: Shutdown completed ... status=0/SUCCESS        ← 강제 종료가 아니라 "정상 종료"

$ systemctl list-jobs
JOB   UNIT                       TYPE     STATE
4609  zabbix-server.service      restart  running
4230  mariadb.service            start    waiting
3580  apt-daily-upgrade.service  start    running      ← 자동 업데이트가 돌고 있었음

$ tail unattended-upgrades-dpkg.log
Restarting services...
 systemctl restart apache2.service mariadb.service ... zabbix-server.service
```

#### 🧩 원리: 무슨 일이 있었나

**1단계 — 자동 업데이트가 시작됨**
- 우분투에는 `apt-daily-upgrade.timer`가 있어서 **매일 정해진 시각(UTC 06시대 + 랜덤 지연)**에 보안 업데이트(unattended-upgrades)를 자동으로 돌림
- 강사님 VM도 같은 날 같은 우분투 24.04로 설치했으니 **비슷한 시각에 같이** 돌아감 → 동시에 증상이 나온 이유

**2단계 — 업데이트 중에 DB가 꺼짐**
- 업데이트 과정에서 MariaDB가 **정상 종료**됨 (06:41:30 UTC)
- 로그상 `Stopped`, `status=0/SUCCESS`, `InnoDB: Shutdown completed` → 누가 "꺼"라고 명령해서 깔끔하게 꺼진 것

**3단계 — needrestart가 서비스들을 한꺼번에 재시작**
- 우분투는 패키지를 업데이트하면 마지막에 **needrestart**가 돌면서 "바뀐 라이브러리를 쓰는 서비스들"을 **한 번에 재시작**함
- 이번엔 `systemctl restart apache2 mariadb ... zabbix-server`처럼 **mariadb와 zabbix-server가 같은 명령 안에** 들어 있었음
- `restart` = **끄기(stop) → 켜기(start)** 두 단계

**4단계 — systemd의 순서 규칙**
- Zabbix 서버는 DB가 있어야 동작하므로, 설치될 때 **"DB 다음에 켜진다"**는 순서가 정해져 있음 (켤 때는 DB → Zabbix, 끌 때는 Zabbix → DB)
- systemd 규칙: 순서 관계가 있는 두 서비스 중 **하나는 꺼지는 중이고 하나는 켜지는 중이면, "끄기"가 끝나야 "켜기"를 시작**함
- 그래서 **mariadb 켜기는 zabbix-server 끄기가 끝날 때까지 대기(waiting)**

**5단계 — Zabbix 서버는 꺼질 수가 없음**
- Zabbix 서버는 꺼지기 전에 **메모리에 모아 둔 감시 데이터를 DB에 저장**하고 끝내려 함
- 그런데 DB는 **이미 꺼져 있음** → "DB 다시 연결될 때까지 기다릴게" 하고 무한 대기
- Zabbix 서버 서비스는 종료 대기 시간 제한이 사실상 **무한대**로 설정돼 있어서 시간이 지나도 혼자 안 풀림

**6단계 — 교착상태 완성 🔄**
```
zabbix-server 끄기  ──(DB가 켜져야 끝날 수 있음)──▶  mariadb 켜기
       ▲                                                   │
       └──────(zabbix-server 끄기가 끝나야 시작 가능)───────┘

apt-daily-upgrade  ──(위의 재시작 명령이 끝나야 업데이트 종료)──▶ 같이 멈춤
내가 친 start mariadb ──(같은 작업으로 합쳐져서)──▶ 같이 대기
```
- 서로가 서로를 기다리는 **순환 대기(Circular Wait)** → 정보처리기사에서 배운 **교착상태(Deadlock)**
- 교착상태 4조건: 상호 배제 · 점유와 대기 · 비선점 · **순환 대기** → 하나만 깨면 풀림

**7단계 — 해결: 고리 하나 끊기**
```bash
sudo systemctl kill -s SIGKILL zabbix-server
```
- 버티고 있던 **zabbix-server를 강제 종료** → "끄기"가 끝남 → 줄 서 있던 **mariadb 켜기 시작** → 그다음 zabbix-server 켜기 → apt 재시작 명령도 끝남
- 교착상태 회복 방법 중 **"교착에 걸린 프로세스 하나를 강제 종료"**에 해당
- 대가: Zabbix가 아직 DB에 못 쓴 **최근 몇 분치 감시 데이터는 유실** (실습 랩이라 괜찮음)
- 강제 종료 직후 MariaDB 로그에 `Aborted connection ... Got an error reading communication packets` 경고 → 끊긴 연결의 흔적일 뿐, 한 번만 찍히고 끝

**배운 점**
- 로그의 **`Stopped`(정상 종료)**와 **`Killed`(강제 종료)**는 원인이 완전히 다름 → OOM이면 `Killed process`가 커널 로그에 남음
- `systemctl start`가 멈추면 **`systemctl list-jobs`**부터 보기 → 무엇을 기다리는지 보임
- 서버 시간대가 UTC면 `journalctl --since`도 **UTC 기준**
- apt 기록(`history.log`)은 **작업이 끝난 뒤**에 남음
- 업데이트(apt/dpkg) 진행 중엔 **절대 강제 종료 금지** — 강제 종료는 교착에 걸린 **서비스(zabbix-server)**만
- `start` 명령을 친 창은 닫아도 됨 → 실제 작업은 systemd 대기열에 남아 있음

### ② SSH 접속 `Connection timed out`
- netplan으로 enp0s8에 `192.168.45.10`을 줬는데 윈도우에서 SSH 타임아웃
- `timed out` = **아예 도착을 못 함** (네트워크 문제) / `refused` = 도착했는데 SSH 서버가 없음
- 윈도우 `ipconfig`에서 IP만 보고 `192.168.49.1` 어댑터에 맞췄는데 그것도 실패 → 그 어댑터는 **VMware**(VMnet1) 것이었음. VM은 **VirtualBox**에서 돌고 있었음
- 해결: **VirtualBox Host-Only Network** 어댑터 대역(`192.168.56.x`)으로 맞추고, VM 설정의 어댑터 2가 그 호스트 전용 네트워크에 연결됐는지 확인 → 성공 ✅
- 배운 점: IP만 보지 말고 **어댑터 이름**까지 확인하기. 우분투 서버는 설치 때 체크 안 하면 **OpenSSH 서버가 없음**

### ③ netplan 파일에 `network:`가 두 번
- enp0s8 설정을 파일 아래에 `network:` 블록째로 하나 더 붙임 → 최상위 키는 하나만, 인터페이스는 `ethernets:` 아래 **형제**로
- 저장만 하면 적용 안 됨 → `sudo netplan apply`
- YAML은 **스페이스 들여쓰기**(탭 금지)
- 파일 이름이 `50-cloud-init.yaml` = cloud-init이 만든 파일 → 재부팅 시 덮어쓸 수 있음

### ④ 로케일 이름 오타 + `locale -a`에 한글도 나온 이유
- `update-locale LANG=en_US-UTF-8` → `invalid locale settings`. 정확한 이름은 `en_US.UTF-8`(**점**)
- `locale -a`에 ko_KR도 보인 건 처음 `locale-gen`에 **두 개를 다** 적어서 설치됐기 때문. `locale -a` = 설치된 목록, `locale` = 지금 쓰는 값
- `update-locale`은 **다음 로그인부터** 적용

### ⑤ `nformation_schema` — 한 글자 오타
- `ERROR 1146 Table 'nformation_schema.tables' doesn't exist` → `i`가 빠짐
- `doesn't exist`가 나오면 일단 **철자부터** 의심
- bash로 빠르게 고치기: `^nformation^information` (직전 명령에서 글자만 바꿔 재실행)

### ⑥ `host [agent01] not found`
- 에이전트 → 서버로 메시지는 도착했는데(네트워크 정상) 서버가 "그런 호스트 모름"
- 에이전트 설정의 **`Hostname=`**과 웹의 **Data collection → Hosts의 Host name**이 **대소문자까지 똑같아야** 함 / 웹에 호스트 등록부터 해야 함
- 로그 시간은 **UTC** (05:35 UTC = 14:35 KST)

### ⑦ agent03 인터페이스가 `127.0.0.1`
- 호스트 등록 시 인터페이스 기본값 `127.0.0.1`을 그대로 둠 → **로키 IP**로 수정 (호스트 클릭 → Host 탭 → Interfaces → Agent IP → Update)
- 함정: 패시브 체크는 이 IP로 접속하므로 `127.0.0.1`이면 **서버가 자기 자신한테 물어본 값**을 agent03 데이터로 저장함 → 초록불인데 엉뚱한 데이터
- 수정 직후 서버 로그에 `not supported: not enough data` → 잠시 뒤 `became supported` = 데이터가 실제로 들어오기 시작함 (계산형 항목은 값이 2개 이상 있어야 계산 가능)

### ⑧ 로키에 우분투용 `.deb`를 받아 옴
- `zabbix-release_latest+ubuntu24.04_all.deb` → 로키에서 `dpkg: 명령이 없습니다`
- 파일 이름에 **ubuntu24.04**, 확장자 **.deb** = 데비안 계열용 → 로키(레드햇 계열)는 **.rpm** / `dnf`
- Zabbix 다운로드 페이지에서도 헤맴: 처음 간 곳은 **소스 코드**(Installation from sources) 페이지 → **Zabbix Packages** 탭으로 가서 선택
  - 7.0 LTS / **Rocky Linux** / **9** (처음에 10 선택 → 커널 이름의 `el9`로 버전 확인) / **Agent 2** (처음에 Server+Frontend 선택 → 로키는 감시 대상이라 에이전트만)
- EPEL 제외 단계: `/etc/yum.repos.d/`에 `epel.repo`가 없으면 건너뛰기. 문서의 `...`은 "원래 있던 줄 그대로"라는 뜻

### ⑨ 그 밖에 자잘한 것
- `firewalld status` → 에러. `firewalld`는 **데몬 본체** → `systemctl status firewalld` / `firewall-cmd --state`
- `zabbix_get -k agent.host` → `Unknown metric`. 정확한 키는 `agent.hostname`
- 로키에서 vim 깔다가 72개짜리 업데이트 → **커널 업데이트**의 initramfs 생성 단계가 오래 걸림. 중간에 끊지 않기
- `--permanent`만 하면 저장만 되고 적용 안 됨 → `--reload`까지

---

## 📚 내용 정리

### 1. NMS (Network Management System)
- 네트워크만이 아니라 **시스템 자산 전체**(서버, PC, 노트북, 휴대폰 등)를 관리하는 솔루션
- 수동 관리의 한계: 300개 노드면 직원이 직접 돌아다니며 OS · 메모리 · IP · 담당 부서를 기록해야 하고, 장비 교체 · OS 변경 · IP 변경 때마다 다시 방문
- NMS 도입 효과: **최초 1회 등록** 후 정보 **자동 수집** · 일정 주기로 변경 사항 반영 · **대시보드 한 곳**에서 확인

### 2. Zabbix
- 대표적인 오픈소스 NMS (zabbix.com) — 클라우드 · 네트워크 · 서비스 · IoT 모니터링
- 수집 방식: 서버엔 **Agent**, 네트워크 장비는 **SNMP**, 그 외 ICMP ping · 웹 체크 등
- 구성: Zabbix Server + DB + 웹 프런트엔드
- 웹 대시보드 기능: 대시보드 · 문제 확인 · 그래프 · 인벤토리 · 호스트 정보 · 아이템 정보 · Ping · Traceroute · OS 탐지(서버 설정 파일에서 Enable 필요)
- Alert 기능: Alert Rules(조건/임계값) · Contact Point(받는 대상·방식) · Notification Policy · Silences(음소거) · Alert Groups · Templates

### 3. 오늘의 설치 흐름
```
locale → 저장소(repo) → Zabbix 패키지 → DB → Zabbix 서버 설정 → 방화벽 등 서비스 정책 → 웹 설치 → 에이전트
```

### 4. Zabbix 서버 구성 요소 (APM)
| 구성 요소 | Ubuntu 패키지 | 역할 |
|---|---|---|
| **A**pache | `apache2` (레드햇 계열은 `httpd`) | 웹 서비스 |
| **P**HP | `php`, `php-fpm` | Zabbix 웹 페이지가 PHP로 만들어짐 (PHP 8.3 이상은 PHP-FPM 필요) |
| **M**ariaDB | `mariadb-server` | 수집 데이터 저장 |

| Zabbix 패키지 | 역할 |
|---|---|
| `zabbix-server-mysql` | Zabbix 서버 본체 (MySQL/MariaDB 연동) |
| `zabbix-frontend-php` | 웹 프런트엔드 |
| `zabbix-apache-conf` | Apache 연동 설정 |
| `zabbix-sql-scripts` | DB 테이블 · 필드를 자동으로 만들어 주는 스크립트 |
| `zabbix-agent2` | 에이전트 |
| `zabbix-get` | 서버에서 에이전트에 직접 질의하는 도구 |

### 5. Zabbix 저장소
- 기본 저장소엔 Zabbix가 없음 → 공식 사이트의 **저장소 파일**을 먼저 설치해야 패키지 설치 가능
- 우분투: `.deb` → `dpkg -i` → **`apt update` 필수** / 로키: `.rpm` → `rpm -Uvh` → `dnf clean all`

### 6. 데이터베이스 기초
**데이터베이스 언어 (정 · 조 · 제)**
| 종류 | 이름 | 명령 |
|---|---|---|
| **정**의어 | DDL | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| **조**작어 | DML | `SELECT`, `INSERT`, `UPDATE`, `DELETE` |
| **제**어어 | DCL | `GRANT`, `REVOKE` (+ `COMMIT`, `ROLLBACK`) |

**CRUD** = 데이터를 다루는 기본 4동작
| | SQL |
|---|---|
| **C**reate | `INSERT` |
| **R**ead | `SELECT` |
| **U**pdate | `UPDATE` |
| **D**elete | `DELETE` |

### 7. `mysql_secure_installation` — 최초 보안 설정
설치 직후 기본값이 느슨한 부분을 질문(y/n)으로 하나씩 정리해 주는 스크립트
| 질문 | 의미 |
|---|---|
| root 비밀번호 설정 / unix_socket 인증 | root 접속 방식 정하기 (우분투 MariaDB는 기본적으로 `sudo mysql`로 OS root만 접속) |
| Remove anonymous users? | 아무 이름 없이 접속 가능한 **익명 계정** 삭제 |
| Disallow root login remotely? | root는 **같은 서버에서만** 접속 가능하게 |
| Remove test database? | 누구나 접근 가능한 **test DB** 삭제 |
| Reload privilege tables? | 바꾼 권한 **즉시 적용** |
→ 보통 전부 `y`

### 8. InnoDB
- MariaDB/MySQL에서 **테이블 데이터를 실제로 저장하고 관리하는 엔진**(스토리지 엔진). 기본값
- **트랜잭션** 지원 (COMMIT/ROLLBACK, 전부 성공 아니면 전부 취소)
- **행 단위 잠금** → 여러 사용자가 동시에 써도 충돌 적음
- **충돌 복구(crash recovery)**: 비정상 종료 후 켜질 때 로그를 보고 데이터를 복구 → 그래서 갑자기 꺼졌던 DB는 다시 켜질 때 시간이 걸릴 수 있음
- 오늘 로그의 `InnoDB: Buffer pool dump`, `Shutdown completed`가 이 엔진의 메시지
- 예전 엔진 **MyISAM**은 트랜잭션 · 복구 기능이 약함

### 9. `\G` — 결과를 세로로 보기
```sql
select * from users;      -- 가로 표 (열이 많으면 줄이 꼬여서 읽기 어려움)
select * from users\G     -- 행마다 "열 이름: 값"을 한 줄씩 세로로
```
- 열이 많은 테이블(Zabbix `users` 같은 것)을 볼 때 훨씬 읽기 편함
- `;` 대신 `\G`로 끝냄

### 10. DB 사용자 생성 · 권한 명령이 많은 이유
- MariaDB는 **"누가(사용자) · 어디서(host) · 무엇에(DB.테이블) · 무슨 일(권한)"**을 각각 따로 지정함 → 명령이 나뉨
```sql
create user zabbix_user@localhost identified by '<비밀번호>';   -- 누가 + 어디서 + 비밀번호
grant all privileges on my_zabbix_db.* to zabbix_user@localhost; -- 무엇에 + 무슨 일
show grants for zabbix_user@localhost;                           -- 확인
revoke ... / drop user ...                                       -- 회수 / 삭제
```
- `zabbix_user@localhost`와 `zabbix_user@'%'`는 **다른 사용자** (`localhost` = 같은 서버에서만, `%` = 어디서든)
- `my_zabbix_db.*` = 이 DB의 **모든 테이블**
- 앱마다 전용 계정을 만들고 **그 앱의 DB에만** 권한을 주는 게 기본 (root를 앱에 쓰지 않기)

### 11. DB 만들 때 옵션의 의미
- `character set utf8mb4`: 한글 · 이모지까지 저장 가능한 **4바이트 UTF-8** (MySQL의 옛 `utf8`은 3바이트라 일부 문자가 안 됨)
- `collate utf8mb4_bin`: 문자열을 **바이너리 그대로 비교** → 대소문자 구분. Zabbix가 요구하는 값
- `log_bin_trust_function_creators = 1 → 0`: Zabbix 스키마에 들어 있는 **함수/트리거**를 만들 수 있게 **임포트하는 동안만** 허용하고, 끝나면 다시 막음
- `zcat ... | mysql ...`: 압축된 SQL 파일을 풀면서 **바로 DB에 흘려 넣기** (파일로 풀 필요 없음)

### 12. mysql 옵션: `-u` 붙여 쓰기와 `-p`
- `-uzabbix_user` = `-u zabbix_user` (짧은 옵션은 붙여 써도 같음)
- **`-p`만 예외**: `-p my_zabbix_db`(띄어 씀) = 비밀번호는 **물어봐 줘**, `my_zabbix_db`는 **DB 이름** / `-p비밀번호`(붙여 씀) = 비밀번호 직접 입력
- 비밀번호를 명령에 붙여 쓰면 bash 기록에 남으므로 **프롬프트로 입력**하는 방식 권장
- 줄 끝의 `\`(한글 글꼴에선 `₩`로 보임) = **다음 줄에 명령 이어서 쓰기**

### 13. Zabbix 서버 설정 파일 — DB 정보는 내가 만든 걸로
- 경로: `/etc/zabbix/zabbix_server.conf`
- **`DBName` · `DBUser` · `DBPassword`를 모두 내가 만든 값으로** 맞춰야 함 (기본값은 `zabbix` / `zabbix` / 빈 값)
- Zabbix 서버는 이 정보로 DB에 접속해서 수집 데이터를 저장함 → 하나라도 틀리면 서버가 안 뜸
- 로그: `/var/log/zabbix/zabbix_server.log`

### 14. Zabbix 웹 화면 (GUI) — 대시보드 완전 정리
pfSense처럼 **웹 브라우저로 관리**하는 방식. 설치 · 등록 · 감시 · 경고까지 대부분의 작업을 웹에서 함

#### 14-1. 첫 접속 = 웹 설치 마법사
- 접속: `http://서버IP/zabbix`
| 단계 | 내용 |
|---|---|
| ① Welcome | 언어 선택 |
| ② Check of pre-requisites | **PHP 요구사항 체크** — 모든 항목이 `OK`여야 다음으로 진행 |
| ③ Configure DB connection | Database type **MySQL** / host **localhost** / port **3306**(0이면 기본값) / **내가 만든** DB 이름 · 사용자 · 비밀번호 |
| ④ Settings | **Zabbix server name**(화면 상단에 표시될 이름) · **Default time zone**(Asia/Seoul) · 테마 |
| ⑤ Pre-installation summary | 입력값 최종 확인 |
| ⑥ Install | `zabbix.conf.php` 생성 → 완료 |

- PHP 체크에서 `Fail`이 나오면 PHP 설정(`/etc/php/{버전}/fpm/pool.d/www.conf` 또는 `php.ini`)의 값을 Required 이상으로 올리고 **Apache · PHP-FPM 재시작**

| PHP 설정 | 의미 |
|---|---|
| `max_execution_time` | 스크립트 최대 실행 시간 |
| `memory_limit` | PHP가 쓸 수 있는 메모리 |
| `post_max_size` | POST 요청 최대 크기 |
| `upload_max_filesize` | 업로드 파일 최대 크기 |
| `max_input_time` | 입력 데이터 처리 최대 시간 |
| `max_input_vars` | 입력 변수 최대 개수 |
| `date.timezone` | 시간대 (Asia/Seoul) |

- **System locale** 오류 → `locales` 설치 + `dpkg-reconfigure locales` → Apache · PHP-FPM 재시작
- 설치를 처음부터 다시 하려면 `zabbix.conf.php`(보통 `/etc/zabbix/web/zabbix.conf.php`) 삭제 후 재접속
- 로그인: **`Admin`(대문자 A) / `zabbix`** → 로그인 후 **비밀번호 바로 변경** (User settings → Profile → Change password)

#### 14-2. 왼쪽 메뉴 구조 (Zabbix 7.0)
| 메뉴 | 하위 메뉴 | 하는 일 |
|---|---|---|
| **Dashboards** | | 위젯으로 꾸민 요약 화면 (첫 화면 = Global view) |
| **Monitoring** | **Problems** | 지금 발생한 문제(트리거 발동) 목록 |
| | **Hosts** | 등록된 호스트 목록 + 바로가기(Latest data, Problems, Graphs, Dashboards, Web) |
| | **Latest data** | 호스트별로 **방금 수집된 값** 확인 |
| | **Maps** | 네트워크 구성도 위에 장비 상태 표시 |
| | **Discovery** | 네트워크 자동 탐색 결과 |
| **Services** | | 서비스 단위(예: "웹 서비스") 가용성 · SLA |
| **Inventory** | Overview / Hosts | 장비 **자산 정보**(OS, 시리얼, 위치, 담당자 등) |
| **Reports** | System information / Availability report / Top 100 triggers / Audit log / Action log / Notifications | 통계 · 기록 |
| **Data collection** | Template groups / Host groups / **Templates** / **Hosts** / Maintenance / Event correlation / Discovery | **등록 · 수집 설정** (6.x 버전까지는 이름이 Configuration) |
| **Alerts** | **Actions** / **Media types** / Scripts | 문제 발생 시 **무엇을 할지**(알림 · 자동 조치) |
| **Users** | User groups / User roles / Users / API tokens / Authentication | 계정 · 권한 |
| **Administration** | General / Audit log / Housekeeping / Proxies / Macros / **Queue** | 시스템 전체 설정 |

#### 14-3. Zabbix 핵심 용어 (데이터 흐름 순서)
```
Host(감시 대상) → Item(수집 항목) → 값 저장 → Trigger(조건 검사) → Event / Problem → Action(알림 · 조치)
                     ↑
               Template(Item · Trigger · Graph 묶음 세트)
```
| 용어 | 의미 | 예시 |
|---|---|---|
| **Host** | 감시 대상 장비 1대 | agent01, agent03, win10-agent02 |
| **Host group** | 호스트 묶음 (권한 · 필터 단위) | Linux servers, Windows servers |
| **Interface** | 호스트에 접속할 주소 (Agent / SNMP / IPMI / JMX) | Agent 192.168.56.30:10050 |
| **Template** | Item · Trigger · Graph · 대시보드를 **미리 묶어 둔 세트** → 호스트에 연결하면 한 번에 적용 | `Linux by Zabbix agent`, `Windows by Zabbix agent` |
| **Item** | 수집할 값 하나. **Key**로 무엇을 가져올지 지정 | `system.cpu.load`, `vm.memory.size[available]`, `vfs.fs.size[/,pused]` |
| **Trigger** | Item 값으로 **문제 조건**을 판단하는 식 | "CPU 사용률 5분 평균 90% 초과" |
| **Event** | 트리거 상태가 바뀐 기록 (OK ↔ PROBLEM) | |
| **Problem** | 지금 PROBLEM 상태인 트리거 | Monitoring → Problems에 표시 |
| **Action** | Problem 발생 시 실행할 일 | 관리자에게 메일 보내기 |
| **Media type** | 알림 보낼 수단 | Email, Slack, Telegram, Webhook |
| **Macro** | 설정에 쓰는 변수 `{$이름}` | `{$CPU.UTIL.CRIT}` = 90 (임계값을 템플릿마다 고치지 않고 바꾸기) |
| **Maintenance** | 점검 시간 동안 알림 끄기 | 새벽 패치 작업 시간 |

#### 14-4. 호스트 등록 (Data collection → Hosts → Create host)
| 칸 | 입력 | 주의 |
|---|---|---|
| **Host name** | 에이전트 설정의 `Hostname=`과 **완전히 똑같이** | 대소문자까지. 틀리면 `host not found` |
| Visible name | 화면에 보일 이름 (선택) | |
| **Templates** | `Linux by Zabbix agent` / `Windows by Zabbix agent` 등 | 이게 있어야 수집 항목이 생김 |
| **Host groups** | Linux servers 등 (필수) | |
| **Interfaces** | Add → **Agent** → IP + 포트 **10050** | 기본값 `127.0.0.1` 그대로 두지 않기! |
| Inventory 탭 | Disabled / Manual / **Automatic** | Automatic이면 수집값으로 자산 정보 자동 채움 |
→ **Add** 클릭 → 잠시 뒤 목록의 **Availability** 아이콘 확인

#### 14-5. Availability 아이콘 읽는 법
| 아이콘 색 | 의미 |
|---|---|
| 🟢 **ZBX 초록** | 에이전트와 통신 정상 |
| 🔴 **ZBX 빨강** | 통신 실패 (마우스 올리면 에러 메시지: 방화벽 · 에이전트 꺼짐 · `Server=` 불일치 등) |
| ⚪ **ZBX 회색** | 아직 확인 전 / 해당 인터페이스 미사용 |
- 아이콘은 **패시브 체크(서버 → 에이전트 10050)** 기준. 액티브만 쓰면 회색일 수 있음
- SNMP · IPMI · JMX 인터페이스도 같은 방식으로 아이콘이 따로 표시됨

#### 14-6. 대시보드 (Dashboards)
- 첫 화면 **Global view**: 시스템 정보 · 호스트 가용성 · 심각도별 문제 · 최근 문제 등을 **위젯**으로 표시
- **Edit dashboard**로 위젯 추가 · 배치 변경 · 크기 조절, 여러 **페이지**를 만들어 자동 넘김(슬라이드쇼)도 가능
- 일정 주기로 **자동 새로고침**

| 주요 위젯 | 표시 내용 |
|---|---|
| **System information** | Zabbix 서버 실행 여부, 호스트 · 아이템 · 트리거 수, 초당 처리량 |
| **Host availability** | 가용 / 불가 / 알 수 없음 호스트 수 |
| **Problems by severity** | 심각도별 문제 개수 |
| **Problems** | 최근 문제 목록 |
| **Graph** | 선택한 Item의 시간별 그래프 |
| **Top hosts** | CPU · 메모리 등 **사용률 상위 호스트** |
| **Item value** | 값 하나를 큰 숫자로 |
| **Gauge / Pie chart** | 게이지 · 원형 차트 |
| **Map** | 네트워크 맵 |
| **Geomap** | 지도 위 호스트 위치 |
| **Clock** | 시계 (서버 / 로컬 시간) |
- 호스트 하나의 대시보드: Monitoring → Hosts → 호스트의 **Dashboards** 링크 (템플릿에 포함된 대시보드)

#### 14-7. 호스트별 세부 기능 (호스트 이름 클릭 메뉴)
| 기능 | 위치 / 설명 |
|---|---|
| **Dashboards** | 그 호스트의 상태 요약 |
| **Problems** | 그 호스트에서 발생한 문제 |
| **Latest data** | 방금 수집된 값들. 오른쪽 **Graph** 링크로 바로 그래프 |
| **Graphs** | 시간별 성능 그래프 (기간 선택: 지난 1시간 / 1일 / 7일 등) |
| **Web** | 웹 시나리오 감시 결과 |
| **Inventory** | 자산 정보 |
| **Host** (설정) | Data collection의 호스트 설정 화면으로 이동 |
| **Items / Triggers / Graphs / Discovery** | 그 호스트에 붙은 수집 항목 · 트리거 · 그래프 · 자동 탐색 규칙 |
| **Scripts: Ping / Traceroute / Detect operating system** | 서버에서 그 호스트로 실행해서 결과를 웹에 표시 |
- **Detect operating system**은 서버의 `nmap`을 sudo로 실행하는 방식이라 기본으로는 막혀 있음 → 서버 쪽 설정(스크립트 · sudo 권한)을 활성화해야 사용 가능 (PDF: "서버 환경 설정에서 Enable")

#### 14-8. Latest data 보는 법
- Monitoring → **Latest data** → 필터에서 호스트 선택
| 칸 | 의미 |
|---|---|
| Name | Item 이름 (예: CPU utilization) |
| **Last check** | 마지막 수집 시각 |
| **Last value** | 마지막 값 |
| Change | 직전 값과의 차이 |
| Tags | 분류 태그 (component: cpu 등) |
| Info | ⚠️ 표시 = **Not supported** (키가 틀렸거나 지원 안 하는 항목) |
- **System name** · **Operating system** 항목으로 정말 그 장비의 데이터인지 확인 (agent03 `127.0.0.1` 함정 확인용)
- 처음 등록 직후엔 일부 계산형 항목이 `not enough data` → 값이 쌓이면 `became supported`

#### 14-9. Problems · 트리거 심각도
- Monitoring → **Problems**: 지금 해결 안 된 문제 목록 (시간 · 심각도 · 호스트 · 문제 이름 · 지속 시간 · Ack)
- **Acknowledge(Update)**: "확인했음" 표시 + 메모 남기기 · 심각도 변경 · 수동으로 닫기
- 트리거 심각도 6단계

| 심각도 | 색 | 예시 |
|---|---|---|
| Not classified | 회색 | 분류 안 함 |
| Information | 파랑 | 참고 정보 |
| Warning | 노랑 | 디스크 80% |
| Average | 주황 | 서비스 응답 느림 |
| High | 빨강 | 에이전트 응답 없음 |
| Disaster | 진한 빨강 | 서버 다운 |

#### 14-10. 경고(Alert) 설정 흐름
```
① Trigger(조건)  →  ② Action(무엇을 할지)  →  ③ Media type(어떤 수단)  →  ④ User media(누구에게, 주소)
```
| 단계 | 메뉴 | 설정 |
|---|---|---|
| ① 조건 | Data collection → Templates/Hosts → **Triggers** | 식 · 심각도 (템플릿에 기본 트리거가 이미 많음) |
| ② 동작 | Alerts → **Actions** → Trigger actions | 조건(예: 심각도 High 이상) + Operations(메시지 보내기 / 원격 명령) + Recovery(해결됐을 때 알림) |
| ③ 수단 | Alerts → **Media types** | Email(SMTP 서버 정보), Slack, Telegram, Webhook 등 활성화 |
| ④ 받는 사람 | Users → Users → 사용자 → **Media** 탭 | 이메일 주소 · 알림 받을 심각도 · 시간대 |
| 쉬는 시간 | Data collection → **Maintenance** | 점검 시간 동안 알림 중지 |

- PDF의 **Alert Rules · Contact Point · Notification Policy · Silences · Alert Groups** 용어는 Grafana 경고 메뉴 이름과 같은 개념 → Zabbix로 바꿔 보면

| PDF 용어 | Zabbix에서 해당하는 것 |
|---|---|
| Alert Rules (경고 조건) | **Trigger** |
| Contact Point (받을 대상 · 방식) | **Media type + User media** |
| Notification Policy (전달 정책) | **Action** |
| Silences (음소거) | **Maintenance** / Problem 숨기기 |
| Alert Groups (그룹화) | **Host group · Tag**별 필터 |
| Templates | **Template** (+ 메시지 템플릿) |

#### 14-11. 템플릿
- Data collection → **Templates**: Zabbix가 제공하는 템플릿이 수백 개 (OS · DB · 웹서버 · 네트워크 장비별)
- 호스트에 연결하면 그 템플릿의 **Item · Trigger · Graph · Dashboard · Discovery 규칙**이 한 번에 붙음
- 많이 쓰는 것: `Linux by Zabbix agent`, `Windows by Zabbix agent`, `Zabbix server health`, `ICMP Ping`, 네트워크 장비용 `... by SNMP`
- 직접 만든 설정을 여러 호스트에 재사용하고 싶으면 **템플릿으로 만들어 연결**하는 게 기본 방식
- **LLD(Low-Level Discovery)**: 디스크 · 네트워크 인터페이스 · 파일시스템처럼 **개수가 장비마다 다른 것**을 자동으로 찾아서 Item을 만들어 줌 (오늘 본 `vfs.dev.read.await[sda]`의 `[sda]`가 자동 발견된 디스크 이름)

#### 14-12. 그 밖에 알아 둘 화면
| 화면 | 메뉴 | 용도 |
|---|---|---|
| **Inventory** | Inventory → Hosts | 호스트 자산 정보 표 (PDF: "노드 자산 정보 추가 · 관리") — 300개 노드 대장을 자동으로 채우는 게 NMS의 핵심 |
| **Maps** | Monitoring → Maps | 장비 아이콘 + 연결선으로 구성도 그리기, 문제 생기면 아이콘이 빨갛게 |
| **Network discovery** | Data collection → Discovery | IP 범위를 스캔해서 장비 자동 발견 → Action으로 자동 등록까지 가능 |
| **Queue** | Administration → Queue | 수집이 **밀려 있는** 항목 수 (서버 과부하 · 에이전트 지연 확인) |
| **Housekeeping** | Administration → Housekeeping | 오래된 수집 데이터 자동 삭제 주기 (DB 용량 관리) |
| **Audit log** | Reports → Audit log | 누가 웹에서 무엇을 바꿨는지 기록 |
| **User settings** | 왼쪽 아래 사람 아이콘 | 언어(한국어 가능) · 시간대 · 테마 · 비밀번호 |

### 15. 에이전트 설정 · 포트 · 통신 방향
- 설정 파일: `/etc/zabbix/zabbix_agent2.conf`
| 항목 | 의미 |
|---|---|
| `Server=` | **패시브**: 이 IP의 서버만 나한테 물어볼 수 있음 |
| `ServerActive=` | **액티브**: 이 서버로 내가 보고함 |
| `Hostname=` | 내 이름표 (웹의 Host name과 똑같이) |

| 포트 | 받는 쪽 | 방향 |
|---|---|---|
| **10050** | Agent | 서버 → 에이전트 (**패시브**, 물어보러 감) |
| **10051** | Server | 에이전트 → 서버 (**액티브**, 보고하러 옴) |
| 80 / 443 | 웹 | 관리자 → 웹 화면 |

- 패시브는 웹에 등록한 **인터페이스 IP**로 접속, 액티브는 **Hostname**으로 구분
- **에이전트가 안 붙으면 대부분 방화벽** → 받는 쪽 포트를 열어야 함 (우분투 `ufw`, 로키 `firewalld`)

### 16. `zabbix_get`으로 에이전트 정보 가져오기
- 서버에서 에이전트에 **직접 질의**하는 도구 → 웹 화면 없이 연결 확인
| 결과 | 의미 |
|---|---|
| `1` | 성공 |
| `Connection refused` | 닿았는데 에이전트가 안 떠 있음 |
| `Connection timed out` | 방화벽 · 네트워크 문제 |
| `Check access restrictions` | 에이전트의 `Server=`에 이 서버 IP가 없음 |

### 17. Agent vs Agent 2
| | Agent (1) | Agent 2 |
|---|---|---|
| 언어 | C | Go |
| 서비스 / 설정 파일 | `zabbix-agent` / `zabbix_agentd.conf` | `zabbix-agent2` / `zabbix_agent2.conf` |
| 특징 | 가볍고 안정적, 오래된 OS 지원 | **플러그인**(Docker · MySQL · Redis 등), 동시 처리, 서버가 끊겨도 **버퍼에 모아 뒀다 전송** |
- 둘 다 공식 지원, 같은 서버에 섞어 써도 됨. 새로 구축하면 보통 Agent 2
- 인터넷 자료를 볼 때 **어느 에이전트 기준인지** 확인 (서비스 이름 · 설정 파일이 다름)
- 오늘 에이전트: Ubuntu(agent01) · **Windows**(win10-agent02, 호스트 PC) · Rocky(agent03)

### 18. Ubuntu vs Rocky (데비안 계열 vs 레드햇 계열)
| | Ubuntu | Rocky 9 |
|---|---|---|
| 패키지 | `apt`, `.deb`, `dpkg` | `dnf`, `.rpm`, `rpm` |
| 네트워크 | **netplan** (`/etc/netplan/*.yaml`) | **NetworkManager** (`nmcli`, `nmtui`, `/etc/NetworkManager/system-connections/`) |
| 방화벽 | `ufw` (기본 꺼짐) | `firewalld` (**기본 켜짐**) |
| 웹 서버 패키지 | `apache2` | `httpd` |
| 추가 보안 모듈 | AppArmor | **SELinux** (기본 켜짐) |
| ping 패키지 | `iputils-ping` | `iputils` |
| vim 패키지 | `vim` | `vim-enhanced` |
| 패키지 찾기 | `apt search`, `apt-file search` | `dnf provides` |
- 이름이 `d`로 끝나는 프로그램(`firewalld`, `sshd`)은 보통 **데몬(서비스 본체)** → `systemctl`이나 조작 도구(`firewall-cmd`)로 다룸
- `#` 프롬프트 = root, `$` = 일반 사용자

### 19. 로케일 · 시간대
| 명령 | 하는 일 |
|---|---|
| `locale-gen` | 언어 팩 **설치** |
| `update-locale` | **기본으로 쓸 것** 지정 |
| `locale -a` | 설치된 목록 |
| `locale` | 지금 적용 중 |
- 우선순위: `LC_ALL` > `LC_TIME` 등 개별 항목 > `LANG`
- 서버는 보통 `en_US.UTF-8` 또는 `C.UTF-8` → 영어 에러 메시지로 검색 쉬움, 로그 날짜 형식 통일
- 서버 시간대가 **UTC**면 로그 시각 + 9시간 = KST. `journalctl --since`도 UTC 기준

### 20. 가상머신 스냅샷
- VirtualBox: 머신 → 스냅샷 찍기 → 이름 · 설명 → 문제 생기면 그 지점으로 되돌리기
- 찍어 두면 좋은 시점: **apt 업데이트 완료 후**, **각 솔루션 설치 완료 후**, 복제 전, 새 설치 시작 전
