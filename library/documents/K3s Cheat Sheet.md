
## 1. Installation

### K3s Server 설치

```bash
curl -sfL https://get.k3s.io | sh -
```

### 노드 이름 지정하여 설치

```bash
curl -sfL https://get.k3s.io | K3S_NODE_NAME=k3s-server-01 sh -
```

### 특정 버전 설치

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=<version> sh -
```

### Agent 연결 토큰 확인 (Server)

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

### K3s Agent 설치 및 클러스터 연결

```bash
curl -sfL https://get.k3s.io | \
  K3S_URL=https://<SERVER_IP>:6443 \
  K3S_TOKEN=<TOKEN> \
  K3S_NODE_NAME=k3s-agent-01 \
  sh -
```

### Embedded etcd 기반 HA 클러스터 초기화

```bash
curl -sfL https://get.k3s.io | sh -s - server --cluster-init
```

### 추가 Server 연결 (HA)

```bash
curl -sfL https://get.k3s.io | \
  K3S_TOKEN=<TOKEN> \
  sh -s - server --server https://<SERVER_IP>:6443
```

> HA Embedded etcd 구성은 홀수 개의 Server 노드를 권장하며, 일반적으로 최소 3대로 구성한다.


## 2. K3s Service Management

### 버전 확인

```bash
k3s --version
kubectl version
```

### Server 상태 확인

```bash
sudo systemctl status k3s
```

### Server 시작 / 중지 / 재시작

```bash
sudo systemctl start k3s
sudo systemctl stop k3s
sudo systemctl restart k3s
```

### Agent 시작 / 중지 / 재시작

```bash
sudo systemctl start k3s-agent
sudo systemctl stop k3s-agent
sudo systemctl restart k3s-agent
```

### 부팅 시 자동 실행

```bash
sudo systemctl enable k3s
sudo systemctl enable k3s-agent
```

### Server 로그 확인

```bash
sudo journalctl -u k3s -f
sudo journalctl -u k3s -n 100
sudo journalctl -u k3s --since "1 hour ago"
```

### Agent 로그 확인

```bash
sudo journalctl -u k3s-agent -f
```


## 3. Configuration

### 주요 경로

| Path | Description |
|---|---|
| `/etc/rancher/k3s/config.yaml` | K3s 설정 |
| `/etc/rancher/k3s/k3s.yaml` | 관리자 Kubeconfig |
| `/etc/rancher/k3s/registries.yaml` | Private Registry 설정 |
| `/var/lib/rancher/k3s/` | K3s 데이터 |
| `/var/lib/rancher/k3s/server/node-token` | 노드 연결 토큰 |
| `/var/lib/rancher/k3s/server/manifests/` | 자동 배포 Manifest |
| `/var/lib/rancher/k3s/storage/` | 기본 Local Path Storage |

### Export the KUBECONFIG environment variable

```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml  
sudo kubectl --kubeconfig /etc/rancher/k3s/k3s.yaml get pods -A
helm ls --all-namespaces
```

### Specify the location of the kubeconfig file in the command

```bash
kubectl --kubeconfig /etc/rancher/k3s/k3s.yaml get pods --all-namespaces  
helm --kubeconfig /etc/rancher/k3s/k3s.yaml ls --all-namespaces
```

### Accessing the Cluster from Outside with kubectl

Copy `/etc/rancher/k3s/k3s.yaml` on your machine located outside the cluster as `~/.kube/config`. Then replace the value of the `server` field with the IP or name of your K3s server. `kubectl` can now manage your K3s cluster.

```bash
mkdir -p -m 700 "$HOME/.kube"

sudo install -m 600 -o "$(id -u)" -g "$(id -g)" \
  /etc/rancher/k3s/k3s.yaml "$HOME/.kube/config"

unset KUBECONFIG
kubectl get nodes

```

### Kubeconfig Context 확인

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <context-name>
```

### 클러스터 정보 확인

```bash
kubectl cluster-info
kubectl cluster-info dump
```

> 외부 PC에서 접근하는 경우 Kubeconfig의 server 주소를
> 접근 가능한 Server IP 또는 도메인으로 변경해야 한다.
> Kubeconfig와 노드 연결 토큰은 Git에 저장하지 않는다.


### install helm

```bash
sudo snap install helm --classic
helm version --short
helm list --all-namespaces
```

일단 호스트에 기본적으로 k3s, helm은 설치


#### 용량은 어디인가?
기본 설치에서 K3s 데이터는 /var/lib/rancher/k3s에 있고, local-path로 만든 앱 볼륨은 그 아래 storage에 저장됩니다. K3s 데이터 경로 · K3s 스토리지 문서

K3s 데이터가 있는 파일시스템의 총 용량과 여유 공간
sudo df -hT /var/lib/rancher/k3s

볼륨을 만들 때 사용할 실제 호스트 경로
sudo k3s kubectl -n kube-system get configmap local-path-config \
  -o jsonpath='{.data.config\.json}{"\n"}'


## 4. Node Management

### 노드 목록 조회

```bash
kubectl get nodes
kubectl get nodes -o wide
```

### 노드 상세 정보

```bash
kubectl describe node <node-name>
```

### 노드 리소스 사용량

```bash
kubectl top nodes
```

### 노드 Label 조회

```bash
kubectl get nodes --show-labels
```

### 노드 Label 추가 / 변경 / 삭제

```bash
kubectl label node <node-name> workload=cpu
kubectl label node <node-name> workload=gpu --overwrite
kubectl label node <node-name> workload-
```

### 노드 Taint 확인

```bash
kubectl get nodes \
  -o custom-columns='NAME:.metadata.name,TAINTS:.spec.taints'
```

### 노드 Taint 추가

```bash
kubectl taint nodes <node-name> dedicated=gpu:NoSchedule
```

### 노드 Taint 삭제

```bash
kubectl taint nodes <node-name> dedicated=gpu:NoSchedule-
```

### Taint 유형

| Effect | Description |
|---|---|
| NoSchedule | 허용되지 않은 신규 Pod 배치 제한 |
| PreferNoSchedule | 신규 Pod 배치를 가급적 회피 |
| NoExecute | 허용되지 않은 기존 Pod도 제거 |

### 노드 스케줄링 중지

```bash
kubectl cordon <node-name>
```

### 노드 유지보수 (Pod Eviction)

```bash
kubectl drain <node-name> --ignore-daemonsets
```

### 노드 스케줄링 재개

```bash
kubectl uncordon <node-name>
```

### 노드 삭제

```bash
kubectl delete node <node-name>
```

> drain은 기존 워크로드를 중단시킬 수 있다.
> 노드 삭제 전 Agent 중지 및 워크로드 이전 여부를 확인한다.


## 5. Namespace Management

### Namespace 조회

```bash
kubectl get namespaces
kubectl get ns
```

### Namespace 생성

```bash
kubectl create namespace dataops
kubectl create namespace mlops
kubectl create namespace llmops
```

### 기본 Namespace 설정

```bash
kubectl config set-context --current --namespace=mlops
```

### 기본 Namespace 복원

```bash
kubectl config set-context --current --namespace=default
```

### Namespace 삭제

```bash
kubectl delete namespace <namespace>
```

> Namespace 삭제 시 해당 Namespace 내 리소스도 삭제된다.


## 6. Resource Management

### 전체 주요 리소스 확인

```bash
kubectl get all -A
```

### Namespace별 리소스 확인

```bash
kubectl get all -n <namespace>
```

### 리소스 유형 확인

```bash
kubectl api-resources
```

### 리소스 상세 스키마 확인

```bash
kubectl explain deployment
kubectl explain deployment.spec
kubectl explain pod.spec.containers.resources
```

### 리소스 생성 및 변경 적용

```bash
kubectl apply -f deployment.yaml
kubectl apply -f manifests/
kubectl apply -k overlays/production/
```

### 적용 전 변경사항 확인

```bash
kubectl diff -f deployment.yaml
kubectl apply --dry-run=server -f deployment.yaml
```

### 리소스 YAML 조회

```bash
kubectl get deployment <name> -n <namespace> -o yaml
```

### 리소스 직접 편집

```bash
kubectl edit deployment <name> -n <namespace>
```

### 리소스 삭제

```bash
kubectl delete -f deployment.yaml
kubectl delete deployment <name> -n <namespace>
```

> get all은 ConfigMap, Secret, PVC 등을 포함한
> 모든 리소스를 조회하는 명령어는 아니다.
>
> Argo CD로 관리되는 리소스는 직접 편집하기보다
> Git의 Manifest를 수정하는 것을 원칙으로 한다.


## 7. Pod Management

### Pod 조회

```bash
kubectl get pods
kubectl get pods -A
kubectl get pods -A -o wide
```

### 실시간 Pod 상태 확인

```bash
kubectl get pods -n <namespace> -w
```

### 특정 Label을 가진 Pod 조회

```bash
kubectl get pods -l app=mlflow -n mlops
```

### 특정 노드에 배치된 Pod 조회

```bash
kubectl get pods -A \
  --field-selector spec.nodeName=<node-name>
```

### Pod 상세 정보

```bash
kubectl describe pod <pod-name> -n <namespace>
```

### Pod CPU / Memory 사용량

```bash
kubectl top pods -A
kubectl top pods -n <namespace> --containers
kubectl top pods -A --sort-by=memory
kubectl top pods -A --sort-by=cpu
```

### Pod 내부 접속

```bash
kubectl exec -it <pod-name> -n <namespace> -- /bin/bash
```

### Bash가 없는 컨테이너

```bash
kubectl exec -it <pod-name> -n <namespace> -- /bin/sh
```

### 특정 컨테이너 접속

```bash
kubectl exec -it <pod-name> \
  -c <container-name> -n <namespace> -- /bin/sh
```

### Pod 내부 명령어 실행

```bash
kubectl exec <pod-name> -n <namespace> -- df -h
kubectl exec <pod-name> -n <namespace> -- printenv
```

### 파일 복사

```bash
kubectl cp ./local-file \
  <namespace>/<pod-name>:/tmp/local-file

kubectl cp <namespace>/<pod-name>:/tmp/result.csv \
  ./result.csv
```

### Pod 삭제

```bash
kubectl delete pod <pod-name> -n <namespace>
```

> Deployment 등 Controller가 관리하는 Pod는 삭제 후
> 일반적으로 자동 재생성된다.


## 8. Logs & Events

### Pod 로그 확인

```bash
kubectl logs <pod-name> -n <namespace>
```

### 실시간 로그 확인

```bash
kubectl logs -f <pod-name> -n <namespace>
```

### 최근 100줄 로그

```bash
kubectl logs <pod-name> -n <namespace> --tail=100
```

### 최근 1시간 로그

```bash
kubectl logs <pod-name> -n <namespace> --since=1h
```

### 재시작 이전 컨테이너 로그

```bash
kubectl logs <pod-name> -n <namespace> --previous
```

### 특정 컨테이너 로그

```bash
kubectl logs <pod-name> -c <container-name> -n <namespace>
```

### Deployment 로그

```bash
kubectl logs deployment/<deployment-name> -n <namespace>
```

### Label 기반 로그 조회

```bash
kubectl logs -l app=mlflow -n mlops \
  --all-containers=true --prefix=true --tail=100
```

### 이벤트 확인

```bash
kubectl get events -A
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

### Warning 이벤트 확인

```bash
kubectl get events -A --field-selector type=Warning
```


## 9. Deployment Management

### Deployment 조회

```bash
kubectl get deployments -A
kubectl get deploy -n <namespace>
```

### Deployment 상세 정보

```bash
kubectl describe deployment <name> -n <namespace>
```

### Replica 수 변경

```bash
kubectl scale deployment <name> \
  --replicas=3 -n <namespace>
```

### 컨테이너 이미지 변경

```bash
kubectl set image deployment/<name> \
  <container-name>=<image>:<tag> -n <namespace>
```

### Rolling Restart

```bash
kubectl rollout restart deployment/<name> -n <namespace>
```

### 배포 진행 상태

```bash
kubectl rollout status deployment/<name> -n <namespace>
```

### 배포 이력 확인

```bash
kubectl rollout history deployment/<name> -n <namespace>
```

### 이전 버전으로 Rollback

```bash
kubectl rollout undo deployment/<name> -n <namespace>
```

### 특정 Revision으로 Rollback

```bash
kubectl rollout undo deployment/<name> \
  --to-revision=2 -n <namespace>
```

### 자동 스케일링 (HPA)

```bash
kubectl autoscale deployment <name> \
  --min=1 --max=5 --cpu-percent=70 -n <namespace>
```

### HPA 조회

```bash
kubectl get hpa -A
kubectl describe hpa <name> -n <namespace>
```

> CPU 기반 HPA를 사용하려면 Metrics Server 및
> 컨테이너의 CPU requests 설정이 필요하다.


## 10. Service & Networking

### Service 조회

```bash
kubectl get svc -A
kubectl get svc -n <namespace>
```

### Service 상세 정보

```bash
kubectl describe svc <service-name> -n <namespace>
```

### EndpointSlice 조회

```bash
kubectl get endpointslices -A

kubectl get endpointslices -n <namespace> \
  -l kubernetes.io/service-name=<service-name>
```

### Ingress 조회

```bash
kubectl get ingress -A
kubectl describe ingress <name> -n <namespace>
kubectl get ingressclass
```

### Network Policy 조회

```bash
kubectl get networkpolicy -A
```

### Service Port Forwarding

```bash
kubectl port-forward svc/mlflow 5000:5000 -n mlops
```

### Pod Port Forwarding

```bash
kubectl port-forward pod/<pod-name> 8080:8080 -n <namespace>
```

### Service 내부 DNS

```text
<service-name>.<namespace>.svc.cluster.local
```

예시:

```text
postgresql.dataops.svc.cluster.local:5432
mlflow.mlops.svc.cluster.local:5000
```

### Service 유형

| Type | Description |
|---|---|
| ClusterIP | 클러스터 내부 접근 |
| NodePort | 노드 IP와 지정 포트를 통한 접근 |
| LoadBalancer | LoadBalancer를 통한 접근 |
| ExternalName | 외부 DNS 이름 연결 |

### 주요 K3s 네트워크 포트

| Port | Protocol | Purpose |
|---|---|---|
| 6443 | TCP | Kubernetes API Server |
| 8472 | UDP | Flannel VXLAN |
| 10250 | TCP | Kubelet API |
| 2379-2380 | TCP | Embedded etcd (HA) |
| 80 / 443 | TCP | 기본 Ingress HTTP / HTTPS |
| 30000-32767 | TCP/UDP | 기본 NodePort 범위 |

> 실제 필요 포트는 CNI 및 클러스터 구성에 따라 달라진다.
> VXLAN 포트(8472)를 인터넷에 노출하지 않는다.


## 11. Storage Management

### StorageClass 조회

```bash
kubectl get storageclass
kubectl get sc
```

### PersistentVolume 조회

```bash
kubectl get pv
```

### PersistentVolumeClaim 조회

```bash
kubectl get pvc -A
```

### PVC 상세 정보

```bash
kubectl describe pvc <pvc-name> -n <namespace>
```

### 기본 StorageClass 확인

```bash
kubectl get sc
```

### 서버 디스크 사용량 확인

```bash
df -h
sudo du -sh /var/lib/rancher/k3s/*
sudo du -sh /var/lib/rancher/k3s/storage/*
```

### 주요 Storage 유형

| Type | Description |
|---|---|
| emptyDir | Pod 수명주기에 종속되는 임시 저장소 |
| hostPath | 특정 노드의 디렉터리 |
| Local Path | K3s 기본 로컬 영구 저장소 |
| NFS | 네트워크 공유 파일 저장소 |
| Longhorn | Kubernetes 분산 블록 스토리지 |
| Ceph | 분산 블록, 파일 및 오브젝트 스토리지 |

> 기본 Local Path Storage의 데이터는 특정 노드에 종속된다.
> 여러 노드 간 데이터 이동 및 HA가 필요하면 공유 또는
> 분산 스토리지 구성을 별도로 검토한다.


## 12. ConfigMap & Secret

### ConfigMap 조회

```bash
kubectl get configmap -A
kubectl get cm -n <namespace>
```

### ConfigMap 생성

```bash
kubectl create configmap app-config \
  --from-file=config.yaml -n <namespace>
```

### Secret 조회

```bash
kubectl get secrets -A
```

### Secret 상세 정보

```bash
kubectl describe secret <secret-name> -n <namespace>
```

### Secret 생성

```bash
kubectl create secret generic app-secret \
  --from-env-file=.env -n <namespace>
```

### Secret 값 확인

```bash
kubectl get secret <secret-name> -n <namespace> \
  -o jsonpath='{.data.password}' | base64 -d
```

> Base64는 암호화가 아니다.
> Secret 원문, 토큰, 인증정보를 Git에 커밋하지 않는다.


## 13. Resource Allocation

### 노드 Capacity / Allocatable 확인

```bash
kubectl describe node <node-name>
```

### 리소스 설정 예시

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "2"
    memory: "2Gi"
```

| Attribute | Description |
|---|---|
| requests | 스케줄링 시 확보 기준 |
| limits | 컨테이너 리소스 사용 상한 |
| 500m CPU | 0.5 CPU |
| 1000m CPU | 1 CPU |
| 1024Mi | 1 GiB |

### Namespace ResourceQuota 조회

```bash
kubectl get resourcequota -A
kubectl describe resourcequota -n <namespace>
```

### Namespace LimitRange 조회

```bash
kubectl get limitrange -A
```

### ResourceQuota 설정 예시

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: mlops-quota
  namespace: mlops
spec:
  hard:
    requests.cpu: "8"
    requests.memory: 16Gi
    limits.cpu: "16"
    limits.memory: 32Gi
    pods: "50"
```

> Pod 하나는 하나의 노드에 배치된다.
> 단일 Pod의 CPU 요청을 여러 노드에 분산할 수 없다.


## 14. GPU Management

### GPU 노드 상태 확인

GPU 서버에서 실행:

```bash
nvidia-smi
nvidia-smi -L
nvidia-smi -l 1
```

### GPU 노드 Label 지정

```bash
kubectl label node <gpu-node> workload=gpu
```

### GPU 노드 전용 Taint 설정

```bash
kubectl taint nodes <gpu-node> dedicated=gpu:NoSchedule
```

### Kubernetes GPU 인식 확인

```bash
kubectl get nodes \
  -o custom-columns='NAME:.metadata.name,GPU:.status.allocatable.nvidia\.com/gpu'
```

### GPU 워크로드 스케줄링 예시

아래는 Pod spec에 적용하는 설정이다.

```yaml
nodeSelector:
  workload: gpu

tolerations:
  - key: dedicated
    operator: Equal
    value: gpu
    effect: NoSchedule

containers:
  - name: gpu-worker
    image: <gpu-image>
    resources:
      limits:
        nvidia.com/gpu: 1
```

### NVIDIA 관련 Pod 조회

```bash
kubectl get pods -A | grep -i nvidia
```

> NVIDIA Driver, NVIDIA Container Toolkit 및
> NVIDIA Device Plugin 구성이 필요하다.
>
> K3s가 사용하는 Container Runtime 설정을 확인한다.
> Docker에서 GPU가 인식된다고 해서 Kubernetes에서도
> 자동으로 GPU가 인식되는 것은 아니다.
>
> 환경에 따라 runtimeClassName 설정이 필요할 수 있다.


## 15. Container Runtime

K3s는 기본적으로 containerd를 사용한다.

### Container 목록 조회

```bash
sudo k3s crictl ps
sudo k3s crictl ps -a
```

### Container 이미지 조회

```bash
sudo k3s crictl images
```

### Container 상세 정보

```bash
sudo k3s crictl inspect <container-id>
```

### Container Runtime 정보

```bash
sudo k3s crictl info
```

### Container 리소스 사용량

```bash
sudo k3s crictl stats
```

### 이미지 다운로드

```bash
sudo k3s crictl pull <image>:<tag>
```

### containerd 이미지 조회

```bash
sudo k3s ctr -n k8s.io images list
```

### 이미지 TAR 파일 Import

```bash
sudo k3s ctr -n k8s.io images import image.tar
```

### 이미지 TAR 파일 Export

```bash
sudo k3s ctr -n k8s.io images export \
  image.tar <image>:<tag>
```

> 수동 Import한 이미지는 해당 노드에만 존재한다.
> 멀티 노드에서는 Harbor 등 Registry 활용을 권장한다.


## 16. Private Registry

### Registry 설정 파일

```text
/etc/rancher/k3s/registries.yaml
```

### Harbor Registry 설정 예시

```yaml
mirrors:
  "harbor.example.com":
    endpoint:
      - "https://harbor.example.com"

configs:
  "harbor.example.com":
    tls:
      ca_file: /etc/ssl/certs/harbor-ca.crt
```

### 설정 적용

Server:

```bash
sudo systemctl restart k3s
```

Agent:

```bash
sudo systemctl restart k3s-agent
```

### Private Registry 인증 Secret

```bash
kubectl create secret docker-registry harbor-registry \
  --docker-server=harbor.example.com \
  --docker-username=<username> \
  --docker-password=<password> \
  -n <namespace>
```

### Pod 이미지 Pull 인증 설정

Pod spec:

```yaml
imagePullSecrets:
  - name: harbor-registry
```

> Registry 설정은 해당 Registry에 접근할 모든 노드에
> 적용해야 한다.
> 실제 비밀번호를 명령어 기록이나 Git에 남기지 않는다.


## 17. Job & CronJob

### Job 조회

```bash
kubectl get jobs -A
```

### CronJob 조회

```bash
kubectl get cronjobs -A
```

### CronJob 수동 실행

```bash
kubectl create job manual-job \
  --from=cronjob/<cronjob-name> -n <namespace>
```

### CronJob 일시 중지

```bash
kubectl patch cronjob <name> -n <namespace> \
  -p '{"spec":{"suspend":true}}'
```

### CronJob 재개

```bash
kubectl patch cronjob <name> -n <namespace> \
  -p '{"spec":{"suspend":false}}'
```


## 18. Backup & Recovery

### K3s Certificate 확인

```bash
sudo k3s certificate check
```

### Embedded etcd Snapshot 생성

```bash
sudo k3s etcd-snapshot save
```

### Snapshot 이름 지정

```bash
sudo k3s etcd-snapshot save --name manual-backup
```

### Snapshot 목록 조회

```bash
sudo k3s etcd-snapshot ls
```

### Snapshot 기본 저장 위치

```text
/var/lib/rancher/k3s/server/db/snapshots/
```

### 백업 대상

- Kubernetes Datastore
- K3s Server Token
- K3s Configuration
- PersistentVolume Data
- Kubernetes Manifest Repository
- External Database

> etcd-snapshot 명령어는 Embedded etcd 구성에 적용한다.
> 기본 단일 서버 SQLite 구성은 별도의 DB 백업이 필요하다.
>
> etcd Snapshot만으로 PVC 내부 데이터까지 백업되지는 않는다.


## 19. Troubleshooting

### 주요 Pod 상태

| Status | Possible Cause |
|---|---|
| Pending | 자원 부족, 스케줄링 제약, PVC 문제 |
| CrashLoopBackOff | 애플리케이션 반복 실행 실패 |
| ImagePullBackOff | 이미지 다운로드 실패 |
| ErrImagePull | Registry 또는 이미지 문제 |
| OOMKilled | 메모리 부족 또는 Limit 초과 |
| ContainerCreating | 이미지, 볼륨, 네트워크 초기화 |
| Terminating | 종료 처리 중 또는 Finalizer 문제 |
| Evicted | 노드 리소스 압박에 따른 제거 |
| Completed | 작업 정상 종료 |

### 비정상 Pod 확인

```bash
kubectl get pods -A \
  --field-selector=status.phase!=Running,status.phase!=Succeeded
```

### CrashLoopBackOff 대응

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --previous
```

### Pending 대응

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl describe node <node-name>
kubectl get pvc -n <namespace>
kubectl get events -n <namespace>
```

확인 사항:

- CPU / Memory 부족
- GPU 부족
- NodeSelector 불일치
- Taint / Toleration 불일치
- PVC Binding 실패

### ImagePullBackOff 대응

```bash
kubectl describe pod <pod-name> -n <namespace>
sudo k3s crictl images
sudo k3s crictl pull <image>:<tag>
```

확인 사항:

- 이미지 이름 및 Tag
- Registry 연결
- Registry 인증정보
- TLS 인증서
- DNS

### Node NotReady 대응

```bash
kubectl get nodes -o wide
kubectl describe node <node-name>
```

문제 노드에서 실행:

```bash
sudo systemctl status k3s-agent
sudo journalctl -u k3s-agent -n 100
free -h
df -h
ip addr
```

Server 노드인 경우 k3s-agent 대신 k3s 서비스를 확인한다.

### DNS 문제 확인

```bash
kubectl get pods -n kube-system
kubectl logs deployment/coredns -n kube-system
```

### Service 연결 문제 확인

```bash
kubectl get svc -n <namespace>
kubectl get endpointslices -n <namespace>
kubectl get pods -n <namespace> --show-labels
kubectl describe svc <service-name> -n <namespace>
```

### 네트워크 테스트용 임시 Pod

```bash
kubectl run network-test \
  --rm -it --restart=Never \
  --image=busybox:1.36 -- /bin/sh
```

Pod 내부:

```bash
nslookup kubernetes.default.svc.cluster.local
wget -O- http://<service-name>:<port>
```


## 20. Uninstall & Cleanup

> WARNING: 아래 명령어는 서비스 중단 및 데이터 삭제를
> 유발할 수 있으므로 운영 환경에서 주의한다.

### 사용하지 않는 컨테이너 이미지 정리

```bash
sudo k3s crictl rmi --prune
```

### K3s Runtime 중지 및 초기화

```bash
sudo /usr/local/bin/k3s-killall.sh
```

### K3s Agent 제거

```bash
sudo /usr/local/bin/k3s-agent-uninstall.sh
```

### K3s Server 제거

```bash
sudo /usr/local/bin/k3s-uninstall.sh
```

> uninstall은 로컬 Datastore 및 Local Storage의
> 데이터를 삭제할 수 있다.
> 실행 전 반드시 백업 여부를 확인한다.


## 21. kubectl Short Names

| Resource | Short Name |
|---|---|
| Namespace | ns |
| Node | no |
| Pod | po |
| Deployment | deploy |
| ReplicaSet | rs |
| StatefulSet | sts |
| DaemonSet | ds |
| Service | svc |
| Ingress | ing |
| ConfigMap | cm |
| PersistentVolume | pv |
| PersistentVolumeClaim | pvc |
| StorageClass | sc |
| HorizontalPodAutoscaler | hpa |
| CronJob | cj |
| ServiceAccount | sa |
| Event | ev |


## References

- [K3s Documentation](https://docs.k3s.io/)
- [K3s Quick Start](https://docs.k3s.io/quick-start)
- [K3s Server CLI](https://docs.k3s.io/cli/server)
- [K3s Agent CLI](https://docs.k3s.io/cli/agent)
- [K3s Private Registry](https://docs.k3s.io/installation/private-registry)
- [K3s Backup & Restore](https://docs.k3s.io/datastore/backup-restore)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [NVIDIA Device Plugin](https://github.com/NVIDIA/k8s-device-plugin)

#k3s #kubernetes #infrastructure #cheatsheet
