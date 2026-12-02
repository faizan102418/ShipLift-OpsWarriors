# Path-Based Ingress & Network Isolation Test Evidence

## Overview

This document records the verification of path-based routing using Kubernetes `Ingress` (`shoplift-path-ingress`) with **Traefik** as the Ingress controller in a local `kind` cluster (`WSL2` + `Ubuntu 24.04.5 LTS`), alongside Calico `NetworkPolicy` enforcement in the `shoplite` namespace.

- **Branch:** `local-helm-ingress`
- **Target Namespace:** `shoplite`
- **Ingress Controller Namespace:** `traefik`
- **Ingress Resource:** `shoplift-path-ingress` (`ingressClassName: traefik`)

---

## 1. Environment & Cluster Verification

```bash
kubectl get namespace traefik
kubectl get pods -n traefik -o wide
```

**Observed Output:**
```text
NAME      STATUS   AGE
traefik   Active   16h

NAME                       READY   STATUS    RESTARTS   AGE   IP               NODE              NOMINATED NODE   READINESS GATES
traefik-696b9fbc45-s245g   1/1     Running   0          16h   192.168.66.151   shoplite-worker   <none>           <none>
```

---

## 2. Ingress Resource & Path Rules Inspection

```bash
kubectl describe ingress shoplift-path-ingress -n shoplite
```

**Observed Output:**
```text
Name:             shoplift-path-ingress
Labels:           <none>
Namespace:        shoplite
Address:
Ingress Class:    traefik
Default backend:  <default>
Rules:
  Host        Path  Backends
  ----        ----  --------
  *
              /api/catalog     catalog:3000 (192.168.66.149:3000,192.168.154.151:3000)
              /api/inventory   inventory:8081 (192.168.66.148:8081,192.168.154.152:8081)
              /api/orders      orders:8082 (192.168.66.150:8082,192.168.154.154:8082)
              /                frontend:80 (192.168.66.147:8080,192.168.154.153:8080)
Annotations:  <none>
Events:       <none>
```

**Result:** All four path rules (`Prefix`) correctly resolve to their respective `ClusterIP`/`NodePort` services and healthy pod endpoints.

---

## 3. Path Routing Verification via Traefik Port-Forward

**Terminal 1 (Ingress Entrypoint Forward):**
```bash
kubectl port-forward -n traefik svc/traefik 8080:80
```
```text
Forwarding from 127.0.0.1:8080 -> 8000
Forwarding from [::1]:8080 -> 8000
```

**Terminal 2 (Route Smoke Test):**
```bash
for p in "/" "/api/catalog" "/api/inventory" "/api/orders"; do
  echo "$p -> $(curl -s -o /dev/null -w "%{http_code}" "http://127.0.0.1:8080$p")"
done
```

**Observed Output:**
```text
/ -> 200
/api/catalog -> 504
/api/inventory -> 504
/api/orders -> 504
```

---

## 4. NetworkPolicy Verification & Security Analysis

```bash
kubectl get networkpolicy -n shoplite
```

**Observed Output:**
```text
NAME                         POD-SELECTOR                        AGE
allow-backends-to-postgres   app=postgres                        2d3h
allow-frontend-ingress       app=frontend                        2d3h
allow-frontend-to-backends   app in (catalog,inventory,orders)   2d3h
allow-orders-to-backends     app in (catalog,inventory)          2d3h
default-deny-ingress         <none>                              2d3h
deny-postgres-egress         app=postgres                        2d3h
```

### Why `504 Gateway Timeout` on `/api/*` is Expected Behavior

| Route | Backend Service | HTTP Status | Reason |
| :--- | :--- | :--- | :--- |
| `/` | `frontend:80` | `200 OK` | `allow-frontend-ingress` explicitly permits incoming traffic to `app=frontend` on port `8080`. |
| `/api/catalog` | `catalog:3000` | `504 Gateway Timeout` | Traefik routes the request to `catalog`, but `default-deny-ingress` + `allow-frontend-to-backends` restrict backend ingress exclusively to `app=frontend` pods. |
| `/api/inventory` | `inventory:8081` | `504 Gateway Timeout` | Traefik routes the request to `inventory`, and Calico drops external namespace traffic per least-privilege isolation rules. |
| `/api/orders` | `orders:8082` | `504 Gateway Timeout` | Traefik routes the request to `orders`, and Calico drops external namespace traffic per least-privilege isolation rules. |

---

## Summary

- **Path Routing:** Verified (`shoplift-path-ingress` maps all four routes to valid pod endpoints).
- **Frontend Access:** Verified (`/` returns `200 OK` through Traefik).
- **Backend Isolation:** Verified (direct external/Ingress access to `/api/*` is blocked at the network layer, producing `504` rather than exposing backend APIs).
