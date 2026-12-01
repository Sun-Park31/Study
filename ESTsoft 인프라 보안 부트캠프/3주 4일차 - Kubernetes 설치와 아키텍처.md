# 3주 4일차 - Kubernetes 설치와 아키텍처

Gitten: No
Group: EST 01

### ☆ 쿠버네티스 핵심 아키텍처 및 네트워크 ☆

---

## Pod(파드)의 개념과 특징

- **기본 실행 단위**: 원칙적으로 하나의 이미지는 하나의 파드로 실행되지만, 서로 밀접하게 관련된 여러 컨테이너(사이드카 등)를 하나의 파드 안에 함께 실행 가능.
- **일회성 및 동적 IP**: 파드는 고유한 내부 IP를 가지지만 영구적 유지 불가. 장애나 재배포 시 언제든 삭제되고 새 파드로 대체되며 이때 IP가 변경되므로, 파드 IP를 고정 주소처럼 의존 불가.
- **다른 객체와의 결합**: 단독 실행도 가능하지만 **Service, Controller(Deployment 등), PersistentVolume, ConfigMap, Secret** 등과 함께 사용할 때 안정적 운영 가능.

---

## 파드 간 통신과 네트워크 구조

- **파드 간 직접 통신 원칙**:
    - 쿠버네티스 네트워크 모델에서는 **같은 노드 내 파드뿐 아니라 서로 다른 노드에 있는 파드끼리도 NAT 없이 파드 IP로 직접 통신 가능** (CNI 플러그인이 정상 작동 중일 때 기준).
    - 그래픽 환경이 없는 파드 쉘에서는 `curl http://<파드_IP>` 명령으로 웹 서버의 텍스트 응답을 확인해 연결 여부 테스트.
    - 다른 노드의 파드 IP로 통신 실패 시 CNI 네트워크 설정 오류, 방화벽 차단, 또는 `NetworkPolicy`에 의한 접근 제어 적용 상태.
- **호스트(Ubuntu)의 가상 네트워크 인터페이스**:
    - 호스트 콘솔에서 `ip addr`(`ip a`) 실행 시 물리 NIC(`ens33` 등) 외에 Docker 환경의 **`docker0` (`172.17.0.1`)** 및 쿠버네티스 CNI 브리지(`cni0`, `flannel.1` 등) 확인 가능.
    - 파드 생성 시마다 호스트에 파드 내부와 연결되는 가상 네트워크 인터페이스인 **`veth`(Virtual Ethernet)** 생성 및 파드 수만큼 증가 *(참고: `vboxnet`은 VirtualBox 가상머신용 인터페이스)*.
- **네임스페이스(Namespace)의 역할**:
    - 클러스터 내 리소스의 이름, 권한, 자원 할당량 등을 **논리적으로 격리**하는 작업 공간.
    - 시스템 객체는 `kube-system`, 기본 공간은 `default`, `n <이름>` 옵션 지정 시 해당 네임스페이스에 생성.
    - 네임스페이스가 다르면 같은 이름의 파드 생성 시 충돌하지 않으나, **기본적으로 네트워크 통신까지 차단되지는 않으므로** 파드 간 통신 가능.

---

## 파드 상태 및 트러블슈팅

**주요 파드 상태**

- **Pending**: 파드 생성 요청은 접수되었으나 스케줄링 대기 중이거나 이미지를 받기 전 상태.
- **ContainerCreating**: 이미지 다운로드 중 또는 컨테이너 생성 중 상태. 마운트해야 할 **ConfigMap**이나 **Secret** 부재 시에도 해당 상태 유지 가능.
- **Running**: 파드 내 모든 컨테이너가 생성되어 정상 실행 중인 상태.
- **CrashLoopBackOff**: 파드 내 컨테이너가 시작 후 비정상 종료되어 재시작을 반복하는 상태.
- **Terminating**: 종료 시그널 수신 후 유예 시간 동안 컨테이너 완전 종료를 기다리는 상태.
- **Succeeded / Completed**: 파드 내 모든 컨테이너가 에러 없이 정상적으로 작업을 마치고 종료된 상태.
- **Error / Failed / Unknown**: `Error` 및 `Failed`는 컨테이너 비정상(에러 코드 반환) 종료 상태, `Unknown`은 노드 통신 두절 등으로 파드 상태 확인 불가 상태.

**`CrashLoopBackOff` 상태 해결 절차**

1. `kubectl get pods -o wide`로 파드 상태 및 배치된 노드 확인.
2. `kubectl describe pod <파드_명>`으로 하단의 `Events` 항목을 통한 정확한 실패 원인 파악.
3. `kubectl logs --previous --tail 10 <파드_명>`으로 직전 종료된 컨테이너의 마지막 로그 10줄 확인.
4. `kubectl logs -f deploy/<디플로이먼트_명> -n <네임스페이스>`로 디플로이먼트 로그 실시간 추적.
5. 컨테이너가 할 일이 없어 즉시 종료되는 문제라면 매니페스트(`kubernetes.yaml`)에서 `imagePullPolicy` 점검 및 테스트용으로 `command: ["/bin/sh", "-ec", "while :; do echo '.' ; sleep 6000 ; done"]`처럼 프로세스 유지 설정 후 재배포.
6. `kubectl get pods -o wide`로 `Running` 상태 전환 확인.

**파드 종료 명령어**

- 기본 종료(기본 유예시간 30초): `kubectl delete pod <파드_명>`
- 유예시간 직접 지정: `kubectl delete pod <파드_명> --grace-period=60`

---

---

## Label, Depolyment 및 무중단 업그레이드

- **Label (라벨)**: 리소스에 부여하는 키-값(Key-Value) 쌍의 식별표. **Service가 트래픽을 전달할 파드를 찾을 때**(`spec.selector`)나 ReplicaSet이 관리할 파드 개수 파악 시 사용.
- **Deployment & ReplicaSet**:
    - Deployment는 ReplicaSet을 제어해 파드의 배포와 업데이트를 관리하는 상위 오브젝트.
    - 지정된 `replicas` 개수만큼 파드를 항상 유지하며, 파드 장애 시 자동으로 새 파드를 생성해 복구(Self-healing).
- **무중단 파드 이미지 업그레이드 (Rolling Update)**:
    1. 초기 배포: `kubectl apply -f deployment-nginx.yaml` (`nginx:1.10` 이미지 배포)
    2. 변경 이력 주석(Annotation) 기록: `kubectl annotate deployment my-nginx-deploy kubernetes.io/change-cause="update to 1.14"` *(구버전의 `-record` 옵션은 현재 Deprecated)*
    3. 즉석 이미지 변경: `kubectl set image deployment my-nginx-deploy nginx=nginx:1.14` 명령 실행 시 파드를 하나씩 순차 교체하여 서비스 중단 없이 업그레이드.
    - *(참고: `kubectl apply` 실행 시 신규 생성은 `created`, 설정 변경은 `configured`, 변경 사항 없음은 `unchanged`로 표시)*

---

## Service의 역할과 타입

- **Service의 필요성**: 파드 IP의 유동성 때문에 클라이언트가 파드에 안정적으로 접속할 수 있도록 **고정된 단일 진입점(고정 IP와 DNS 이름)** 제공.
- **주요 기능**: `Selector`(라벨 매칭)를 통해 연결된 파드들에게 트래픽을 분산(**로드 밸런싱**)하여 **내결함성(Fault Tolerance)** 향상. 내부 CoreDNS를 통해 파드 IP 대신 **Service 이름**으로 통신 가능.

| **서비스 타입** | **접근 범위 및 설명** |
| --- | --- |
| **ClusterIP** | 쿠버네티스 **클러스터 내부**에서만 파드 접근 시 사용하는 기본 타입 (**외부 직접 접근 불가**). |
| **NodePort** | 모든 노드의 특정 포트(기본 `30000~32767`)를 동일하게 개방하여 **클러스터 외부에서 `<노드IP>:<NodePort>`로 접근 가능**. |
| **LoadBalancer** | 클라우드 환경(AWS, GCP 등)에서 외부 로드밸런서를 동적 생성·연결하여 외부 트래픽을 파드로 전달. |

---

## 쿠버네티스 핵심 구성 요소

| **구성 요소** | **역할 및 설명** |
| --- | --- |
| **kubectl** | 쿠버네티스 클러스터에 명령을 내리고 상태를 조회하는 CLI 도구. |
| **kube-apiserver** | 모든 REST API 요청을 검증·처리하고 클러스터 상태를 관리하는 컨트롤 플레인의 핵심 관문. |
| **kube-scheduler** | 새로 생성된 파드의 리소스 요구사항과 조건을 평가해 실행하기에 가장 적합한 노드 선택. |
| **etcd** | **CoreOS가 개발**한 분산 키-값(Key-Value) 저장소로, 클러스터의 모든 상태와 설정 데이터 저장. 데이터 유실 시 클러스터 전체 마비로 이어지므로 백업과 고가용성 유지 필수. |
| **kubelet** | 각 워커 노드에서 실행되는 에이전트로, 파드 내 컨테이너 실행 및 상태 보고, 프로브(Probe) 점검 수행 *(메트릭 수집은 `kubelet`에 내장된 `cAdvisor`가 담당)*. |
| **kube-proxy** | 각 노드에서 실행되며 Service로 들어온 트래픽이 실제 파드로 전달되도록 노드의 네트워크 규칙(`iptables` 또는 `IPVS`) 관리. |
| **coredns** | 클러스터 내부 DNS 서버로, **Service 이름과 IP 주소를 매핑해 등록**하고 파드의 DNS 질의 처리 (K8s 1.11 버전부터 `kube-dns` 대체). |
| **kube-flannel** | 여러 노드 간 파드들이 서로 통신할 수 있도록 가상의 **오버레이(Overlay) IPv4 네트워크**를 구성해 주는 CNI 플러그인. |
| **calico-node / calico-kube-controllers** | 라우팅(BGP 등) 기반의 고성능 네트워킹과 **네트워크 접근 제어(NetworkPolicy)** 기능을 제공하는 CNI 플러그인. |
| **kubernetes-dashboard** | 웹 브라우저 기반의 GUI로 쿠버네티스 리소스를 조회하고 관리할 수 있는 대시보드. |

---

## 함께 알아두면 좋은 리눅스 기본 명령어

- **`head` / `tail`**: 파일의 처음(`head`) 또는 끝(`tail`)에서 기본 10줄 출력. `5`처럼 숫자 지정 시 해당 줄 수만큼만 출력.
- **`tail -f <파일경로>`**: 로그 파일에 새로 추가되는 내용을 **실시간 모니터링** (예: `tail -f /var/log/secure`).
- **`/dev/null`**: 입력되는 모든 데이터를 버리는 특수 장치 파일(블랙홀)로, 불필요한 출력이나 에러 메시지를 화면에 표시하지 않을 때 리다이렉션(`> /dev/null`)하여 사용.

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
