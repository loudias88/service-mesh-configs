# Service Mesh Configs

![Istio](https://img.shields.io/badge/Istio-%3E%3D1.20-blue?logo=istio)
![Linkerd](https://img.shields.io/badge/Linkerd-%3E%3D2.14-green)
![License](https://img.shields.io/badge/License-MIT-green)

Complete service mesh configurations for Istio and Linkerd. Includes traffic management, security policies, observability, and deployment patterns like canary releases and circuit breakers.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Istio Configuration](#istio-configuration)
- [Linkerd Configuration](#linkerd-configuration)
- [Traffic Management](#traffic-management)
- [Security](#security)
- [Observability](#observability)
- [Deployment Patterns](#deployment-patterns)
- [Dashboards](#dashboards)
- [Contributing](#contributing)
- [License](#license)

## Overview

- **Istio** configs for traffic management, security, observability
- **Linkerd** configs for lightweight service mesh
- **mTLS** strict mode for zero-trust networking
- **Traffic management** with VirtualServices, DestinationRules
- **Authorization policies** for service-to-service RBAC
- **Circuit breaker** and retry patterns
- **Canary deployment** examples
- **Grafana dashboards** for mesh observability

## Prerequisites

- Kubernetes cluster >= 1.28
- Istio >= 1.20 or Linkerd >= 2.14
- Prometheus

## Project Structure

```
service-mesh-configs/
├── istio/
│   ├── istio-system/
│   │   └── istio-operator.yaml
│   ├── gateways/
│   │   ├── ingress-gateway.yaml
│   │   └── egress-gateway.yaml
│   ├── virtual-services/
│   │   ├── api-routing.yaml
│   │   ├── canary-split.yaml
│   │   └── header-routing.yaml
│   ├── destination-rules/
│   │   ├── circuit-breaker.yaml
│   │   └── load-balancing.yaml
│   ├── authorization-policies/
│   │   ├── default-deny.yaml
│   │   └── service-to-service.yaml
│   ├── peer-authentication/
│   │   └── strict-mtls.yaml
│   ├── telemetry/
│   ├── service-entries/
│   └── envoy-filters/
├── linkerd/
│   ├── control-plane/
│   ├── service-profiles/
│   ├── traffic-split/
│   └── authorization-policy/
├── dashboards/
│   ├── istio-mesh-overview.json
│   ├── istio-service-detail.json
│   └── linkerd-overview.json
└── README.md
```

## Quick Start

### Istio

```bash
istioctl install -f istio/istio-system/istio-operator.yaml
kubectl label namespace default istio-injection=enabled
kubectl apply -f istio/gateways/
kubectl apply -f istio/peer-authentication/
kubectl apply -f istio/authorization-policies/
```

### Linkerd

```bash
linkerd install | kubectl apply -f -
linkerd check
kubectl get deploy -o yaml | linkerd inject - | kubectl apply -f -
kubectl apply -f linkerd/service-profiles/
```

## Istio Configuration

### Traffic Management

| Resource | Description |
|----------|-------------|
| **VirtualService** | HTTP routing, retries, timeouts |
| **DestinationRule** | Load balancing, circuit breaker |
| **Gateway** | Ingress/Egress traffic |
| **ServiceEntry** | External service registration |

### Security

| Resource | Description |
|----------|-------------|
| **PeerAuthentication** | mTLS mode (strict/permissive) |
| **AuthorizationPolicy** | Service-to-service access control |
| **RequestAuthentication** | JWT validation |

## Linkerd Configuration

| Resource | Description |
|----------|-------------|
| **ServiceProfile** | Retries, timeouts, route metrics |
| **TrafficSplit** | Canary deployment splitting |
| **ServerAuthorization** | Service authorization |

## Traffic Management

### Canary Deployment

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
spec:
  http:
    - route:
        - destination:
            host: my-service
            subset: stable
          weight: 90
        - destination:
            host: my-service
            subset: canary
          weight: 10
```

### Circuit Breaker

```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
spec:
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 30s
```

## Security

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
```

## Observability

- Access logs in JSON format
- Distributed tracing (Jaeger/Zipkin)
- Prometheus metrics
- Grafana dashboards

## Dashboards

| Dashboard | Description |
|-----------|-------------|
| **istio-mesh-overview** | Global mesh health |
| **istio-service-detail** | Per-service metrics |
| **linkerd-overview** | Linkerd golden metrics |

## Contributing

1. Fork the repository
2. Test in non-production cluster
3. Submit a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
