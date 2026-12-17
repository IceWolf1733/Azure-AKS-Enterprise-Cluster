# ?? Zero-Downtime Self-Healing Kubernetes Cluster (AKS Production Blueprint)

[![Kubernetes Manifest Validation CI](https://github.com)](https://github.com)

A production-grade **Kubernetes (AKS)** orchestration architecture engineered for **High Availability, Self-Healing, Zero-Downtime Rolling Updates, and Horizontal Pod Autoscaling (HPA)**.

## ?? Cluster Architecture

```text
[External Traffic / Load Balancer (Port 8090)]
                      -
                      ¡
-¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¬
-  Namespace: prod-media-cluster (East Asia / Hong Kong)        -
-                                                               -
-  -¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¬  -
-  - Horizontal Pod Autoscaler (HPA: Min 3 -> Max 10 Replicas)-  -
-  - Triggers scale-out at >50% CPU utilization              -  -
-  L¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦T¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦-  -
-                             -                                 -
-        -¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦+¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¬            -
-        ¡                    ¡                    ¡            -
-  -¦¦¦¦¦¦¦¦¦¦¦¬        -¦¦¦¦¦¦¦¦¦¦¦¬        -¦¦¦¦¦¦¦¦¦¦¦¬      -
-  -  Pod #1   -        -  Pod #2   -        -  Pod #3   -      -
-  - (Running) -        - (Running) -        - (Running) -      -
-  L¦¦¦¦¦T¦¦¦¦¦-        L¦¦¦¦¦T¦¦¦¦¦-        L¦¦¦¦¦T¦¦¦¦¦-      -
-        L¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦+¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦-            -
-                             ¡                                 -
-               -¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¬                   -
-               - ConfigMap (Central Config)-                   -
-               L¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦-                   -
L¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦¦-
```

## ??? Enterprise SRE & Kubernetes Features

* **Namespace Isolation (`01-namespace.yaml`):** Isolates production workloads into a dedicated `prod-media-cluster` namespace with regional metadata labels.
* **Decoupled Configuration (`02-configmap.yaml`):** Injects environment variables dynamically into pods without hardcoding settings inside container images.
* **Zero-Downtime Rolling Updates (`03-deployment.yaml`):** Configured with `maxUnavailable: 0` and `maxSurge: 1` to guarantee 100% uptime during deployments.
* **Active Health Probes:** Implements both `readinessProbe` (traffic gating) and `livenessProbe` (automated deadlock recovery) over HTTP.
* **Resource Governance:** Enforces strict CPU (`100m` req / `250m` limit) and Memory (`64Mi` req / `128Mi` limit) quotas to prevent noisy-neighbor exhaustion.
* **Auto-Scaling & Self-Healing (`05-autoscaler.yaml`):** Automatically replaces terminated pods within seconds and scales replicas from `3` up to `10` under load.
* **Strict CI Schema Validation:** GitHub Actions runs `kubeconform -strict` on every commit to enforce Kubernetes API compliance.

## ?? Deployment & Self-Healing Verification

```bash
# 1. Deploy all cluster layers
kubectl apply -f manifests/

# 2. Verify Pods, LoadBalancer Service, and HPA
kubectl get all -n prod-media-cluster

# 3. Simulate Pod failure to observe automated self-healing
kubectl delete pod -l app=media-gateway -n prod-media-cluster --wait=false
kubectl get pods -n prod-media-cluster -w
```
