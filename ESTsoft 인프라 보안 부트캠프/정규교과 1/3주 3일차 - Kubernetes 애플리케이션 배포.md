# 3주 3일차 - Kuvernetes 애플리케이션 배포

Gitten: No
Group: EST 01

### ☆ Kubernetes 핵심 개념 및 운영 ☆

---

## 쿠버네티스 개요 및 아키텍처

컨테이너화된 애플리케이션의 배포, 확장, 관리를 자동화하는 오픈소스 컨테이너 오케스트레이션 플랫폼

- **불변의 인프라(Immutable Infra)**: 애플리케이션 실행에 필요한 라이브러리와 OS 패키지를 하나의 이미지로 패키징하여 개발, 테스트, 운영 환경 간의 차이를 제거하고 배포 안정성과 생산성 향상
- **클라우드 독립성**: 특정 클라우드(AWS, Azure, GCP 등)에 종속되지 않아 로컬에서 구성한 이미지와 시스템 구조를 상용 클라우드 운영 환경에도 그대로 이식하여 통합 관리 가능
- **고가용성 및 무중단 운영**: 마이크로서비스(MSA) 전환 가속화, 자동 확장(Auto Scaling), 자가 치유(Self-healing), 무중단 배포(Zero Downtime) 및 롤백(Rollback) 지원

**소프트웨어 아키텍처(모듈 처리) 방식 비교**

| **구분** | **설명 및 특징** |
| --- | --- |
| **Monolithic 방식** | 하나의 거대한 단일 코드베이스(단일 앱)로 모든 기능이 강하게 결합된 전통적 구조. 규모가 커질수록 전체 재배포가 무겁고 장애 격리 곤란 |
| **Modular 방식** | 단일 배포 단위 내부를 기능별 모듈로 논리적 분리한 구조. Monolithic보다 유지보수가 용이하나 배포는 여전히 단일 단위로 수행 |
| **Micro-Service 방식** | 기능별로 완전히 분리된 독립 서비스(컨테이너)로 구축하는 방식. 적은 리소스로 효율적 처리 가능, 뛰어난 확장성과 장애 격리, 서비스별 독립 배포 가능 |

---

## 클러스터 구조 및 핵심 리소스

노드(물리/가상 머신)가 모여 **클러스터(Cluster)**를 구성하고, 클러스터가 확장되어 클라우드 형성

```
[외부 사용자] ──▶ [Ingress (대표 입구/L7)] ──▶ [Service (고정 VIP/프론트)] ──▶ [Pod (유동 사설 IP/실제 앱)]
```

Use code with caution.

**① 노드(Node) 구성**

- **Master Node (Control Plane)**: 워커 노드들을 통제하고 조율(Orchestration)하는 지휘소(Control Tower) 역할
    - `kube-apiserver`, `kube-scheduler`, `kube-controller-manager`, `etcd`(클러스터 저장소) 등이 `kube-system` 네임스페이스에서 **시스템 Pod(Static Pod)** 형태로 동작
    - 일반 사용자 애플리케이션 Pod가 배치되지 않도록 기본적으로 **Taint(제한)** 설정 적용
- **Worker Node**: 실제 애플리케이션 Pod가 분산(Load Balancing)되어 실행되는 서버
    - 마스터의 명령을 수행하는 노드 에이전트 데몬인 **kubelet** 상시 동작 및 CRI(Container Runtime Interface)를 통한 **containerd** 등 컨테이너 런타임 제어

**② 주요 오브젝트 (회사 비유 및 역할)**

- **Namespace (회사의 각 부서)**: 클러스터 내부 리소스를 논리적으로 분리하는 작업 영역. 네임스페이스가 다르면 동일 이름의 리소스 공존 가능
- **Deployment (회사의 기획실)**: 파드 실행 개수(`replicas`)와 업데이트 방식을 관리하는 지침서. 내부적으로 **ReplicaSet**을 제어하여 장애 시 파드 자동 재생성 및 서비스 중단 없는 순차 교체(**무중단 배포/Rolling Update**) 지원
- **Pod (실무 담당자 / 최소 단위)**: 쿠버네티스의 최소 배포 단위로 하나 이상의 컨테이너 포함
    - **네트워크 특징**: IP는 컨테이너별이 아닌 **Pod 단위로 하나만 할당**, 한 파드 내 여러 컨테이너는 동일한 IP와 네트워크 공간 공유
    - **IP 특성**: 파드 재생성 시마다 변경되는 **유동 사설 IP** 부여 및 외부 IP 미할당 *(참고: 홀수 개 유지는 일반 파드가 아닌 `etcd`나 Master 노드 등 분산 합의 시스템의 과반수 투표를 위해 필수)*
- **Service (회사의 프론트 데스크)**: 유동적인 파드 IP 대신 안정적 접속을 위한 **고정 가상 IP(VIP)**와 단일 진입점 제공. 라벨(`selector`)이 일치하는 파드들로 트래픽 분산(Load Balancing)
    - **ClusterIP**: 클러스터 내부 통신용 고정 IP (기본값)
    - **NodePort**: 모든 워커 노드의 특정 포트를 개방하여 외부 접속 허용
    - **LoadBalancer**: 클라우드 공급자의 외부 로드밸런서 연동 및 공인 IP 할당
- **Ingress (회사의 대표 전화번호 / 입구)**: 클러스터 외부에서 유입되는 HTTP/HTTPS 요청을 URL이나 경로에 따라 각기 다른 내부 Service로 연결하는 L7 로드밸런서. 라우팅, DNS 연동, SSL/TLS 인증서 처리 담당
- **Volumes (외부 데이터 저장소)**: 파드 크래시 또는 재시작 시 내부 데이터 소멸을 방지하기 위해 DB(MySQL, MongoDB 등) 데이터를 영구 보존하는 외부 저장 공간(노드 내부, 클러스터 내부, 원격지 NAS 등) 연결

---

---

## 실습 및 운영 환경 도구 비교

| **도구** | **특징 및 용도** | **주요 실행 명령어** |
| --- | --- | --- |
| **Minikube** | 단일 노드 환경에서 Master와 Worker 역할을 동시에 수행하는 학습용 도구 (단일 노드이므로 멀티 노드 클러스터 구성 불가) | `minikube start --driver=docker`
`minikube status` |
| **Vagrant** | HashiCorp의 가상머신 프로비저닝 도구. `Vagrantfile`을 통해 호스트(노드 3대 구동 시 RAM 8GB 이상 권장) 위에 가상 멀티 노드 클러스터 자동 구성 | `vagrant ssh master` |
| **K3s** | Rancher에서 제작한 경량 쿠버네티스로 OS 위에서 직접 실행. etcd 대신 SQLite를 사용해 리소스 소모 최소화, 엣지 컴퓨팅 및 온프레미스 서버에 적합 | `curl -sfL https://k3s.io | sh -`
`kubectl get nodes` |
| **K3d** | Docker 컨테이너 위에서 K3s 클러스터를 구동하는 도구. 별도 서버 설치 없이 로컬 PC에서 멀티 클러스터 실습 및 CI 테스트 신속 수행 가능 | `k3d cluster create mycluster`
`kubectl get nodes` |

---

## Kubectl 핵심 명령어 및 YAML 작성법

클러스터 CLI 제어 시 **kubectl** 사용, GUI 관리 시 **Dashboard** 사용 (`kubectl --help`로 전체 옵션 확인)

**① 자주 쓰는 kubectl 명령어 분류**

- **기본 생성 및 조회**: `create`(생성), `run`(파드 실행), `expose`(서비스 노출), `get`(리소스 목록 조회, `o wide` 옵션으로 IP 및 노드 확인), `explain`(리소스 명세 확인)
- **수정 및 삭제**: `apply -f <파일.yaml>`(YAML 설정 적용), `edit`(실시간 편집), `patch`(필드 갱신), `delete -f <파일.yaml>`(YAML로 생성한 리소스 일괄 삭제)
- **배포 및 확장**: `scale`(파드 개수 수동 조절), `autoscale`(부하에 따른 자동 조절), `rollout`(업데이트 관리), `rollout undo`(이전 버전으로 롤백)
- **노드 및 클러스터 관리**: `cluster-info`(클러스터 정보), `top`(CPU/메모리 사용량), `cordon`(노드 스케줄링 중지), `uncordon`(스케줄링 재개), `drain`(유지보수를 위한 노드 내 파드 비우기), `taint`(노드 배치 제한 설정)
- **디버깅 및 문제 해결**: `describe`(상세 상태 및 이벤트 확인), `logs`(컨테이너 로그 확인), `exec`(실행 중인 컨테이너 내부 명령 실행), `port-forward`(로컬 포트와 파드 포트 연결)

**② YAML 명세서 기본 구조**

쿠버네티스 리소스를 `apiVersion`, `kind`, `metadata`, `spec`의 4가지 핵심 필드로 정의하며, **공백 2칸 들여쓰기** 표준 적용 (탭 문자 사용 금지)

**yaml**

```
apiVersion: apps/v1# 리소스의 API 버전kind: Deployment# 리소스 종류 (Deployment, Service, Pod, Ingress 등)metadata:# 리소스 이름, 라벨 등 메타정보name: nginxlabels:app: nginxspec:# 리소스 생성 명세replicas:1# 유지할 파드 복제 개수selector:# 관리할 파드 매칭 기준matchLabels:app: nginxtemplate:# 생성될 파드의 템플릿metadata:labels:app: nginxspec:# 실제 실행될 컨테이너 설정containers:
      -name: nginximage:nginx:1.14# 사용할 컨테이너 이미지
```

---

## Master 노드 초기화 및 트러블슈팅

클러스터 초기 구성 및 인증서 만료 시 조치 절차

**① Master 노드 초기화 및 CRI 오류 해결**

`kubeadm init` 실행 시 `[ERROR CRI]: container runtime is not running` 오류 발생 시 `containerd` 설정 초기화 후 재시작

**bash**

```
# 1. containerd 기본 설정 생성 및 CRI/SystemdCgroup 활성화
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
sudo sed -i's/disabled_plugins = \["cri"\]//g' /etc/containerd/config.toml
sudo sed -i's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
sudo systemctl restart containerd# 2. 기존 초기화 내역 리셋 후 재초기화
sudo kubeadm reset -f
sudo kubeadm init --apiserver-advertise-address=<Master_IP># 3. 일반 사용자 계정에서 kubectl 권한 설정
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

*(이후 출력되는 `kubeadm join ...` 명령어를 Worker 노드에서 실행하여 클러스터 합류 및 CNI 네트워크 플러그인 설치)*

**② 인증서 만료 갱신 방법**

클러스터 인증서 만료로 `kubectl` 명령 미동작 시 Master 노드의 `root` 권한으로 접속하여 갱신

**bash**

```
sudo kubeadm certs renew all# 모든 인증서 일괄 갱신
sudo kubeadm certs check-expiration# 인증서 만료 기간 정상 여부 확인
kubectl get nodes# 노드 상태 정상 조회 확인
```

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

쿠버네티스의 클러스터/파드/노드의 포함관계

</aside>

## ♤ 실무를 위해 꼭 기억하자(Only for me) ♤

<aside>
🧠

</aside>
