# 4주 1일차 - Kubernetes 운영·보안·종합 프로젝트

Gitten: No
Group: EST 01

### ☆ 실무 중심 쿠버네티스 아키텍처 정리 (PV/PVC, 오토 스케일링, 트러블슈팅) ☆

---

## 인프라 아키텍처 및 스토리지(저장공간) 구조

호스트(Ubuntu) 위에 가상머신(Guest VM)과 쿠버네티스 클러스터가 구성되고, 외부 저장소(NAS/NFS)가 PV와 PVC를 통해 연결되는 구조.

- **인프라 계층 구조 (다이어그램 좌측)**
    - **Host (Ubuntu):** 가장 하단의 물리적/기본 운영체제 환경으로, 파드와 컨테이너에 CPU·RAM 및 로컬 디스크(`ephemeral-storage`) 리소스를 할당함.
    - **Guest (VMware 등):** 호스트 위에 구동되는 가상머신 환경으로, 쿠버네티스 클러스터(Master 및 Worker 노드)가 위치함.
    - **파드의 데이터 휘발성:** 파드 내부 파일 시스템에도 데이터 저장은 가능하나, 파드 재시작 또는 삭제 시 데이터가 소멸하는 휘발성(Ephemeral)을 가지므로 영구 보관용으로 부적합함.
- **외부 저장소 연동 및 PV / PVC (다이어그램 우측)**
    - **NFS와 Samba:** 데이터를 영구 저장하기 위해 외부 저장소(NAS 등)나 별도 Linux 파드를 구축함. Linux 간 파일 공유는 **NFS**, Windows와 Linux 간 파일·프린터 공유는 **Samba**를 사용함.
    - **PV (Persistent Volume):** 관리자가 클러스터에 미리 생성해 두는 영속적인 외부 저장공간(NFS, iSCSI, GlusterFS, AWS EBS, GCP Persistent Disk 등) 리소스. (AWS 환경에서는 주로 EKS와 EBS CSI Driver를 연동함)
    - **PVC (Persistent Volume Claim):** 파드가 PV의 저장공간을 요청하기 위해 생성하는 별도의 '스토리지 요청서' 리소스. 파드는 볼륨 설정에서 이 PVC 이름을 참조해 연결함.
    - **추상화의 장점:** 파드의 YAML 파일에 스토리지 종류를 일일이 명시하지 않고 PVC만 연결해 두면, K8s가 조건(용량, 접근 모드 등)에 맞는 PV를 자동으로 매핑함.

---

## 보안 및 권한 관리 (SA & RBAC)

- **계정 및 권한 체계:** 다수의 개발자와 애플리케이션이 공존하는 클라우드 환경에서는 **RBAC(Role Based Access Control)** 기반의 **SA(Service Account)**를 사용해 권한을 통제함.
- **관리자 권한:** `~/.kube/config` 파일에 정의된 `kubernetes-admin` 계정이 Linux의 `root`와 같은 최고 권한을 보유함.
- **권한 규칙(Rules) 설정:**
    - `apiGroups`: 대상 오브젝트의 API 그룹 지정(`kubectl api-resources`로 확인).
    - `resources`: 제어할 대상 오브젝트(예: `services`, 약어 `svc`) 지정(`kubectl get svc`로 조회).
    - `verbs`: 허용할 동작(`get`, `list`, `watch`, `create`, `update`, `patch`, `delete` 또는 전체 ) 명시.

---

## 리소스 관리 및 오토 스케일링 (Auto-Scale)

- **수동 스케일링 및 버전 관리**
    - **파드 개수 조절:** `kubectl scale deployment nginx --replicas=5` 명령으로 실행 중인 파드 수를 즉석에서 증감함.
    - **이미지 버전 변경:** 쿠버네티스 환경에서는 `kubectl set image deployment/nginx nginx=nginx:1.4`로 버전을 올리거나 `kubectl rollout undo`로 이전 버전(`nginx:1.1`)으로 무중단 롤백함. (도커 단독 실행 시에는 기존 컨테이너 삭제 후 재실행 필요)
    - **특정 노드 배치(nodeSelector):** `kubectl label nodes worker-2 dedicated=nginx`처럼 노드에 라벨을 부여한 뒤, `nodeSelector`를 활용해 특정 노드(예: `worker-2`)에 파드를 집중 배치함.
- **자동 스케일링 (Auto-Scale)**
    - **HPA (Horizontal Pod Autoscaler):** 파드의 CPU·RAM 사용률을 주기적으로 감시하여 설정된 범위(`MinReplicas <= replicas <= MaxReplicas`) 내에서 파드(Replica) 수를 자동 증감함.
        - **목표 파드 수 계산식:** `원하는 파드 수 = ceil[ 현재 파드 수 × (현재 평균 사용률 / 목표 사용률) ]` (소수점 발생 시 **올림** 처리).
    - **CA (Cluster Autoscaler):** 클라우드 API와 연계하여 HPA로 파드가 늘어나 노드 자원이 부족해질 때 노드(VM) 자체를 자동으로 추가하거나, 유휴 노드를 삭제함.
    - **운영 전략:** On-Demand 클라우드에서는 비용 최적화를 위해, On-Premise에서는 시간대별 업무(주간 웹 트래픽 대응 vs 심야 데이터 백업 배치) 효율화를 위해 활용함.

---

## 개발, 운영 도구 및 트러블슈팅 팁

- **컨테이너 및 이미지 관련**
    - **BusyBox와 Alpine:** **BusyBox**는 리눅스 핵심 유틸리티를 하나로 묶은 경량 도구 모음(약 1~4MB)이며, 이를 기반으로 만든 초경량 리눅스 배포판이 **Alpine Linux**(약 5~8MB)임.
    - **APK 확장자 구분:** Dockerfile에서 `apk`는 Alpine Linux의 패키지 매니저를 뜻하며, 스마트폰에서는 Android 앱 설치 파일 확장자를 의미함. (악성 APK는 안드로이드 샌드박스 구조상 타 앱 메모장을 직접 읽기보다 접근성·SMS 권한 탈취 및 피싱 화면을 통해 정보를 노림)
    - **이미지 배포:** 생성한 이미지는 **Docker Hub** 또는 **GHCR(GitHub Container Registry)** 등 전용 컨테이너 레지스트리에 업로드하여 클라이언트가 `docker pull`로 내려받아 컨테이너로 실행하게 함.
- **모니터링 및 관리 도구**
    - **Kubernetes Dashboard:** CLI(명령줄) 작업을 웹 기반 그래픽(GUI)으로 수행할 수 있게 해주는 도구.
    - **Prometheus & Grafana:** 쿠버네티스 클러스터의 리소스 및 상태 메트릭을 수집하고 시각화하여 모니터링하는 도구.
- **노드 장애(ContainerCreating 멈춤 현상) 복구 절차**
    1. `master` 노드에서 `exit`를 두 번 입력해 호스트(Ubuntu 쉘)로 빠져나옴.
    2. `vagrant halt worker-2`로 멈춘 워커 노드를 종료한 뒤, `vagrant up worker-2`로 재부팅함.
    3. `vagrant ssh master`로 마스터 노드에 재접속 후 `sudo su`로 관리자 권한을 얻어 작업을 이어감.
- **개발 및 AI 활용 방향:** C, Python, Bash Shell, JavaScript 코드는 기본 구조를 이해하는 데 집중하고, 실제 코드 작성·설명·개선 작업은 AI(Claude 등)에 맡기며 **사람은 핵심 의사 결정에 집중**하는 것이 효율적임.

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
