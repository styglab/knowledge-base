코더는 안쓰기로 함. 현재 오버엔지니어링임. 무료버전으로는 프로젝트별 권한 관리가 힘듬

### 1. Coder 네임스페이스 생성

sudo k3s kubectl create -f clusters/onprem/coder/prerequisites.yaml

### 2. CoreDNS 변경 사항 확인

sudo k3s kubectl diff -f clusters/onprem/dns/identity.yaml

sudo k3s kubectl apply -f clusters/onprem/dns/identity.yaml

bash clusters/onprem/scripts/tls/create-ingress-tls.sh \
  "$HOME/.local/share/ai-platform-ca" coder