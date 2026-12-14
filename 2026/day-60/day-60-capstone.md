# Day 60 – Capstone: Deploy WordPress + MySQL on Kubernetes

## Project Overview

For the Day 60 capstone, I deployed a WordPress application backed by MySQL on a local **KIND** Kubernetes cluster. The application was deployed in the `capstone` namespace and brought together the Kubernetes concepts covered during Days 50–59: namespaces, Pods, Deployments, StatefulSets, Services, ConfigMaps, Secrets, persistent storage, resource requests and limits, health probes, Metrics Server, and Horizontal Pod Autoscaling (HPA).

I extended the base application with shared NFS storage for WordPress uploads. I also installed Headlamp with Helm and configured Kubernetes RBAC to practise dashboard access control.

**Project repository:** [kubernetes-wordpress-mysql-capstone](https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone)

**Detailed implementation guide:** [Day 60 Kubernetes Capstone – Complete Guide](https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone/blob/main/Day-60-Kubernetes-Capstone-Complete-Guide.md)

## Environment and Technology Stack

| Component | Implementation |
|---|---|
| Host environment | Windows 11 with Docker Desktop |
| Kubernetes distribution | KIND |
| Cluster name | `my-cluster` |
| Cluster nodes | `my-cluster-control-plane`, `my-cluster-worker` |
| Application namespace | `capstone` |
| Web application | WordPress (`wordpress:latest`) |
| Database | MySQL StatefulSet (`mysql:8.0` in the committed manifest) |
| Persistent database storage | 1 Gi PVC created through `volumeClaimTemplates` |
| Shared WordPress uploads | NFSv4.1 using NFS-Ganesha |
| Metrics | Metrics Server v0.8.0 |
| Autoscaling | HPA (`autoscaling/v2`) |
| Dashboard extension | Headlamp installed using Helm chart 0.46.0 |

> **Image note:** The committed StatefulSet manifest specifies `mysql:8.0`. The project guide separately records a later runtime observation of `mysql:8.4`. The manifest value and that runtime note are not identical, so check the live image with `kubectl get pod mysql-0 -n capstone -o jsonpath='{.spec.containers[0].image}'` when reproducing the lab.

## Architecture

The following diagram shows how the application resources are connected. The browser reaches WordPress through its NodePort Service (port `30080`); during the KIND lab, local browser access was also performed using `kubectl port-forward`.

```mermaid
flowchart TD
    B[Browser / local port-forward] --> S[NodePort Service: wordpress-service\nNodePort 30080]
    S --> D[WordPress Deployment]
    D --> WP1[WordPress Pod]
    D --> WP2[WordPress Pod]

    CM[ConfigMap: wordpress-config\nDB host and database name] --> WP1
    CM --> WP2
    SEC[Secret: mysql-secret\nDB credentials] --> WP1
    SEC --> WP2
    SEC --> MYSQL[MySQL StatefulSet]

    WP1 -->|MySQL TCP 3306| MS[Headless Service: mysql]
    WP2 -->|MySQL TCP 3306| MS
    MS --> DB[mysql-0]
    DB --> DBPVC[MySQL PVC\n1 Gi, ReadWriteOnce]

    WP1 --> UP[NFS PVC\nwordpress-nfs-pvc]
    WP2 --> UP
    UP --> NFS[NFS PV\nNFS-Ganesha server]

    MET[Metrics Server / Metrics API] --> HPA[wordpress-hpa]
    HPA --> D
```

### Application and storage flow

1. The WordPress NodePort Service selects Pods labelled `app: wordpress` and forwards traffic to port `80`.
2. The WordPress Deployment manages the application Pods. The HPA controls its desired replica count, with a minimum of two replicas.
3. `wordpress-config` provides the database host (`mysql-0.mysql.capstone.svc.cluster.local:3306`) and database name (`wordpress`).
4. The `mysql-secret` Secret provides database credentials to the WordPress containers and MySQL StatefulSet. The WordPress Deployment uses `secretKeyRef` for the database username and password.
5. The MySQL StatefulSet uses the headless Service `mysql`. This gives the database Pod a stable DNS identity: `mysql-0.mysql.capstone.svc.cluster.local`.
6. MySQL stores database files in its own 1 Gi persistent volume claim, mounted at `/var/lib/mysql`.
7. WordPress mounts the NFS-backed claim at `/var/www/html/wp-content/uploads`. Both WordPress replicas can access the shared uploads directory.
8. Metrics Server exposes CPU metrics through the Metrics API. The HPA uses CPU utilization to scale the WordPress Deployment.

## Implementation Details

### 1. Namespace

Created the `capstone` namespace and deployed the application resources into it. The namespace keeps the application resources grouped and separated from resources in other namespaces.

Manifest: [`manifests/namespaces.yml`](https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone/blob/main/manifests/namespaces.yml)

### 2. MySQL – Secret, Headless Service and StatefulSet

- Created a Kubernetes Secret named `mysql-secret` containing `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, and `MYSQL_PASSWORD`.
- Used `envFrom.secretRef` in the MySQL StatefulSet to load the Secret values into the container environment.
- Kept the Secret manifest out of Git using `.gitignore`; credentials are not published in the repository.
- Created a headless Service named `mysql` (`clusterIP: None`) on TCP port `3306`.
- Created a one-replica MySQL StatefulSet using the `mysql:8.0` image in the committed manifest.
- Used a `volumeClaimTemplates` entry to request `1Gi` of `ReadWriteOnce` storage, mounted at `/var/lib/mysql`.
- Configured resource requests of `250m` CPU and `512Mi` memory, with limits of `500m` CPU and `1Gi` memory.
- Added startup, liveness, and readiness probes. The readiness check runs an authenticated SQL query, rather than only checking whether the process exists.

Manifests: [`mysql-service.yml`](https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone/blob/main/manifests/mysql-service.yml) · [`mysql-statefulset.yml`](https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone/blob/main/manifests/mysql-statefulset.yml)

### 3. WordPress – ConfigMap and Deployment

- Created the `wordpress-config` ConfigMap with `WORDPRESS_DB_HOST` and `WORDPRESS_DB_NAME`.
- Created a WordPress Deployment using `wordpress:latest`.
- The committed Deployment manifest leaves the replica count to the HPA; the HPA enforces a minimum of two replicas.
- Used `envFrom.configMapRef` for non-sensitive database configuration and `secretKeyRef` for `WORDPRESS_DB_USER` and `WORDPRESS_DB_PASSWORD`.
- Configured requests of `100m` CPU and `128Mi` memory, with limits of `500m` CPU and `512Mi` memory for the WordPress container.
- Added a `wait-for-mysql` init container. It waits until MySQL accepts an authenticated query before the WordPress container proceeds.
- Added startup, liveness, and readiness HTTP probes against `/wp-login.php` on port `80`.
- Configured a rolling-update strategy with `maxUnavailable: 1` and `maxSurge: 1`.

Manifests: [`wordpress-configmap.yml`](https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone/blob/main/manifests/wordpress-configmap.yml) · [`wordpress-deployment.yml`](https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone/blob/main/manifests/wordpress-deployment.yml)

### 4. WordPress Service and Browser Access

Created a NodePort Service named `wordpress-service`:

| Setting | Value |
|---|---|
| Service type | `NodePort` |
| Service port | `80` |
| Target port | `80` |
| NodePort | `30080` |

Manifest: [`wordpress-service.yml`](https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone/blob/main/manifests/wordpress-service.yml)

For local access in the KIND environment, the service can be reached through port-forwarding:

```bash
kubectl port-forward svc/wordpress-service 8080:80 -n capstone
```

Then open `http://localhost:8080` in a browser. The NodePort is configured in the Service manifest; port-forwarding provides a direct local access path without relying on external NodePort routing through the KIND node container.

### 5. Self-Healing and Persistence

The project used Kubernetes controllers and persistent storage to avoid depending on an individual Pod's lifecycle:

- The WordPress Deployment maintains the desired application replica count and replaces a deleted WordPress Pod through its ReplicaSet.
- The MySQL StatefulSet recreates the `mysql-0` Pod with the same stable identity.
- MySQL data is stored on its persistent claim, not only in the container's writable layer. The database storage is mounted at `/var/lib/mysql`.
- The project records application data persistence as verified. WordPress upload persistence was also tested through the shared NFS mount: media uploaded through WordPress was visible to both WordPress Pods and on the NFS server.

This separates the two storage responsibilities: MySQL's PVC stores database files, while the NFS PVC stores the shared WordPress uploads directory. The NFS mount is not used for the MySQL database.

### 6. Shared NFS Storage – Project Extension

The original task required persistent storage. I extended it by configuring shared storage for WordPress uploads:

- Ran NFS-Ganesha v6.5 in a Docker container attached to the KIND Docker network.
- Used NFSv4.1 over TCP and a Docker named volume for the NFS data directory.
- Created a static NFS PersistentVolume named `wordpress-nfs-pv` with `ReadWriteMany` access and `Retain` reclaim policy.
- Created the `wordpress-nfs-pvc` claim and mounted it into WordPress at `/var/www/html/wp-content/uploads`.
- Verified that both WordPress replicas could see the same uploaded media.

The NFS server address `172.19.0.10` and related Docker network addresses are specific to this local lab; they should be checked before reusing the manifests in another environment.

Manifests and guide: [`nfs-pv.yml`](https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone/blob/main/manifests/nfs-pv.yml) · [`nfs-pvc.yml`](https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone/blob/main/manifests/nfs-pvc.yml) · [NFS setup documentation](https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone/blob/main/docs/local-nfs-server-docker-kind.md)

### 7. Metrics Server and HPA

Installed Metrics Server v0.8.0 and verified that the Metrics API was available. Used `kubectl top nodes` and `kubectl top pods -n capstone` to inspect CPU and memory usage.

Configured `wordpress-hpa` with `autoscaling/v2` to target the WordPress Deployment:

| HPA setting | Actual project configuration |
|---|---|
| Metric | Average CPU utilization |
| CPU target | `50%` |
| Minimum replicas | `2` |
| Maximum replicas | `5` |
| Scale-up policy | Up to 2 Pods per 15 seconds; no stabilization delay |
| Scale-down policy | 300-second stabilization window; up to 1 Pod per 30 seconds |

During the CPU load test, the WordPress Deployment scaled from **2 → 3 → 5 Pods**. After the load was stopped and CPU usage returned to normal, it scaled down from **5 → 4 → 3 → 2 Pods**.

> **Difference from the trainer's requested values:** The task asked for `minReplicas: 2` and `maxReplicas: 10`. The completed and tested project uses `minReplicas: 2` and `maxReplicas: 5`. This document reports the actual tested configuration rather than changing the result to match the requested maximum.

The KIND-specific Metrics Server manifest includes `--kubelet-insecure-tls` as a local lab workaround. This should not be treated as a production security recommendation; production clusters should use properly configured and trusted kubelet certificates.

Manifest and guide: [`wordpress-hpa.yml`](https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone/blob/main/manifests/wordpress-hpa.yml) · [Metrics Server and HPA documentation](https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone/blob/main/docs/metrics-server-hpa.md)

## Results and Verification

| Area | Result recorded in the project |
|---|---|
| Namespace | `capstone` namespace used for application resources |
| MySQL | StatefulSet and headless Service deployed; database uses a 1 Gi persistent claim |
| WordPress | Deployment and NodePort Service deployed; application configured to use MySQL |
| Database readiness | MySQL readiness probe and WordPress init container use authenticated SQL checks |
| Health checks | Startup, liveness, and readiness probes configured for MySQL and WordPress |
| Self-healing | Deployment and StatefulSet controllers manage replacement Pods |
| Persistence | Database storage uses a PVC; application data persistence is recorded as verified |
| Shared uploads | NFS-backed RWX storage verified from both WordPress Pods |
| Metrics | Metrics Server v0.8.0 and Metrics API verified; `kubectl top` used |
| Autoscaling | HPA scale-out 2 → 3 → 5 and scale-in 5 → 4 → 3 → 2 verified |
| Dashboard/RBAC extension | Headlamp installed with Helm; viewer and administrator access tested using RBAC checks |

Useful verification commands from the lab:

```bash
kubectl get all -n capstone
kubectl get pods -n capstone -o wide
kubectl get pvc -n capstone
kubectl get pv
kubectl get statefulset,deployments,services -n capstone
kubectl get hpa -n capstone
kubectl top pods -n capstone
kubectl describe hpa wordpress-hpa -n capstone
```

## Concepts Mapped to Learning Days

| Kubernetes concept | How it was used in this project | Learning day |
|---|---|---|
| Namespace | Isolated the application resources in `capstone` | Day 52 |
| Deployment and ReplicaSet | Managed WordPress application replicas and self-healing | Day 52 |
| Service | Exposed WordPress and provided a stable endpoint for MySQL | Day 53 |
| NodePort | Exposed WordPress on node port `30080` | Day 53 |
| Headless Service | Provided stable DNS for the MySQL StatefulSet Pod | Days 53 and 56 |
| CoreDNS / service discovery | Resolved the MySQL StatefulSet DNS name from WordPress | Day 53 |
| ConfigMap | Stored non-sensitive WordPress database settings | Day 54 |
| Secret | Supplied MySQL and WordPress database credentials | Day 54 |
| PV and PVC | Provided persistent storage for MySQL and shared uploads | Day 55 |
| StorageClass / dynamic provisioning | Used the cluster's `standard` StorageClass for the MySQL claim | Day 55 |
| NFS and RWX storage | Shared WordPress uploads across replicas (project extension) | Day 55 concepts applied |
| StatefulSet | Managed MySQL with stable Pod identity and storage association | Day 56 |
| Resource requests and limits | Set CPU and memory requests/limits for workloads | Day 57 |
| Startup, liveness and readiness probes | Controlled startup, restart health and traffic readiness | Day 57 |
| Metrics Server | Supplied CPU and memory usage metrics | Day 58 |
| HPA | Automatically scaled WordPress according to CPU utilization | Day 58 |
| Helm | Installed Headlamp using a Helm chart | Day 59 |

## Helm and Dashboard Extension

I installed **Headlamp** using Helm chart version `0.46.0` in a separate `headlamp` namespace. I then configured separate ServiceAccounts for viewer and administrator access. The viewer used a read-only ClusterRole; the administrator used the `cluster-admin` ClusterRole for lab administration. I tested permissions with `kubectl auth can-i` and verified token identity with `kubectl auth whoami`.

The trainer's optional bonus specifically asks for a separate Bitnami WordPress Helm installation and comparison with the manual deployment. The committed project documentation confirms the Headlamp Helm installation, but does not provide evidence of that separate Bitnami WordPress comparison. Therefore, I have not marked the Bitnami comparison as completed here.

Details: [Headlamp and Kubernetes RBAC documentation](https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone/blob/main/docs/headlamp-kubernetes-rbac.md)

## Screenshots / Submission Evidence

The trainer requested screenshots of:

1. The running WordPress site.
2. The output of `kubectl get all -n capstone`.

The capstone repository currently contains architecture SVG diagrams under [`assets/diagrams/`](https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone/tree/main/assets/diagrams), but I did not find those two requested runtime screenshots in the repository when preparing this write-up. Add the screenshots from the completed lab to the trainer repository and link them here before submission. Suggested filenames:

```text
2026/day-60/assets/wordpress-site.png
2026/day-60/assets/kubectl-get-all-capstone.png
```

## Reflection

### What was the hardest part?

The most challenging part was making persistent storage work correctly with multiple WordPress replicas in a local KIND environment. A normal container filesystem is not shared between Pods, so one WordPress replica may not see uploads created through another. I implemented an NFS-Ganesha server and connected it to KIND using a static NFS PersistentVolume and a `ReadWriteMany` claim. I also had to account for the local filesystem and NFS permissions while testing the shared mount.

Another important troubleshooting point was application startup order. WordPress depends on MySQL being ready, so I added an init container that waits for an authenticated database query. This made the dependency explicit instead of relying only on Pod startup timing.

### What clicked during this project?

The relationship between StatefulSets, headless Services, stable DNS names, and persistent volume claims became much clearer. I also understood the difference between a Deployment for a stateless application and a StatefulSet for a database that needs stable identity and storage. The HPA exercise connected resource requests to CPU utilization and showed how Metrics Server data drives replica changes.

### What would I add for production?

- Use a managed, highly available database or a properly operated database cluster with tested backup and restore procedures.
- Store credentials in a suitable secrets-management system and enable encryption at rest for Kubernetes Secrets.
- Use immutable image tags or digests, image scanning, and a controlled update process instead of relying on `latest`.
- Add TLS, ingress or gateway routing, network policies, and stricter security contexts.
- Add persistent storage with a supported production storage backend, monitoring, alerting, and tested disaster recovery.
- Review RBAC permissions and avoid using `cluster-admin` except for tightly controlled administrative operations.
- Replace the KIND-only Metrics Server TLS workaround with properly trusted kubelet certificates.
- Load-test the application and size CPU/memory requests, limits, and HPA thresholds using observed workload data.

## Cleanup

After the project verification and documentation work, the local KIND cluster was deleted and the NFS server container and its Docker named volume were removed as part of lab cleanup. The runtime resources are therefore not expected to remain available after that cleanup. The manifests and documentation remain in the project repository so the environment can be recreated.

For a fresh run, inspect the cluster and storage configuration first, then apply the manifests in dependency order. Do not delete a namespace or a storage backend until any data that must be retained has been backed up.

## Final Outcome

The WordPress and MySQL application was deployed on KIND with persistent database storage, a shared NFS uploads directory, health probes, resource requests and limits, Metrics Server, and CPU-based HPA. The project demonstrated self-healing, persistent application data, shared uploads between WordPress replicas, and automatic scale-out and scale-in. Headlamp and RBAC were completed as additional Kubernetes administration exercises.

**Repository:** https://github.com/Aniruddhakharve/kubernetes-wordpress-mysql-capstone

**Trainer submission location:** `2026/day-60/day-60-capstone.md`
