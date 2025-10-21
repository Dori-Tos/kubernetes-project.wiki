# Kubernetes Dashboard

## Installation
- Install HELM (package manager for K8) 'choco install kubernetes-helm' for windows
- run 'helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/'
- run 'helm upgrade --install kubernetes-dashboard kubernetes-dashboard/kubernetes-dashboard --namespace default'

## Network Setup
- Proxy setting : 'kubectl -n default port-forward svc/kubernetes-dashboard-kong-proxy 8443:443'
<br /> Needs to be run each time cluster is relaunched

## Web UI
- www.[serverIP]:8443