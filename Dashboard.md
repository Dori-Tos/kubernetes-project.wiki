# Kubernetes Dashboard

## Installation
- Install HELM (package manager for K8) 'choco install kubernetes-helm' for windows
- run 
```bash
helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/'
```

- run 
```bash
helm upgrade --install kubernetes-dashboard kubernetes-dashboard/kubernetes-dashboard --namespace default'
```

- run 
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml' 
```

## Network Setup
- Proxy setting 
```bash
kubectl -n default port-forward svc/kubernetes-dashboard-kong-proxy 8443:443
```
Needs to be run each time cluster is relaunched

## Web UI
- This will create a new token to connect to the dashboard. Needs to be done each time the cluster is relaunched
```bash
kubectl create token dashboard -n default
```
- Connect to the dashboard on this URL
```bash
https://[serverIP]:8443
```

# Kubernetes Dashboard Metrics Setup Guide

This guide shows how to enable metrics in your Kubernetes Dashboard when it's already installed but not displaying CPU/memory usage.

## Prerequisites

- Kubernetes cluster running
- Kubernetes Dashboard already installed and accessible
- `kubectl` configured to access your cluster

## Problem

If your Kubernetes Dashboard is not showing metrics (CPU/memory usage charts), it's likely because:
- Metrics Server is not installed, or
- Metrics Server is installed but not working properly due to TLS certificate issues

## Solution

### Step 1: Check if Metrics Server is installed

```bash
kubectl get deployment metrics-server -n kube-system
```

**If you get "NotFound" error:**
- Metrics Server is not installed. Install it first:
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

**If you see output but READY shows 0/1:**
- Metrics Server is installed but not working. Continue to Step 2.

### Step 2: Check Metrics Server logs

```bash
# Get the pod name
kubectl get pods -n kube-system -l k8s-app=metrics-server

# Check logs (replace pod name with actual name from above)
kubectl logs <metrics-server-pod-name> -n kube-system
```

### Step 3: Fix TLS Certificate Issues (Common for local clusters)

If you see errors like:
```
tls: failed to verify certificate: x509: cannot validate certificate for [IP] because it doesn't contain any IP SANs
```

**Fix by adding the `--kubelet-insecure-tls` argument:**

```bash
kubectl patch deployment metrics-server -n kube-system --type=json -p="[{\"op\": \"add\", \"path\": \"/spec/template/spec/containers/0/args/-\", \"value\": \"--kubelet-insecure-tls\"}]"
```

### Step 4: Wait for deployment to roll out

```bash
kubectl rollout status deployment/metrics-server -n kube-system
```

### Step 5: Verify metrics are working

```bash
# Check node metrics
kubectl top nodes

# Check pod metrics
kubectl top pods --all-namespaces
```

**Expected output:**
```
NAME             CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)   
docker-desktop   1293m        6%       4558Mi          59%
```

## Verification

1. Refresh your Kubernetes Dashboard
2. Navigate to any node or pod view
3. You should now see CPU and memory usage charts
4. Metrics will be available across all dashboard views

## Common Issues

### Issue: "error: metrics not available yet"
**Solution:** Wait 1-2 minutes after fixing metrics-server, then try again.

### Issue: Still no metrics in dashboard
**Solutions:**
1. Clear browser cache and refresh
2. Check if dashboard has proper RBAC permissions to access metrics API
3. Verify metrics API is accessible: `kubectl get --raw /apis/metrics.k8s.io/v1beta1/nodes`

### Issue: Metrics working in CLI but not in dashboard
**Solution:** Check dashboard logs for any API access errors:
```bash
kubectl logs -n kubernetes-dashboard deployment/kubernetes-dashboard
```

## Security Note

The `--kubelet-insecure-tls` flag disables TLS verification between metrics-server and kubelet. This is acceptable for development/local environments but not recommended for production. For production, properly configure kubelet certificates with appropriate SANs.

## Alternative: Fresh Metrics Server Installation

If the patch doesn't work, you can completely reinstall metrics-server:

```bash
# Delete existing metrics-server
kubectl delete deployment metrics-server -n kube-system

# Install with insecure TLS flag
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Patch immediately after installation
kubectl patch deployment metrics-server -n kube-system --type=json -p="[{\"op\": \"add\", \"path\": \"/spec/template/spec/containers/0/args/-\", \"value\": \"--kubelet-insecure-tls\"}]"
```

---

**✅ Success Indicator:** When working correctly, you should see CPU and memory usage percentages and graphs throughout your Kubernetes Dashboard interface.