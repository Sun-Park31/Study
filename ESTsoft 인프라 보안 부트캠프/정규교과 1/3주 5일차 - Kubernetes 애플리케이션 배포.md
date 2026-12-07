# 3주 5일차 - Kubernetes 애플리케이션 배포

Gitten: No
Group: EST 01

### ☆ 쿠버네티스(Kubernetes)와 도커 핵심 아키텍처 및 운영 ☆

---

## 컨테이너 실행 단위 비교

- **플랫폼별 실행 단위**: Docker는 **Container**, Docker Swarm은 **Task**, Kubernetes는 **Pod** 단위로 실행.
- **구조적 특징**: 논리적이고(Logical) 합리적인(Reasonable) 구조의 리소스 격리 및 관리.

---

## 쿠버네티스 클러스터 환경 구성 및 제어

- **클러스터 실행 및 확인**: `vagrant up` 및 `vagrant status`로 3대 노드(Master 1, Worker 2) 확인. `vagrant ssh master` 접속 후 `kubectl get nodes`로 Control Plane의 워커 노드 오케스트레이션 상태 점검.
- **스냅샷 관리**: VM 메뉴의 `Snapshot -> Take Snapshot`을 통한 `After_full_work` 상태 저장 및 즉시 복구.
- **파드(Pod) 쉘 접속 방법**:
    - **생성과 동시에 접속**: `kubectl run curls11 -it --image=alicek106/ubuntu:curl -- /bin/bash` (신규 파드 생성 및 내부 쉘 진입).
    - **기존 파드 접속**: `kubectl exec -it curls11 -- /bin/bash` (실행 중인 파드 내부 쉘 접속).
- **리소스 단축어(SHORTNAMES)**: `kubectl get api-resources`로 조회 가능한 주요 약어(`po`, `svc`, `deploy`, `rs`, `ns`, `no`, `cm`, `ep`, `pv`, `pvc`, `ing`, `hpa` 등).
- **다중 객체 생성**: 단일 `.yaml` 파일 내부에 `--` 구분자를 활용한 다수 쿠버네티스 객체 동시 생성.

---

## 네트워크 및 Service 아키텍처

- **Service와 Endpoint 동작 원리**:
    - **동적 IP 한계 극복**: 재시작 시 변경되는 유동적 파드 IP(`10.244.1.2`, `10.244.2.2` 등) 대신 고정된 **ClusterIP**를 가진 Service를 통한 접근.
    - **Endpoint(EP)와 로드밸런싱**: Service의 Label Selector와 Pod의 Label 매칭 시 동일 이름의 Endpoint 객체 자동 생성 및 **Round Robin** 방식 트래픽 분산.
    - **Port Mapping (Redirect)**: Service 포트(`8000` 또는 `8080`) 유입 요청의 내부 파드 `targetPort`(`80`) 연결.
- **Service 타입과 접속 경로**:
    - **ClusterIP (내부 전용)**: 클러스터 내부 파드 간 통신 전용 고정 IP (외부 직접 접속 불가).
        - **Service 이름 접속**: `curl hostname-svc-nodeport:8080` (클러스터 내부 CoreDNS의 이름-IP 변환 기능 활용).
        - **ClusterIP 직접 호출**: `curl 10.100.137.114:8080`.
    - **NodePort (외부 노출 가능)**: 모든 노드의 특정 포트(`30000~32767`) 개방을 통한 클러스터 외부 직접 접속 지원.
        - **NodePort 접속**: `curl 192.168.56.2:31000` (`Node_IP:직접_연결_포트`).
    - **Ingress 활용 권장**: 80/443 포트 직접 설정의 어려움, SSL 인증서 처리 및 복잡한 라우팅 한계로 인해 실제 운영 환경에서는 **Ingress** 사용 권장.

---

## Namespace 격리 및 통신

- **논리적 작업 공간**: 네트워크 VLAN과 유사한 개념으로 파드, 디플로이먼트, 서비스 등을 논리적으로 묶어주는 가상 공간 (물리적 격리 아님).
- **기본 및 사용자 정의 NS**:
    - 기본 생성 NS: `default`(기본 작업 공간), `kube-system`(K8s 시스템 객체 실행 공간), `kube-public`, `kube-node-lease`.
    - 사용자 정의 NS: `kubectl create namespace my-ns` 생성 후 `n my-ns` 옵션으로 리소스 배치 (미지정 시 `default` 배치).
- **타 네임스페이스 간 Service 접근**:
    - 동일 네임스페이스 내부: `서비스_명`만으로 접속.
    - 타 네임스페이스 서비스 접근: **`서비스_명.네임스페이스_명`** (전체 FQDN: `서비스_명.네임스페이스_명.svc.cluster.local`) 형식 명시.

---

## 환경변수 주입, ConfigMap, Secret

- **보안 및 설정 분리의 필요성**:
    - 이미지 빌드 시 비밀번호(`rootoor` 등) 하드코딩으로 인한 CI/CD 배포 시 보안 노출 위험 방지.
    - 이미지와 설정값 분리를 통한 단일 YAML 파일 기반 환경별(`INFO`, `DEBUG` 등) 파드 유연 배포.
- **Docker 환경변수(-e) 및 컨테이너 연동(--link)**:
    - Backend(**MySQL DB**)와 Frontend(**WordPress Web**) 컨테이너 분리 실행 및 `-link` 옵션 연동 (최신 환경에서는 `docker network` 사용 권장).
    - 실행 시 `e MYSQL_ROOT_PASSWORD=rootoor` 등 런타임 환경변수 주입을 통한 이미지 내부 민감 정보 저장 방지.
- **ConfigMap vs Secret**:
    - **ConfigMap**: 일반 설정값(로그 레벨, `nginx.conf` 등)의 일반 텍스트 저장 및 전달 (`kubectl create configmap` 명령어, YAML의 `envFrom`, `valueFrom`, `-from-file` 등 활용).
    - **Secret**: 비밀번호, SSH 키 등 민감 정보 전달용 네임스페이스 종속 객체 (기본 Base64 인코딩 저장, 실제 암호화는 etcd 암호화 설정 필요 / `-from-literal`, `-from-file`, `-from-env-file` 옵션 활용).
- **로그(Syslog) 레벨 체계**:
    - 심각도 순서: `Debug < Info < Notice < Warn < Error < Critic < Alert < Emerg` (`None`은 로그 미기록).
    - 동작 방식: 보통 **Warn** 레벨 설정 시 하위 단계(`Debug`~`Notice`) 미기록, 설정 레벨 이상(`Warn`~`Emerg`) 로그만 기록.

---

## 오토 스케일링(HPA) 및 스토리지(Docker Volume)

- **HPA (Horizontal Pod Autoscaler)**:
    - 파드의 **CPU 및 메모리 사용량** 모니터링 기반 디플로이먼트 파드 개수 자동 증감.
    - 쿠버네티스 내장 기능이나 리소스 사용량 측정을 위한 **metrics-server** 별도 설치 필수.
- **Docker Volume (데이터 영속성 및 공유)**:
    - DB 컨테이너(MySQL, MariaDB 등) 삭제 시 데이터 유실 방지를 위한 저장소 연결 기법.
    - **볼륨 연결 방식 3가지**:
        - **호스트 볼륨 (Bind Mount)**: 외부 Ubuntu 노드(HDD) 경로와 컨테이너 간 데이터 공유 및 저장.
        - **도커 볼륨 / 컨테이너 공유**: Docker 관리 볼륨 생성 또는 `-volumes-from`을 통한 컨테이너 간 데이터 공유.
        - **외부 스토리지**: 다수 컨테이너 공동 접근 가능한 **NAS 서버(NFS 등)** 외부 볼륨 활용.

※ 주석 ※

** With ChatGPT **

---

### ★ 오늘 새로 배운 중요 내용 ★

<aside>
❗

</aside>

### ◎ 더 찾아본 내용 ◎

<aside>
🔎

</aside>

## ♤ 실무를 위해 꼭 기억하자(Only for me) ♤

<aside>
🧠

</aside>
