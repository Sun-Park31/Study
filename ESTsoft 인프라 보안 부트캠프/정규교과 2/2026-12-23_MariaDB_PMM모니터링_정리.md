# 2026-12-23 (수) 오후 · MariaDB · PMM 모니터링

> 보안 인프라 운영 관리 — MariaDB 설치·보안 설정부터 PMM(Percona Monitoring and Management)으로 DB를 모니터링하기까지. DB 보안 개요와 시스템 하드웨어 점검도 함께.

---

## 1. 명령어 정리

### 1-1. 시스템·하드웨어 점검 (DB 구축 전 사양 확인)
| 명령어 | 의미 |
|---|---|
| `sysctl -a` | 모든 커널 파라미터 조회 |
| `sysctl -w vm.swappiness=40` | 파라미터 즉시 변경 (재부팅 시 초기화) |
| `vi /etc/sysctl.conf` | 커널 파라미터 영구 설정 파일 |
| `free -h` / `-m` / `-g` | 메모리 사용량 (사람 단위/MB/GB) |
| `cat /proc/meminfo` / `grep MemTotal /proc/meminfo` | 메모리 상세 / 전체 용량만 |
| `cat /proc/cpuinfo` | CPU 모델·코어·클럭 |
| `cat /proc/version` | OS·리눅스 **커널** 버전 (배포판 버전 아님) |

### 1-2. MariaDB 설치·접속
| 명령어 | 의미 |
|---|---|
| `sudo apt install -y mariadb-server` | 설치 (패키지명 = `mariadb-server`) |
| `sudo systemctl enable --now mariadb` | 서비스 활성화 + 즉시 시작 (서비스명 = `mariadb`) |
| `sudo mysql_secure_installation` | 초기 보안 설정 |
| `sudo mysql` / `sudo mysql -u root -p` | 접속 (root는 sudo 필요 — 아래 2-1) |
| `mysql -V` | 버전 확인 |

### 1-3. MariaDB 계정·권한
| 명령어 | 의미 |
|---|---|
| `create user 'pmm'@'localhost' identified by '123456' with max_user_connections 10;` | 계정 생성 (+동시접속 제한) |
| `grant select, process, replication client, reload on *.* to 'pmm'@'localhost';` | 모니터링 권한 부여 |
| `flush privileges;` | 권한 테이블 즉시 적용 |
| `show grants for 'pmm'@'localhost';` | 부여된 권한 확인 |
| `show databases;` | DB 목록 |

### 1-4. PMM 설치 — 2가지 방식 (어제 판서의 그 2계획)
**방식 A — 스크립트로 설치** (간편)
```bash
sudo curl -fsSL https://www.percona.com/get/pmm | sudo bash
```
**방식 B — 저장소(키) 등록 후 설치** (안전)
```bash
wget https://repo.percona.com/apt/percona-release_latest.generic_all.deb
sudo dpkg -i percona-release_latest.generic_all.deb   # 저장소 등록 패키지 설치
sudo percona-release enable pmm3-client               # pmm3-client 저장소 활성화
sudo apt update -y
sudo apt install -y pmm-client
```

### 1-5. PMM 클라이언트 관리 (`pmm-admin`)
| 명령어 | 의미 |
|---|---|
| `pmm-admin --version` | 버전 |
| `sudo pmm-admin config --server-insecure-tls --server-url=https://admin:pw@서버IP` | PMM 서버에 클라이언트 등록 |
| `sudo pmm-admin status` | 서버 연결 상태 + 에이전트 목록 |
| `sudo pmm-admin list` | 등록된 서비스·에이전트 목록 |
| `sudo pmm-admin add mysql --username=pmm --password=123456 --host=localhost --port=3306 --query-source=slowlog --environment=production MySQL-Primary` | **MySQL 수동 등록** (아래 3-8 핵심) |

### 1-6. Slow Query Log 설정 (QAN용)
```bash
sudo tee /etc/mysql/mariadb.conf.d/99-pmm.cnf <<EOF
[mariadb]
slow_query_log = ON
slow_query_log_file = /var/log/mysql/mariadb-slow.log
long_query_time = 0
log_slow_admin_statements = ON
EOF
sudo systemctl restart mariadb
```

---

## 2. 어려운 부분 (내가 헤맨 것)

### 2-1. root로 DB 접속이 안 됨 (ERROR 1698) — 오늘 오전부터 헤맴
`mysql -u root -p`로 비번을 맞게 넣어도 `ERROR 1698 (28000): Access denied for 'root'@'localhost'`.
→ `show grants`로 확인해보니 root가 **`IDENTIFIED VIA mysql_native_password USING 'invalid' OR unix_socket`** 이었음. 즉 **비밀번호 인증은 막혀 있고 `unix_socket` 인증만** 허용돼 있어서, OS에서 root 권한일 때만 들어가짐.
→ 해결: **`sudo mysql`** 또는 **`sudo mysql -u root -p`** (OS root 권한으로 실행). `sudo`가 핵심이었음.

### 2-2. PMM 대시보드에 MySQL이 0 (강사님도 막힌 난제) — 오늘의 하이라이트
MariaDB를 등록했는데 대시보드 MySQL 카운트가 **0**. 자동으로는 안 붙음.
→ **수동 등록**으로 해결 (자세히는 3-8). 핵심은 ① `pmm@localhost` 전용 계정 + 모니터링 권한, ② `pmm-admin add mysql`에 접속 정보 직접 지정, ③ slow log 활성화.

### 2-3. 모니터링 계정의 호스트 매칭
처음엔 `remote_sec@'%'`(원격용)만 있었는데, PMM client는 **같은 서버에서 localhost로** 붙음 → 매칭이 어긋남. **`pmm@'localhost'`** 계정을 따로 만들어야 했음. (`@'%'`는 원격, `@'localhost'`는 로컬 — 접속 경로에 맞는 계정이 필요)

### 2-4. apt 다운로드가 멈춘 줄 알았던 것
`pmm-client`(183MB) 받는 중 화면이 `38%`에서 안 바뀌어서 멈춘 줄 앎.
→ 사실 **다운로드 중**(느린 미러)이었고, apt는 진행 줄을 덮어쓰며 갱신해서 멈춘 것처럼 보였던 것. **설치(dpkg) 단계에서 Ctrl+C는 패키지 DB를 깨뜨릴 수 있어** 함부로 끊으면 안 됨. 다운로드 단계면 끊어도 이어받기 됨.

### 2-5. 옵션 오타들
- `sudo mysql -user pmm` → `ERROR 1698 'ser'@'localhost'`: `--user`(대시 2개)를 `-user`로 쓰면 `-u ser`로 파싱돼 유저명이 'ser'가 됨. → `-u pmm` 또는 `--username`.
- `create user ... max_user_connections 10` → `ERROR 1064`: `with`가 빠짐. → `... with max_user_connections 10`.

---

## 3. 내용 정리

### 3-1. DB 보안 개요 (교안)
DB도 하나의 시스템이라 일반 시스템 보안과 같은 구조. 4개 영역으로 관리.
| 영역 | 설명 |
|---|---|
| 계정 관리 | DB 사용자 계정 생성·수정·삭제 |
| 권한 관리 | 계정별 허용 작업 범위 지정 (GRANT) |
| 로그 관리 | DB 이벤트 로그 수집·보관·분석 |
| 접근 제어 | 허가된 계정/호스트만 접근하도록 제한 |

→ DB 구축 **전에** 저장공간·메모리·CPU 등 하드웨어 사양을 사전 점검해야 함.

### 3-2. 커널·하드웨어 점검 + 이름 구분 (교안)
- **커널**: `[사용자] → [셸] → [커널] → [하드웨어]`를 잇는 핵심 계층. `sysctl`로 파라미터 조회/변경하되 **신중히**(잘못 바꾸면 시스템 불능).
- **패키지명 ≠ 서비스명 ≠ 방화벽 키워드** (헷갈리기 쉬움):
  | | 패키지명(설치) | 서비스명(systemctl) | 방화벽 키워드 |
  |---|---|---|---|
  | Apache | httpd | httpd(.service) | http |
  | MariaDB | mariadb-server | mariadb(.service) | **mysql** |

### 3-3. MariaDB 초기 보안 설정 (`mysql_secure_installation`)
설치 후 반드시 실행. 순서대로: root 비번 설정 → 익명 사용자 제거 → **원격 root 로그인 비허용** → 테스트 DB 제거 → 권한 테이블 즉시 적용. 전부 Y 권장.
- root가 `unix_socket` 인증인 것도 보안상 좋은 설정 (비번 유출돼도 로컬 OS root 아니면 못 들어옴).

### 3-4. PMM 개요·구조 (교안)
- **PMM** = Percona Monitoring and Management. Percona가 만든 **DB 모니터링 도구**. **Docker 이미지**로 설치.
- **구조**: **PMM 서버**(수집·시각화, docker 컨테이너) + **PMM 클라이언트**(대상 시스템에 설치, 서버로 전송). 둘 사이 통신이 돼야 모니터링됨.
- **모니터링 항목**: 하드웨어(CPU·메모리·디스크), 네트워크, **DB 쿼리**(수량·응답속도·지연). 시스템 전체가 아닌 **DB 자체에 집중**.
- **주요 기능**: OS 대시보드 / **QAN(쿼리 분석)** / Explorer(로그·트레이스) / **Alert 룰** / Auto Refresh(기본 1분).
- 기본 계정 admin/admin → 최초 로그인 시 변경 권장.

### 3-5. [메모 질문] PMM 에이전트들이 뭐가 다른가?
`pmm-admin list`에 뜬 에이전트들은 각자 역할이 달라서 **상태(Running)가 따로따로** 떠요.
| 에이전트 | 수집하는 것 |
|---|---|
| `node_exporter` | **OS/하드웨어** 지표 (CPU·메모리·디스크) |
| `mysqld_exporter` | **DB 상태** 지표 (연결 수·쿼리 수 등) |
| `mysql_slowlog_agent` | **slow query log**를 읽어 쿼리 분석(QAN) 데이터 |
| `vmagent` | 위에서 수집한 지표를 **PMM 서버로 전송**하는 에이전트 |

→ node와 mysqld가 다르고, slowlog_agent와 mysqld_exporter도 다름(하나는 쿼리분석, 하나는 상태지표). 넷 다 Running이어야 모니터링이 온전함.

### 3-6. [메모 질문] "PostgreSQL 자기 자신 지표"의 정체
대시보드에 **PostgreSQL 1**이 떠 있던 이유 — **PMM 서버가 내부적으로 PostgreSQL을 사용**하고, 그 서버 자신도 모니터링 대상에 포함돼서예요. 노드 수도 PMM 서버 자신을 포함해 카운트돼요. (내가 postgres를 설치한 게 아니라 PMM이 원래 쓰는 것)

### 3-7. [메모 질문] slow query가 뭐야?
**실행이 오래 걸리는 쿼리**(설정한 `long_query_time`을 초과한 쿼리)를 말해요. 이걸 **slow query log**에 기록해두면 "어떤 쿼리가 성능을 잡아먹는지" 분석할 수 있어요. PMM은 이 로그를 읽어 **QAN(쿼리 분석)** 을 제공해요.
- 메모의 "쿼리 발생시켜 연결 확인"도 맞게 이해한 것 — `create database testong;` 같은 쿼리를 날려서 PMM이 그걸 수집·표시하는지 확인하는 흐름이에요.

### 3-8. 🔑 MySQL 0 → 수동 등록으로 해결 (오늘의 핵심)
**문제**: `mysqld_exporter`가 MariaDB에 **접속을 못 해서** 지표를 못 가져옴 → 대시보드 0.
**해결 3단계**:
1. **PMM 전용 계정을 `localhost`로 생성** + 최소 권한
   `grant select, process, replication client, reload` (모니터링에 필요한 것만)
2. **Slow Query Log 활성화** (99-pmm.cnf) — QAN이 읽을 로그 생성, 로그 파일/디렉터리도 수동 생성
3. **수동 등록**: `pmm-admin add mysql`에 `--username --password --host=localhost --port=3306 --query-source=slowlog`를 **직접 명시** (자동 탐지에 안 맡김)
→ 결과: `mysqld_exporter`·`mysql_slowlog_agent`가 Running → MySQL 카운트 1.

### 3-9. PMM Alert 룰 (경고 규칙)
임계값을 넘으면 자동 경보. PMM은 내부적으로 **Grafana** 기반이라 "Grafana-managed" 룰.
- 오늘 만든 룰: **`pmm_mysql_down`** — MySQL이 죽으면 Firing. `{{ $labels.service_name }}`로 어느 DB인지 자동 표기.
- 테스트: `systemctl stop mariadb`로 죽여서 경보 뜨는지 → `restart`로 복구 확인.
- Alert 구성: Alert Rules(조건) / Contact Point(전달 대상) / Notification Policy / Silences(음소거) / Templates.
- 조건 예시: 메모리 80% 초과, CPU 70% 이상, 초당 쿼리 1만 개 초과 등.

### 3-10. rsyslog-mysql — 로그를 DB에 저장 (교안, 실습은 안 함 / 개념만)
로그를 파일이 아니라 **MariaDB에 저장**하는 구성.
- 구조: `syslog` DB → `SystemEvents`(로그 본체)·`SystemEventsProperties`(부가 속성) 테이블. `AUTO_INCREMENT`로 id 자동 증가.
- 패키지 설치 시 `/usr/share/doc/rsyslog-mysql/createDB.sql`로 DB 구조 자동 생성.
- 전용 계정: `GRANT ALL PRIVILEGES ON syslog.* TO 'rsyslog'@'localhost' IDENTIFIED BY 'password';` (로그·DB 서버가 다르면 `@'localhost'` 대신 DB 서버 IP).
- rsyslog 출력 모듈: `/etc/rsyslog.conf`에 `$ModLoad ommysql` + `*.* :ommysql:[DB IP],syslog,rsyslog,password`.
- 방화벽: `firewall-cmd --permanent --add-port=3306/tcp` → `--reload`.

---

## 4. 오늘 실습 흐름 (MariaDB → PMM 모니터링)

1. **하드웨어·시스템 점검** (`free`, `/proc/meminfo`, `sysctl`) — DB 올리기 전 사양 확인
2. **MariaDB 설치** (`apt install mariadb-server` → `enable --now` → `mysql_secure_installation`)
3. **PMM 서버**: Docker로 실행 (`192.168.45.177`), 대시보드는 admin 계정
4. **PMM 클라이언트 설치** — 2가지 방식 중 저장소(키) 방식으로 agent 호스트에 설치
5. **클라이언트 등록**: `pmm-admin config`로 PMM 서버에 연결
6. **MySQL 모니터링 등록**: `pmm@localhost` 계정 + 권한 → slow log 설정 → `pmm-admin add mysql`(수동 등록)
7. **확인**: `pmm-admin list`/`status`에 exporter Running, 대시보드 MySQL 1
8. **Alert 룰**: `pmm_mysql_down` 생성 → stop/restart로 경보 동작 검증

---

## 5. 🛡️ 보안 관점 (오늘 내용과 연결)

- **모니터링 계정 최소 권한**: `pmm` 계정에 준 `SELECT·PROCESS·REPLICATION CLIENT·RELOAD`가 딱 필요한 만큼. `ALL PRIVILEGES`를 주면 그 계정 탈취 시 DB 전체가 위험. → DBMS 보안 점검 항목.
- **root `unix_socket` 인증**: 비번 유출돼도 로컬 OS root가 아니면 못 들어옴 = 권장 설정. 반대로 root가 약한 비번으로 원격 열려 있으면 취약.
- **`@'%'` 원격 접속 계정**: 편하지만 어디서든 접속 가능 → 꼭 필요한 IP/대역으로 제한하는 게 안전 (`'user'@'192.168.100.0/24'`처럼).
- **`curl | bash` 설치의 위험**: 받은 스크립트를 안 보고 실행하면 공급망 공격 위험. 저장소(키) 방식은 **GPG 서명 검증**이 돼서 더 안전 — 어제 판서 "2가지 설치 방법"의 보안적 차이.
- **모니터링 = 탐지 자동화 (관제)**: PMM 대시보드·Alert는 침해사고 대응 5단계 중 **① 탐지**를 자동화한 것. DB 연결 수 급증·이상 쿼리 폭증은 공격(무차별 로그인, SQL 인젝션) 신호일 수 있음. slow query log로 비정상 쿼리를 추적할 수도 있음.
