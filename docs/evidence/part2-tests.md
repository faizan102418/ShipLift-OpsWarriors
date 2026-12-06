# ShopLite Kubernetes Part 2 — Acceptance Evidence

## Test 1: Traefik has an external address
```bash
kubectl get svc -n traefik traefik
```
```text
NAME      TYPE           CLUSTER-IP     EXTERNAL-IP      PORT(S)                      AGE
traefik   LoadBalancer   10.100.5.249   192.168.58.200   80:30743/TCP,443:32492/TCP   17h
```

## Test 2: The app loads through the load balancer
```bash
curl -I -H 'Host: shoplite.test' http://$LB
```
```text
HTTP/1.1 200 OK
Accept-Ranges: bytes
Content-Length: 393
Content-Type: text/html
Etag: "6b07a2c3-189"
Server: nginx
```

## Test 3: Other host names are refused
```bash
curl -i http://$LB
```
```text
HTTP/1.1 404 Not Found
Content-Type: text/plain; charset=utf-8
X-Content-Type-Options: nosniff
Content-Length: 19

404 page not found
```

## Test 4: Nothing in ShopLite has a node port
```bash
kubectl get svc -n shoplite
```
```text
NAME        TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE
catalog     ClusterIP   10.104.48.108    <none>        3000/TCP   18h
frontend    ClusterIP   10.108.41.26     <none>        80/TCP     0s
inventory   ClusterIP   10.103.182.171   <none>        8081/TCP   18h
orders      ClusterIP   10.105.27.42     <none>        8082/TCP   18h
postgres    ClusterIP   10.105.70.56     <none>        5432/TCP   18h
```

## Test 5: Traffic is spread across frontend Pods
```bash
for i in $(seq 1 50); do
  curl -s -o /dev/null -H 'Host: shoplite.test' "http://$LB/api/catalog/products"
done
for pod in $(kubectl get pods -n shoplite -l app=frontend -o name); do
  echo "=== $pod ==="
  kubectl logs -n shoplite "$pod" | grep "/api/catalog/products" | wc -l
done
```
```text
=== pod/frontend-778d94789c-8mxfb ===
25
=== pod/frontend-778d94789c-gz5g4 ===
25
```

## Test 6: Metrics work
```bash
kubectl top pods -n shoplite
```
```text
NAME                         CPU(cores)   MEMORY(bytes)
catalog-75f7cb56c7-c4pvn     1m           39Mi
catalog-75f7cb56c7-kv4hq     1m           39Mi
frontend-778d94789c-8mxfb    1m           3Mi
frontend-778d94789c-gz5g4    1m           2Mi
inventory-746fff4bdf-5b7zw   1m           6Mi
inventory-746fff4bdf-mm2ff   1m           6Mi
orders-9d8776fb4-65c59       3m           131Mi
orders-9d8776fb4-7pclb       3m           136Mi
postgres-0                   5m           37Mi
```

## Test 7: Autoscalers are watching
```bash
kubectl get hpa -n shoplite
```
```text
NAME        REFERENCE              TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
catalog     Deployment/catalog     cpu: 1%/60%   2         5         2          68m
frontend    Deployment/frontend    cpu: 2%/60%   2         5         2          68m
inventory   Deployment/inventory   cpu: 2%/60%   2         5         2          68m
orders      Deployment/orders      cpu: 1%/60%   2         5         2          68m
```

## Test 8: Scale up under load
```bash
kubectl scale deployment loadgen -n shoplite --replicas=2
kubectl get hpa -n shoplite -w
```
```text
NAME        REFERENCE              TARGETS        MINPODS   MAXPODS   REPLICAS   AGE
catalog     Deployment/catalog     cpu: 110%/60%  2         5         5          3h4m
frontend    Deployment/frontend    cpu: 78%/60%   2         5         3          3h4m
inventory   Deployment/inventory   cpu: 2%/60%    2         5         2          3h3m
orders      Deployment/orders      cpu: 1%/60%    2         5         2          3h3m
```

## Test 9: Scale down after load stops
```bash
kubectl scale deployment loadgen -n shoplite --replicas=0
kubectl get hpa -n shoplite -w
```
```text
NAME        REFERENCE              TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
catalog     Deployment/catalog     cpu: 1%/60%   2         5         2          3h15m
frontend    Deployment/frontend    cpu: 2%/60%   2         5         2          3h15m
inventory   Deployment/inventory   cpu: 2%/60%   2         5         2          3h15m
orders      Deployment/orders      cpu: 0%/60%   2         5         2          3h20m
```

## Test 10: A backup runs
```bash
kubectl create job --from=cronjob/db-backup db-backup-now -n shoplite
kubectl wait --for=condition=complete job/db-backup-now -n shoplite --timeout=60s
kubectl logs -n shoplite job/db-backup-now
```
```text
Creating backup /backups/shopdb-2026-12-06-131103.sql.gz ...
Pruning backups older than newest 7...
total 28K
-rw-r--r--    1 root     root        1.1K Dec  6 11:10 shopdb-2026-12-06-111042.sql.gz
-rw-r--r--    1 root     root        1.1K Dec  6 11:10 shopdb-2026-12-06-111045.sql.gz
-rw-r--r--    1 root     root        1.1K Dec  6 11:10 shopdb-2026-12-06-111049.sql.gz
-rw-r--r--    1 root     root        1.1K Dec  6 11:10 shopdb-2026-12-06-111054.sql.gz
-rw-r--r--    1 root     root        1.1K Dec  6 11:11 shopdb-2026-12-06-111059.sql.gz
-rw-r--r--    1 root     root        1.1K Dec  6 11:11 shopdb-2026-12-06-111104.sql.gz
-rw-r--r--    1 root     root        1.1K Dec  6 13:11 shopdb-2026-12-06-131103.sql.gz
```

## Test 11: The backup restores
```bash
# Restore newest dump from db-backups PVC into restore_check and compare orders row counts
```
```text
Restoring /backups/shopdb-2026-12-06-144339.sql.gz
DROP DATABASE
CREATE DATABASE
shopdb orders count:
1
restore_check orders count:
1
```

## Test 12: Old backups are removed (retains newest 7)
```bash
for i in $(seq 1 8); do
  kubectl delete job "db-backup-run-$i" -n shoplite --ignore-not-found
  kubectl create job --from=cronjob/db-backup "db-backup-run-$i" -n shoplite
  kubectl wait --for=condition=complete "job/db-backup-run-$i" -n shoplite --timeout=60s
  sleep 1
done
kubectl logs -n shoplite job/db-backup-run-8
```
```text
Creating backup /backups/shopdb-2026-12-06-131146.sql.gz ...
Pruning backups older than newest 7...
total 28K
-rw-r--r--    1 root     root        1.1K Dec  6 13:11 shopdb-2026-12-06-131115.sql.gz
-rw-r--r--    1 root     root        1.1K Dec  6 13:11 shopdb-2026-12-06-131120.sql.gz
-rw-r--r--    1 root     root        1.1K Dec  6 13:11 shopdb-2026-12-06-131124.sql.gz
-rw-r--r--    1 root     root        1.1K Dec  6 13:11 shopdb-2026-12-06-131129.sql.gz
-rw-r--r--    1 root     root        1.1K Dec  6 13:11 shopdb-2026-12-06-131134.sql.gz
-rw-r--r--    1 root     root        1.1K Dec  6 13:11 shopdb-2026-12-06-131140.sql.gz
-rw-r--r--    1 root     root        1.1K Dec  6 13:11 shopdb-2026-12-06-131146.sql.gz
```
