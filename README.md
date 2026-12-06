# ShipLift-OpsWarriors
Shipping and Lifting of the services via the containarization.


## Phase 2.1 — AWS ECR Setup

**AWS Region:** `ap-southeast-2` (Sydney)

### Private ECR Repositories

- `shoplite/frontend`
- `shoplite/catalog`
- `shoplite/inventory`
- `shoplite/orders`

### Repository Creation

```bash
for service in frontend catalog inventory orders; do
    aws ecr create-repository \
        --repository-name "shoplite/$service" \
        --image-tag-mutability IMMUTABLE \
        --image-scanning-configuration scanOnPush=true
done
```

### Repository Configuration

- Private repositories
- Immutable image tags
- Vulnerability scanning on push enabled
- AES256 encryption at rest
- Lifecycle policy retaining the latest 10 images per repository

### Lifecycle Policy

The reusable lifecycle policy is stored in `infra/ecr/lifecycle-policy.json`.

```bash
for service in frontend catalog inventory orders; do
    aws ecr put-lifecycle-policy \
        --repository-name "shoplite/$service" \
        --lifecycle-policy-text file://infra/ecr/lifecycle-policy.json
done
```

### Verification

```bash
aws ecr describe-repositories --region ap-southeast-2 --output table
```

AWS CLI authentication uses temporary credentials. No permanent AWS access keys are stored in the repository.


## What this project is

This is a group project for our own learning at *PSEB DevOps Cohort Batch 2*, so we'll do these tasks with the sole purpose of our own learning of DevOps engineering.

This project's code has been provided by [@haroonkhan9426](https://github.com/haroonkhan9426)

## Phase 2 — Production Deployment

### Live Application

https://shoplite-opswarriors.duckdns.org

### Architecture

- Frontend: React and Nginx
- Catalog: Node.js
- Inventory: Go
- Orders: Java
- Database: PostgreSQL 17
- Container registry: AWS ECR
- Production server: AWS EC2, Ubuntu 24.04 LTS
- Automation: GitHub Actions
- AWS authentication: GitHub OIDC and EC2 IAM role

### Deployment Workflow

1. Developers create feature branches and submit pull requests.
2. CI validates Dockerfiles, image sizes and shell scripts.
3. Merging into main triggers the production deployment.
4. GitHub Actions obtains temporary AWS credentials using OIDC.
5. Four application images are built and pushed to ECR.
6. Images are tagged with the short Git commit SHA.
7. Supported images are checked for critical vulnerabilities.
8. GitHub Actions connects to EC2 using restricted SSH.
9. Deployment files are transferred and verified.
10. All required images are pulled before containers are replaced.
11. PostgreSQL and its persistent volume are preserved.
12. Internal and public HTTP smoke tests verify the deployment.

### Manual Image Publishing

Authenticate to AWS using temporary credentials, then run:

    ./scripts/push.sh

### Manual Deployment

On the production server:

    sudo /opt/shoplite/deploy.sh <commit-sha>

### Rollback

Deploy a previously published release:

    sudo /opt/shoplite/deploy.sh <previous-commit-sha>

The deployment script also attempts automatic rollback if a new
release fails its deployment checks.

### HTTPS Configuration

- Host Nginx terminates TLS on port 443.
- Let's Encrypt provides the TLS certificate.
- Certbot manages certificate renewal.
- HTTP redirects to HTTPS.
- Docker frontend binds to 127.0.0.1:8080.
- Public CI/CD smoke tests use HTTPS.
- Certificates remain independent of application containers.

### Security Controls

- Private ECR repositories with immutable tags.
- Lifecycle policies retaining the latest 10 images.
- No permanent AWS access keys required by CI/CD.
- Repository-specific and main-branch-specific OIDC trust.
- Least-privilege IAM policies.
- Dedicated deployment user with restricted SSH commands.
- SSH password authentication and root login disabled.
- SSH host key verification.
- Root-owned deployment files and environment files.
- SHA256 verification of transferred deployment files.
- Backend services and PostgreSQL not publicly exposed.
- Separate frontend and internal backend Docker networks.
- Persistent PostgreSQL volume.

Changes to deploy.sh or db/init.sql require administrator approval
of their SHA256 checksums on the production server.

### Implementation Deviations and Limitations

- Sydney is used because the AWS account restricts Mumbai.
- m7i-flex.large is used due to Free Tier instance eligibility.
- A custom scoped ECR pull policy replaces the managed policy.
- Restricted sudo access replaces Docker group membership.
- SSH port 22 is public for GitHub-hosted runners.
- Inventory uses a scratch image unsupported by ECR Basic Scanning.
  Separate Go vulnerability scanning remains outstanding.
- Application-level authentication remains future work.
- Health endpoints provide basic liveness checks.
- A database backup exists, but full restoration is untested.
- GitHub Actions reports Node.js runtime deprecation warnings.

### Deployment Evidence

See [Phase 2 Acceptance Evidence](docs/evidence/phase2.md).

---

## Phase 3 — Kubernetes Deployment (`k8s/`) & Path-Based Ingress

### Architecture & Isolation

- **Namespace:** `shoplite`
- **Database:** PostgreSQL 17 `StatefulSet` (`postgres-0`) with a 1Gi `PersistentVolumeClaim` and `ClusterIP` Service (`postgres:5432`)
- **Backends:** `catalog` (Node.js, port `3000`), `inventory` (Go, port `8081`), and `orders` (Java 21, port `8082`) running 2 replicas each behind `ClusterIP` Services
- **Frontend:** React + Nginx (`2` replicas, non-root UID `100` on port `8080`) exposed externally via `NodePort` `30080` and Ingress `/`
- **Ingress Controller:** Traefik running in the `traefik` namespace (`IngressClass: traefik`)
- **Path-Based Routing (`shoplift-path-ingress`):**
  - `/` $\rightarrow$ `frontend:80`
  - `/api/catalog` $\rightarrow$ `catalog:3000`
  - `/api/inventory` $\rightarrow$ `inventory:8081`
  - `/api/orders` $\rightarrow$ `orders:8082`
- **Network Isolation:** Calico CNI with `default-deny-ingress`, strict service-to-service ingress rules (`allow-frontend-ingress`, `allow-frontend-to-backends`, `allow-orders-to-backends`, `allow-backends-to-postgres`), and full egress block on PostgreSQL (`deny-postgres-egress`)

### 1. Prepare Cluster (with Calico CNI)

```bash
kind create cluster --config shoplite-kind.yaml
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/calico.yaml
```

### 2. Create Namespace & Secrets

See [docs/secrets.example.yaml](docs/secrets.example.yaml) for the secret structure. Real credentials are created out-of-band and never committed to Git:

```bash
kubectl apply -f k8s/00-namespace.yaml

kubectl create secret generic shoplite-db \
  -n shoplite \
  --from-literal=POSTGRES_USER=shopuser \
  --from-literal=POSTGRES_PASSWORD='<YOUR_PASSWORD>' \
  --from-literal=POSTGRES_DB=shopdb \
  --from-literal=DB_USER=shopuser \
  --from-literal=DB_PASSWORD='<YOUR_PASSWORD>'
```

### 3. Deploy the Stack & Path-Based Ingress

```bash
kubectl apply -f k8s/
kubectl apply -f shoplift-ingress/values.yaml
kubectl get pods,ingress,services,deployments,networkpolicies -n shoplite -o wide
```

### 4. Access & Verify Path Routing Locally

Forward Traefik's HTTP entrypoint to local port `8080`:

```bash
kubectl port-forward -n traefik svc/traefik 8080:80
```

Test the configured Ingress routes:

```bash
for p in "/" "/api/catalog" "/api/inventory" "/api/orders"; do
  echo "$p -> $(curl -s -o /dev/null -w "%{http_code}" "http://127.0.0.1:8080$p")"
done
```

- `/` returns `200` (served by `frontend`, permitted by `allow-frontend-ingress`).
- `/api/catalog`, `/api/inventory`, and `/api/orders` return `504` (Gateway Timeout) when accessed directly via Traefik because `default-deny-ingress` isolates backend services so only `frontend` and `orders` pods can reach them internally.
- Open `http://localhost:8080` in your browser to use the storefront.

### 5. Tear Down

```bash
kubectl delete namespace shoplite
```

---

## Phase 3 (Part 2) — Load Balancing, Autoscaling & Nightly Backups

### 1. Set Up MetalLB, Traefik & Metrics Server

\`\`\`bash
minikube addons enable metallb -p shoplite
minikube addons enable metrics-server -p shoplite
kubectl apply -f k8s/metallb/metallb-config.yaml

helm repo add traefik "https://${T}/charts"
helm repo update
helm upgrade --install traefik traefik/traefik --namespace traefik --create-namespace
\`\`\`

### 2. Deploy Workloads, Ingress, HPAs & Backup CronJob

\`\`\`bash
kubectl apply -f k8s/
kubectl get pods,svc,ingress,hpa,cronjob,pvc -n shoplite
\`\`\`

### Why PostgreSQL Has No HorizontalPodAutoscaler
Stateless services (\`frontend\`, \`catalog\`, \`inventory\`, \`orders\`) scale horizontally because any replica can handle requests independently. PostgreSQL uses a single \`ReadWriteOnce\` volume (\`pgdata-postgres-0\`); adding extra Pods to a standalone database causes volume attachment conflicts and data corruption without dedicated primary-replica streaming replication and connection pooling.

### 3. Run the Load Test

\`\`\`bash
kubectl scale deployment loadgen -n shoplite --replicas=2
kubectl get hpa -n shoplite -w
kubectl scale deployment loadgen -n shoplite --replicas=0
\`\`\`

### 4. Trigger & Restore a Backup

\`\`\`bash
# Trigger manual backup
kubectl create job --from=cronjob/db-backup db-backup-now -n shoplite
kubectl logs -n shoplite job/db-backup-now

# Restore newest backup into restore_check database
kubectl run db-restore-test -n shoplite -l app=db-backup --rm -i --restart=Never \\
  --image=postgres:17-alpine \\
  --overrides='{"spec":{"containers":[{"name":"restore","image":"postgres:17-alpine","command":["sh","-c","LATEST=\$(ls -1t /backups/shopdb-*.sql.gz | head -n1); PGPASSWORD=<YOUR_PASSWORD> psql -h postgres -U shopuser -d postgres -c \"DROP DATABASE IF EXISTS restore_check;\" -c \"CREATE DATABASE restore_check;\"; gunzip -c \"\$LATEST\" | PGPASSWORD=<YOUR_PASSWORD> psql -h postgres -U shopuser -d restore_check"],"volumeMounts":[{"name":"backups","mountPath":"/backups"}]}],"volumes":[{"name":"backups","persistentVolumeClaim":{"claimName":"db-backups"}}]}}'
\`\`\`


### Kubernetes Evidence

- [Phase 3 Kubernetes Acceptance Evidence](docs/evidence/k8s-tests.md)
- [Path-Based Ingress & Network Isolation Test Evidence on Local machine](docs/evidence/local-ingress-routing-tests.md)
- [Phase 3 (Part 2) Acceptance Evidence](docs/evidence/part2-tests.md)
