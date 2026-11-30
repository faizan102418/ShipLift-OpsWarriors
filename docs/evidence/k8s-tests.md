# Kubernetes Deployment Verification Evidence (ShopLite)

## Test 1: Everything is up (9 Pods, Services, PVC, NetworkPolicies)
```bash
kubectl get pods,svc,pvc,networkpolicy -n shoplite
```
```text
NAME                             READY   STATUS    RESTARTS   AGE
pod/catalog-868f8b94f7-2bmjp     1/1     Running   0          13m
pod/catalog-868f8b94f7-trdxp     1/1     Running   0          13m
pod/frontend-778d94789c-576hp    1/1     Running   0          9m45s
pod/frontend-778d94789c-6smr7    1/1     Running   0          9m39s
pod/inventory-694bf86bbf-ljhnj   1/1     Running   0          13m
pod/inventory-694bf86bbf-p68b9   1/1     Running   0          13m
pod/orders-5cfc9bbf6f-b2qrv      1/1     Running   0          13m
pod/orders-5cfc9bbf6f-xjk6v      1/1     Running   0          13m
pod/postgres-0                   1/1     Running   0          40m

NAME                TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
service/catalog     ClusterIP   10.96.219.11    <none>        3000/TCP       13m
service/frontend    NodePort    10.96.245.89    <none>        80:30080/TCP   13m
service/inventory   ClusterIP   10.96.229.33    <none>        8081/TCP       13m
service/orders      ClusterIP   10.96.245.103   <none>        8082/TCP       13m
service/postgres    ClusterIP   10.96.56.79     <none>        5432/TCP       40m

NAME                                      STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
persistentvolumeclaim/pgdata-postgres-0   Bound    pvc-b1af587e-6a32-478d-9c7c-c5802e2243a5   1Gi        RWO            standard       40m

NAME                                                         POD-SELECTOR                        AGE
networkpolicy.networking.k8s.io/allow-backends-to-postgres   app=postgres                        6m15s
networkpolicy.networking.k8s.io/allow-frontend-ingress       app=frontend                        6m15s
networkpolicy.networking.k8s.io/allow-frontend-to-backends   app in (catalog,inventory,orders)   6m15s
networkpolicy.networking.k8s.io/allow-orders-to-backends     app in (catalog,inventory)          6m15s
networkpolicy.networking.k8s.io/default-deny-ingress         <none>                              6m15s
networkpolicy.networking.k8s.io/deny-postgres-egress         app=postgres                        6m15s
```

## Test 2: The app loads on the node port
```bash
curl -I http://$FRONTEND
```
```text
HTTP/1.1 200 OK
Server: nginx
Content-Type: text/html
Content-Length: 393
```

## Test 3: APIs work through the frontend
```bash
curl -s http://$FRONTEND/api/catalog/products
```
```json
[{"id":1,"name":"Keyboard","price":4500},{"id":2,"name":"Mouse","price":1800},{"id":3,"name":"Monitor","price":32000}]
```

## Test 4: An order works end to end
```bash
curl -s -X POST http://$FRONTEND/api/orders/orders -H 'Content-Type: application/json' -d '{"productId":1,"quantity":2}'
```
```json
{"id":1,"productId":1,"quantity":2,"total":9000.00,"createdAt":"2026-11-30T10:38:34.988362"}
```

## Test 5: Only the frontend is exposed
```bash
kubectl get svc -A | grep NodePort
```
```text
shoplite      frontend     NodePort    10.96.245.89    <none>        80:30080/TCP             18m
```

## Test 6: A stray Pod can't reach a backend
```bash
kubectl run tmp -n shoplite --rm -it --image=busybox:1.37 --restart=Never -- wget -T 3 -qO- http://catalog:3000/health
```
```text
wget: download timed out
pod "tmp" deleted from shoplite namespace
```

## Test 7: The frontend can reach a backend
```bash
kubectl exec -n shoplite deploy/frontend -- wget -qO- http://catalog:3000/health
```
```json
{"status":"ok"}
```

## Test 8: The frontend can't reach Postgres
```bash
kubectl exec -n shoplite deploy/frontend -- wget -T 3 -qO- http://postgres:5432
```
```text
wget: download timed out
command terminated with exit code 1
```

## Test 9: Postgres has no internet
```bash
kubectl exec -n shoplite postgres-0 -- wget -T 5 -qO- https://example.com
```
```text
wget: bad address 'example.com'
command terminated with exit code 1
```

## Test 10: Pods heal themselves
```bash
kubectl delete pod -n shoplite -l app=catalog
kubectl wait --for=condition=ready pod -l app=catalog -n shoplite --timeout=60s
curl -s http://$FRONTEND/api/catalog/products
```
```text
pod "catalog-868f8b94f7-2bmjp" deleted from shoplite namespace
pod "catalog-868f8b94f7-trdxp" deleted from shoplite namespace
pod/catalog-868f8b94f7-slgfd condition met
pod/catalog-868f8b94f7-xcv6g condition met
[{"id":1,"name":"Keyboard","price":4500},{"id":2,"name":"Mouse","price":1800},{"id":3,"name":"Monitor","price":32000}]
```

## Test 11: Data survives a Pod restart
```bash
kubectl delete pod -n shoplite postgres-0
kubectl wait --for=condition=ready pod/postgres-0 -n shoplite --timeout=60s
curl -s http://$FRONTEND/api/orders/orders
```
```text
pod "postgres-0" deleted from shoplite namespace
pod/postgres-0 condition met
[{"id":1,"productId":1,"quantity":2,"total":9000.00,"createdAt":"2026-11-30T10:38:34.988362"}]
```

## Test 12: Rollout and rollback
```bash
kubectl apply -f k8s/30-frontend.yaml
kubectl rollout status deployment/frontend -n shoplite
kubectl rollout undo deployment/frontend -n shoplite
kubectl rollout status deployment/frontend -n shoplite
```
```text
deployment "frontend" successfully rolled out
deployment.apps/frontend rolled back
deployment "frontend" successfully rolled out
