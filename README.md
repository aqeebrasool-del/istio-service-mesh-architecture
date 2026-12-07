# Istio Service Mesh Architecture

[![Istio](https://img.shields.io/badge/Istio-Service_Mesh-466BB0?style=for-the-badge&logo=istio&logoColor=white)](https://istio.io/)
[![mTLS](https://img.shields.io/badge/Security-Strict_mTLS-10B981?style=for-the-badge)](https://istio.io/)

Istio service mesh architecture with **strict mTLS**, traffic management, **canary deployments**, **blue-green releases**, **circuit breakers**, retries, and **API Gateway** integration.

## Traffic Management Flow

```mermaid
flowchart LR
    GW["Istio Ingress / API Gateway"] -->|90% Traffic| V1["Service v1 (Stable)"]
    GW -->|10% Canary| V2["Service v2 (Canary)"]
    V1 <-->|Strict mTLS| V2
```

## Quick Start

```bash
kubectl apply -f manifests/virtualservice-canary.yaml
```
