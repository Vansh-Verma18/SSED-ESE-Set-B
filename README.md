# Online Food Ordering System — Kubernetes Deployment & Monitoring (SSED ESE Set B)

Complete implementation of **Question 1** (Docker containerization & Kubernetes deployment) and **Question 2** (Prometheus metrics, Grafana dashboarding & alerting) for the **Campus Eats Online Food Ordering System** on Minikube.

| Submission Field | Details |
|---|---|
| **Student Name** | Vansh Verma |
| **University Roll Number** | 2500291539012 |
| **Branch / Section** | AIML-C |
| **GitHub Fork Repository** | https://github.com/Vansh-Verma18/SSED-ESE-Set-B |
| **Submission Branch** | `my-labs` (`https://github.com/Vansh-Verma18/SSED-ESE-Set-B/tree/my-labs`) |
| **Pull Request URL** | https://github.com/atindeRR/SSED-ESE-Set-B/pull/68 |
| **Backend Docker Image** | `vanshverma531/food-ordering-backend:1.0.0` |
| **Frontend Docker Image** | `vanshverma531/food-ordering-frontend:1.0.0` |

---

## 1. Project Overview & Architecture

The application allows users to browse a food menu, place demo orders, and monitor API traffic, latency, errors, and Kubernetes Pod readiness in real time.

```text
Browser / Client
   │  HTTP (NodePort :30080 / port-forward :8081 / Ingress)
   ▼
[Frontend Pod: Angular 18 + Nginx 1.27]  (namespace: food-ordering)
   │  /api/* & /actuator/* reverse proxy -> http://backend:8080
   ▼
[Backend Service (ClusterIP :8080) -> Spring Boot 3.3.5 / Java 17]
   │  JDBC via Kubernetes DNS: mysql.food-ordering.svc.cluster.local:3306
   ▼
[MySQL Service (ClusterIP :3306) -> MySQL 8.0] ──► [PVC: mysql-pvc (1Gi RWO)]

Monitoring Stack (namespace: monitoring)
   ├── [Prometheus v2.55.1]  ──scrapes──► backend.food-ordering.svc.cluster.local:8080/actuator/prometheus
   │                         ──scrapes──► kube-state-metrics.monitoring.svc.cluster.local:8080/metrics
   └── [Grafana 11.3.1]      ──queries──► http://prometheus.monitoring.svc.cluster.local:9090
                             └──evaluates──► High p95 HTTP Response Latency Alert (> 1s for 2m)
```

---

## 2. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Angular 18 (`@angular-devkit/build-angular:application`), Nginx 1.27 (`nginx:1.27-alpine`) |
| Backend | Java 17, Spring Boot 3.3.5, Spring Web, Spring Boot Actuator, Micrometer Prometheus Registry, Spring JDBC |
| Database | MySQL 8.0 (`mysql:8.0`) with PersistentVolumeClaim (`standard` StorageClass) |
| Containerization | Docker multi-stage builds (`maven:3.9.9-eclipse-temurin-17-alpine`, `node:20-alpine`) |
| Orchestration | Kubernetes v1.37.0 (Minikube Docker driver) |
| Monitoring & Alerting | Prometheus `v2.55.1`, `kube-state-metrics:v2.13.0`, Grafana `11.3.1` |

---

## 3. Docker Hub Images & Build Commands

### Published Docker Hub Images
- **Backend**: `vanshverma531/food-ordering-backend:1.0.0` (and `:latest`) — `373MB`
  - Registry: https://hub.docker.com/r/vanshverma531/food-ordering-backend
- **Frontend**: `vanshverma531/food-ordering-frontend:1.0.0` (and `:latest`) — `73.9MB`
  - Registry: https://hub.docker.com/r/vanshverma531/food-ordering-frontend

### Multi-Stage Docker Build & Push Commands
```powershell
# Build backend image (Maven builder -> Eclipse Temurin 17 JRE Alpine non-root runtime)
docker build -t vanshverma531/food-ordering-backend:1.0.0 -t vanshverma531/food-ordering-backend:latest ./backend

# Build frontend image (Node 20 Alpine builder -> Nginx 1.27 Alpine runtime)
docker build -t vanshverma531/food-ordering-frontend:1.0.0 -t vanshverma531/food-ordering-frontend:latest ./frontend

# Push to Docker Hub (using authenticated Docker session)
docker push vanshverma531/food-ordering-backend:1.0.0
docker push vanshverma531/food-ordering-backend:latest
docker push vanshverma531/food-ordering-frontend:1.0.0
docker push vanshverma531/food-ordering-frontend:latest
```

---

## 4. Kubernetes Deployment Instructions (Q1)

### Manifests (`k8s/`)
- `k8s/00-namespace.yaml`: `food-ordering` Namespace
- `k8s/01-configmap.yaml`: `food-ordering-config` (`MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE`, `SERVER_PORT`, `SPRING_DATASOURCE_URL`)
- `k8s/02-secret.yaml`: `food-ordering-secret` (demo MySQL credentials)
- `k8s/03-database-pvc.yaml`: `mysql-pvc` (`1Gi`, `ReadWriteOnce`)
- `k8s/04-database.yaml`: `mysql` Deployment + `mysql` ClusterIP Service (`3306`)
- `k8s/05-backend.yaml`: `backend` Deployment (CPU/memory requests & limits, `/health` liveness & readiness probes) + `backend` ClusterIP Service (`8080`)
- `k8s/06-frontend.yaml`: `frontend` Deployment (CPU/memory requests & limits) + `frontend` NodePort Service (`80:30080`)
- `k8s/07-ingress.yaml`: `food-ordering-ingress` (host `food-ordering.local`)

### Deploy Commands
```powershell
minikube start

# Optional if Docker Hub anonymous rate limit (429) occurs inside Minikube:
minikube image load vanshverma531/food-ordering-frontend:1.0.0
minikube image load vanshverma531/food-ordering-backend:1.0.0
minikube image load mysql:8.0

kubectl apply -f k8s/00-namespace.yaml `
  -f k8s/01-configmap.yaml `
  -f k8s/02-secret.yaml `
  -f k8s/03-database-pvc.yaml `
  -f k8s/04-database.yaml `
  -f k8s/05-backend.yaml `
  -f k8s/06-frontend.yaml `
  -f k8s/07-ingress.yaml

kubectl port-forward -n food-ordering svc/frontend 8081:80 --address 127.0.0.1
```

### Application URL & API Endpoints
- **Frontend UI**: `http://127.0.0.1:8081` (or NodePort `30080` via `minikube service frontend -n food-ordering`)
- **GET `/api/menu`**: Returns menu items (`Margherita Pizza`, `Veg Burger`, `Pasta Alfredo`); supports optional `?delayMs=<ms>` for controlled latency testing.
- **POST `/api/orders`**: Accepts demo order JSON and returns `{"message":"Demo order received","orderId":"FOOD-...","items":[...]}`.
- **GET `/health`**: Backend liveness & readiness probe endpoint (`{"status":"ok"}`).
- **GET `/actuator/health`**: Spring Boot Actuator health (`{"status":"UP","groups":["liveness","readiness"]}`).
- **GET `/actuator/prometheus`**: Micrometer Prometheus metrics endpoint (with `http_server_requests_seconds_bucket` enabled via `management.metrics.distribution.percentiles-histogram.http.server.requests=true`).

---

## 5. Prometheus & Grafana Monitoring Setup (Q2)

### Deploy Monitoring Stack
```powershell
minikube image load prom/prometheus:v2.55.1
minikube image load grafana/grafana:11.3.1
minikube image load registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.13.0

kubectl apply -f monitoring/namespace.yaml
kubectl create configmap prometheus-config --from-file=prometheus.yml=prometheus/prometheus.yml -n monitoring --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap grafana-dashboards --from-file=food-ordering-performance.json=monitoring/grafana/dashboards/food-ordering-performance.json -n monitoring --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap grafana-alerting --from-file=latency-alert.yaml=monitoring/grafana/alerts/latency-alert.yaml -n monitoring --dry-run=client -o yaml | kubectl apply -f -

kubectl apply -f monitoring/prometheus/kube-state-metrics.yaml `
  -f monitoring/prometheus/prometheus.yaml `
  -f monitoring/grafana/grafana.yaml

kubectl port-forward -n monitoring svc/prometheus 9090:9090 --address 127.0.0.1
kubectl port-forward -n monitoring svc/grafana 3000:3000 --address 127.0.0.1
```

### Monitoring URLs
- **Prometheus UI**: `http://127.0.0.1:9090` (NodePort `30090`)
- **Prometheus Targets**: `http://127.0.0.1:9090/targets`
  - `food-ordering-spring`: `http://backend.food-ordering.svc.cluster.local:8080/actuator/prometheus` (`UP`)
  - `kube-state-metrics`: `http://kube-state-metrics.monitoring.svc.cluster.local:8080/metrics` (`UP`)
- **Grafana UI**: `http://127.0.0.1:3000` (NodePort `30030`)
- **Grafana Dashboard**: `http://127.0.0.1:3000/d/food-ordering-perf/food-ordering-application-performance`

### PromQL Queries & Meanings

1. **HTTP Request Rate (req/s)**
   ```promql
   sum(rate(http_server_requests_seconds_count[5m]))
   ```
   Calculates the total per-second HTTP request rate across all endpoints and status codes over a 5-minute sliding window.

2. **95th Percentile HTTP Response Latency (seconds)**
   ```promql
   histogram_quantile(
     0.95,
     sum by (le) (
       rate(http_server_requests_seconds_bucket[5m])
     )
   )
   ```
   Aggregates request duration histogram buckets (`le`) over 5 minutes and computes the 95th percentile latency (95% of requests complete faster than this value).

3. **HTTP 5xx Response Rate (errors/sec)**
   ```promql
   sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) or vector(0)
   ```
   Measures the per-second rate of HTTP `5xx` server errors (`or vector(0)` prevents missing-series gaps when zero `5xx` responses have occurred).

4. **Backend Pod Readiness (via kube-state-metrics)**
   ```promql
   sum(kube_pod_status_ready{namespace="food-ordering", pod=~"backend-.*", condition="true"})
   ```
   Reports the number of Ready backend Pods in the `food-ordering` Namespace.

### Grafana Dashboard Details
- **Dashboard Title**: `Food Ordering Application Performance` (`uid: food-ordering-perf`)
- **Exported JSON**: [monitoring/grafana/dashboards/food-ordering-performance.json](monitoring/grafana/dashboards/food-ordering-performance.json)
- **Panels**:
  1. **HTTP Request Rate** (Time series, unit: `req/s`)
  2. **95th Percentile HTTP Response Latency** (Time series, unit: `s`, `1s` red threshold line)
  3. **HTTP 5xx Response Rate** (Time series, unit: `req/s`)
  4. **Backend Pod Readiness** (Stat panel, green when `>= 1`)

### Grafana Alert Configuration & Controlled Test
- **Provisioning File**: [monitoring/grafana/alerts/latency-alert.yaml](monitoring/grafana/alerts/latency-alert.yaml)
- **Rule Name**: `High p95 HTTP Response Latency` (Folder: `Food Ordering Alerts`, Group: `food-ordering-latency-alerts`)
- **Evaluation Interval**: `10s` | **Pending Period (`for`)**: `2m` (`120s`)
- **Expressions**:
  - `A`: `histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))`
  - `B`: `sum(rate(http_server_requests_seconds_count[5m]))`
  - `C`: Reduce `A` (`Last`, `Drop Non-numeric Values`)
  - `D`: Reduce `B` (`Last`, `Drop Non-numeric Values`)
  - `E` (Alert condition): `$C > 1 && $D > 0.05`
- **False-Alert Prevention**: Requiring `$D > 0.05` req/s ensures the alert only triggers when meaningful traffic is present, avoiding `NaN` or stale low-volume false positives during idle periods.
- **Controlled Latency Demonstration**: Sent `255` requests to `GET http://127.0.0.1:8081/api/menu?delayMs=1800` over 150 seconds; p95 latency rose to `2.12s` (`rate = 1.24 req/s`), and Grafana transitioned the rule to **`Firing`** after 2 consecutive minutes.

---

## 6. Verification Commands

```powershell
# Q1 Kubernetes verification
kubectl get pods -n food-ordering
kubectl get svc -n food-ordering
kubectl get deployments -n food-ordering
kubectl get pvc -n food-ordering
kubectl get configmaps -n food-ordering
kubectl get secrets -n food-ordering

# Q1 Application & MySQL connectivity checks
kubectl exec -n food-ordering deploy/mysql -- mysql -ufood -pchange-me -e "SHOW DATABASES; SELECT 1 AS mysql_ok;" food
Invoke-RestMethod http://127.0.0.1:8081/api/menu
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8081/api/orders -ContentType "application/json" -Body '{"items":[{"id":1,"name":"Margherita Pizza","price":249}]}'
Invoke-RestMethod http://127.0.0.1:8081/actuator/health

# Q2 Prometheus & Alerting verification
kubectl get pods,svc -n monitoring
(Invoke-RestMethod http://127.0.0.1:9090/api/v1/targets).data.activeTargets
Invoke-RestMethod "http://127.0.0.1:9090/api/v1/query?query=sum(rate(http_server_requests_seconds_count[5m]))"
Invoke-RestMethod "http://127.0.0.1:9090/api/v1/query?query=histogram_quantile(0.95,sum%20by%20(le)(rate(http_server_requests_seconds_bucket[5m])))"
```

---

## 7. Troubleshooting Notes

1. **Docker Hub `429 Too Many Requests` in Minikube**: Minikube pulls anonymously from Docker Hub and can hit rate limits. Resolved by pulling with an authenticated Docker Desktop session and loading images into Minikube using `minikube image load`.
2. **Missing `http_server_requests_seconds_bucket` Metrics**: Spring Boot 3 does not publish histogram buckets by default. Added `management.metrics.distribution.percentiles-histogram.http.server.requests=true` in `backend/src/main/resources/application.properties`.
3. **MySQL 8 Probe & JDBC Connectivity**: Updated `k8s/04-database.yaml` probes to pass `-uroot -p"$MYSQL_ROOT_PASSWORD"` to `mysqladmin ping` and added `?allowPublicKeyRetrieval=true&useSSL=false` to `SPRING_DATASOURCE_URL` in `k8s/01-configmap.yaml`.

---

## 8. Evidence, Screenshots & Completed Task Checklist

- **Evidence logs**: [evidence/q1-kubernetes-verification.txt](evidence/q1-kubernetes-verification.txt), [evidence/q2-prometheus-verification.txt](evidence/q2-prometheus-verification.txt), [evidence/q2-grafana-alert-verification.txt](evidence/q2-grafana-alert-verification.txt)
- **Screenshots (`screenshots/`)**:

| # | File | Verification Coverage |
|---|---|---|
| 1 | `screenshots/01-frontend-demo-order.png` | Campus Eats UI, `/api/menu`, and `POST /api/orders` demo order confirmation |
| 2 | `screenshots/02-dockerhub-backend.png` | Docker Hub repository `vanshverma531/food-ordering-backend` (`1.0.0`, `latest`) |
| 3 | `screenshots/03-dockerhub-frontend.png` | Docker Hub repository `vanshverma531/food-ordering-frontend` (`1.0.0`, `latest`) |
| 4 | `screenshots/04-prometheus-targets.png` | Prometheus Targets showing `food-ordering-spring` and `kube-state-metrics` as `UP` |
| 5 | `screenshots/05-prometheus-p95-latency.png` | PromQL Query 2 Graph (`histogram_quantile(0.95, ...)`) |
| 6 | `screenshots/06-prometheus-request-rate-graph.png` | PromQL Query 1 Graph (`sum(rate(http_server_requests_seconds_count[5m]))`) |
| 7 | `screenshots/07-prometheus-request-rate-table.png` | PromQL Query 1 Table (`0.431` req/s) |
| 8 | `screenshots/08-grafana-dashboard.jpg` | Grafana Dashboard **Food Ordering Application Performance** (all 4 live panels) |
| 9 | `screenshots/09-prometheus-p95-table.png` | PromQL Query 2 Table (`0.0158` s normal latency) |
| 10 | `screenshots/10-grafana-alert-rules-firing.png` | Grafana Alert Rules list showing `1 firing` (`10s` interval, `Provisioned`) |
| 11 | `screenshots/11-grafana-alert-detail-firing.png` | Alert Rule **High p95 HTTP Response Latency** `Firing` detail (`2.12s`, `1.24 req/s`) |
| 12 | `screenshots/12-prometheus-5xx-rate-table.png` | PromQL Query 3 Table (`HTTP 5xx rate = 0`) |
| 13 | `screenshots/13-actuator-prometheus-metrics.png` | Spring Boot `/actuator/prometheus` live Micrometer metrics endpoint |

### Completed Task Checklist
- [x] Forked starter repository, configured SSH, `origin`/`upstream`, and `my-labs` branch
- [x] Multi-stage Dockerfiles created for Angular frontend and Spring Boot backend
- [x] Images built, tagged (`1.0.0`, `latest`), pushed, and verified on Docker Hub
- [x] Kubernetes Namespace, ConfigMap, Secret, PVC, Deployments, Services, and Ingress created and applied
- [x] CPU/memory requests/limits, `/health` probes, DNS-based MySQL connectivity, and API endpoints tested
- [x] Spring Boot Actuator + Micrometer Prometheus histogram metrics verified at `/actuator/prometheus`
- [x] Prometheus and `kube-state-metrics` deployed and scraping `backend` (`UP`)
- [x] All 3 PromQL queries + Pod readiness query executed and documented
- [x] Grafana deployed, connected to Prometheus, and dashboard `Food Ordering Application Performance` created & exported
- [x] Grafana alert rule `High p95 HTTP Response Latency` (`> 1s` for `2m`, with minimum-traffic guard) provisioned and verified in `Firing` state
- [x] Complete documentation, evidence outputs, and screenshots committed
