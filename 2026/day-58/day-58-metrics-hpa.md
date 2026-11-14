# Day 58 - Metrics Server and Horizontal Pod Autoscaler (HPA)

## Overview

On Day 58 of the 90 Days of DevOps challenge, I installed Metrics Server in my KIND cluster and explored Kubernetes Horizontal Pod Autoscaling (HPA).

The practical exercises covered:

- Installing Metrics Server.
- Monitoring node and Pod resource consumption using `kubectl top`.
- Creating a PHP-Apache Deployment with CPU requests.
- Creating an HPA using the imperative approach.
- Generating CPU load and observing automatic Pod scaling.
- Configuring HPA declaratively using `autoscaling/v2`.
- Understanding scale-up and scale-down behavior.
- Cleaning up application resources while retaining Metrics Server.

## Environment

| Component | Details |
|---|---|
| Operating System | Windows 11 |
| Kubernetes Distribution | KIND |
| Cluster | devops-cluster |
| Kubernetes Version | v1.37.0 |
| Container Runtime | Docker Desktop / containerd |
| Terminal | Git Bash |
| Editor | Visual Studio Code |

---

## Task 1 - Install Metrics Server

### Objective

Install Metrics Server so Kubernetes can collect resource usage metrics from cluster nodes and Pods.

Metrics Server collects CPU and memory metrics from kubelets and exposes them through the Kubernetes Metrics API.

HPA uses these metrics to make autoscaling decisions.

### Step 1: Check whether Metrics Server is installed

```bash
kubectl get pods -n kube-system | grep metrics-server
```

Check its Deployment:

```bash
kubectl get deployment metrics-server -n kube-system
```

Initially, Metrics Server was not installed in the KIND cluster.

### Step 2: Download the official manifest

```bash
curl -LO https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

For the local KIND environment, I added the following argument to the Metrics Server container:

```yaml
- --kubelet-insecure-tls
```

This was required as a local lab workaround for kubelet TLS certificate verification.

This option should not be used in production environments.

### Step 3: Apply the manifest

```bash
kubectl apply -f components.yaml
```

Verify the Deployment:

```bash
kubectl get deployment metrics-server -n kube-system
```

Verify the Pod:

```bash
kubectl get pods -n kube-system | grep metrics-server
```

### Observed Output

```text
NAME             READY   UP-TO-DATE   AVAILABLE
metrics-server   1/1     1            1
```

The Metrics Server Pod successfully reached the Running state:

```text
metrics-server-69947f8f47-cbt4p   1/1   Running   0
```

### Screenshot

![Metrics Server Installed](screenshots/01-metrics-server-installed.png)

---

## Task 2 - Explore kubectl top

### Objective

Explore actual CPU and memory consumption of Kubernetes nodes and Pods.

### Step 1: Check node resource usage

```bash
kubectl top nodes
```

### Observed Output

```text
NAME                           CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
devops-cluster-control-plane   321m         2%       699Mi           8%
devops-cluster-worker          74m          0%       217Mi           2%
```

These were the initial resource usage readings after installing Metrics Server.

### Step 2: Check Pod resource usage

```bash
kubectl top pods -A
```

This displayed CPU and memory consumption for Pods across all namespaces.

### Step 3: Sort Pods by CPU usage

```bash
kubectl top pods -A --sort-by=cpu
```

### Observed Output

The Kubernetes API Server was using the most CPU.

```text
kube-apiserver-devops-cluster-control-plane   85m   241Mi
etcd-devops-cluster-control-plane             51m   41Mi
kube-controller-manager                       41m   51Mi
kube-scheduler                                 15m   27Mi
metrics-server                                15m   21Mi
```

### Key Concepts

`kubectl top` displays actual resource consumption.

It is different from resource requests and limits:

| Resource Configuration | Meaning |
|---|---|
| Requests | Resources Kubernetes uses when scheduling Pods |
| Limits | Maximum CPU and memory resources a container can consume |
| kubectl top | Actual observed CPU and memory consumption |

Metrics Server periodically collects metrics from kubelets. The challenge uses approximately 15-second metric resolution.

### Screenshot

![kubectl top Metrics](screenshots/02-kubectl-top-metrics.png)

---

## Task 3 - Create a Deployment with CPU Requests

### Objective

Create a PHP-Apache Deployment with CPU requests so HPA can calculate CPU utilization.

### Manifest: php-apache-deployment.yml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
spec:
  replicas: 1
  selector:
    matchLabels:
      app: php-apache
  template:
    metadata:
      labels:
        app: php-apache
    spec:
      containers:
        - name: php-apache
          image: registry.k8s.io/hpa-example
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 200m
```

### Apply the Deployment

```bash
kubectl apply -f php-apache-deployment.yml
```

Verify:

```bash
kubectl get deployments
kubectl get pods -l app=php-apache
```

The PHP-Apache Pod successfully reached the Running state.

### Create a Service

```bash
kubectl expose deployment php-apache --port=80
```

Verify the Service:

```bash
kubectl get services php-apache
```

Verify its endpoints:

```bash
kubectl get endpoints php-apache
```

### Observed Output

```text
NAME         TYPE        CLUSTER-IP      PORT(S)
php-apache   ClusterIP   10.96.146.229  80/TCP
```

The Service endpoint was:

```text
10.244.1.3:80
```

### Check actual CPU usage

```bash
kubectl top pods -l app=php-apache
```

Observed:

```text
NAME                          CPU(cores)   MEMORY(bytes)
php-apache-55cd9796db-nzxgd   1m           8Mi
```

### Why are CPU requests important for HPA?

HPA calculates CPU utilization as a percentage of the CPU request.

For this Deployment:

- CPU request: 200m
- Target CPU utilization: 50%
- Target average CPU usage: 100m per Pod

Calculation:

```text
200m × 50% = 100m
```

Without CPU requests, HPA cannot calculate CPU utilization percentage for the container.

### Why create a Service?

A Service provides a stable network endpoint for accessing Pods.

Pod IP addresses can change when Pods are replaced. The Service provides a stable ClusterIP and forwards traffic to matching eligible Pod endpoints.

The Service selector matches Pods using their labels.

### Screenshot

![PHP Apache Deployment](screenshots/03-php-apache-deployment.png)

---

## Task 4 - Create HPA Using the Imperative Approach

### Objective

Create a Horizontal Pod Autoscaler using the `kubectl autoscale` command.

### Create the HPA

```bash
kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10
```

The command created an HPA for the PHP-Apache Deployment.

Note: Kubernetes displayed a deprecation warning for `--cpu-percent` and recommended the newer `--cpu` syntax. The command still worked successfully.

### HPA Configuration

| Option | Value | Meaning |
|---|---:|---|
| CPU target | 50% | Target average CPU utilization |
| Minimum replicas | 1 | Minimum number of Pods |
| Maximum replicas | 10 | Maximum number of Pods |

### Verify the HPA

```bash
kubectl get hpa
```

Inspect its configuration:

```bash
kubectl describe hpa php-apache
```

### Observed Output

```text
NAME         REFERENCE               TARGETS       MINPODS   MAXPODS   REPLICAS
php-apache   Deployment/php-apache   cpu: 0%/50%   1         10        1
```

The HPA description showed:

```text
Metrics:
  resource cpu on pods (as a percentage of request): 0% (1m) / 50%

Min replicas: 1
Max replicas: 10

Deployment pods: 1 current / 1 desired
```

The HPA conditions included:

```text
ScalingActive   True   ValidMetricFound
ScalingLimited  False  DesiredWithinRange
```

This confirmed that HPA successfully retrieved CPU metrics and calculated the desired replica count.

### Understanding CPU utilization

The Pod was using approximately 1m CPU, while its CPU request was 200m.

```text
CPU utilization = (1m / 200m) × 100
                = 0.5%
```

The HPA displayed the rounded utilization as 0%.

### Screenshot

![Imperative HPA](screenshots/04-hpa-created.png)

---

## Task 5 - Generate Load and Observe Autoscaling

### Objective

Generate continuous HTTP traffic and observe HPA automatically increasing the number of Pods.

### Step 1: Create a load generator

```bash
kubectl run load-generator --image=busybox:1.36 --restart=Never -- /bin/sh -c "while true; do wget -q -O- http://php-apache; done"
```

The BusyBox Pod continuously sent HTTP requests to the PHP-Apache Service.

Verify:

```bash
kubectl get pods
```

### Step 2: Watch HPA

```bash
kubectl get hpa php-apache --watch
```

### Step 3: Watch Deployment replicas

```bash
kubectl get deployment php-apache --watch
```

### Step 4: Watch application Pods

```bash
kubectl get pods -l app=php-apache -w
```

### Observed HPA Output

```text
NAME         REFERENCE               TARGETS        MINPODS   MAXPODS   REPLICAS
php-apache   Deployment/php-apache   cpu: 53%/50%   1         10        10
php-apache   Deployment/php-apache   cpu: 56%/50%   1         10        10
php-apache   Deployment/php-apache   cpu: 47%/50%   1         10        10
```

The Deployment reached:

```text
NAME         READY   UP-TO-DATE   AVAILABLE
php-apache   10/10   10           10
```

All ten PHP-Apache Pods reached the Running and Ready state.

### Autoscaling Result

The Deployment automatically scaled from one replica to ten replicas under load.

```text
Initial replicas: 1
Replicas under load: 10
Maximum configured replicas: 10
```

### Understanding the HPA Formula

HPA calculates the desired number of replicas using:

```text
desiredReplicas =
ceil(currentReplicas × (currentMetric / targetMetric))
```

For example:

```text
Current replicas = 1
Current CPU utilization = 150%
Target CPU utilization = 50%

Desired replicas = ceil(1 × 150 / 50)
                 = 3
```

This is the basic scaling calculation. Actual scaling is also affected by HPA policies, stabilization windows, minimum and maximum replica limits, and available resources.

### Step 5: Stop the load generator

```bash
kubectl delete pod load-generator
```

After stopping the load, the Deployment still had ten replicas temporarily.

This was expected because HPA uses a scale-down stabilization window to avoid unnecessary fluctuations.

### Screenshot

![HPA Scaling Under Load](screenshots/05-hpa-scaling-under-load.png)

---

## Task 6 - Create HPA Using YAML (Declarative Approach)

### Objective

Replace the imperative HPA with a declarative HPA manifest using the `autoscaling/v2` API.

The `autoscaling/v2` API supports multiple metrics and configurable scaling behavior.

### Delete the imperative HPA

```bash
kubectl delete hpa php-apache
```

### Manifest: php-apache-hpa.yml

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache

  minReplicas: 1
  maxReplicas: 10

  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50

  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
        - type: Percent
          value: 100
          periodSeconds: 15

    scaleDown:
      stabilizationWindowSeconds: 300
```

### Apply the HPA manifest

```bash
kubectl apply -f php-apache-hpa.yml
```

Verify:

```bash
kubectl get hpa
kubectl describe hpa php-apache
```

### Observed Output

```text
NAME         REFERENCE               TARGETS       MINPODS   MAXPODS   REPLICAS
php-apache   Deployment/php-apache   cpu: 0%/50%   1         10        1
```

The HPA description confirmed:

```text
Behavior:
  Scale Up:
    Stabilization Window: 0 seconds
    Select Policy: Max
    Policies:
      - Type: Percent  Value: 100  Period: 15 seconds

  Scale Down:
    Stabilization Window: 300 seconds
```

The HPA conditions confirmed:

```text
AbleToScale     True
ScalingActive   True
ScalingLimited  False

Deployment pods: 1 current / 1 desired
```

### Understanding the behavior section

The `behavior` section controls how quickly HPA scales a workload up or down.

**Scale-up**

```yaml
scaleUp:
  stabilizationWindowSeconds: 0
  policies:
    - type: Percent
      value: 100
      periodSeconds: 15
```

- No stabilization delay is applied to scale-up recommendations.
- The policy allows an increase of up to 100% of the current replica count during a 15-second policy period.
- Actual scaling still depends on HPA evaluation, available metrics, scheduling, and Pod startup.

**Scale-down**

```yaml
scaleDown:
  stabilizationWindowSeconds: 300
```

- Uses a five-minute stabilization window.
- HPA considers recent desired replica recommendations.
- It selects the highest recommendation within the stabilization window to avoid scaling down too quickly.

### autoscaling/v1 vs autoscaling/v2

| Feature | autoscaling/v1 | autoscaling/v2 |
|---|---|---|
| CPU utilization | Supported | Supported |
| Memory metrics | Not supported | Supported |
| Multiple metrics | Not supported | Supported |
| Custom scaling behavior | Not supported | Supported |
| Scale-up/down policies | Not configurable | Configurable |

### Screenshot

![Declarative HPA Configuration](screenshots/06-hpa-declarative-configuration.png)

---

## Task 7 - Cleanup

### Objective

Delete all application resources while keeping Metrics Server installed.

### Delete the HPA

```bash
kubectl delete hpa php-apache
```

### Delete the Service

```bash
kubectl delete service php-apache
```

### Delete the Deployment

```bash
kubectl delete deployment php-apache
```

The load-generator Pod had already been deleted during Task 5.

### Verify application cleanup

```bash
kubectl get pods
```

Observed:

```text
No resources found in default namespace.
```

### Verify Metrics Server remains installed

```bash
kubectl get pods -n kube-system | grep metrics-server
kubectl get deployment metrics-server -n kube-system
```

Observed:

```text
metrics-server-69947f8f47-cbt4p   1/1   Running   0
```

Deployment:

```text
NAME             READY   UP-TO-DATE   AVAILABLE
metrics-server   1/1     1            1
```

### Verify metrics collection

```bash
kubectl top nodes
```

Final observed output:

```text
NAME                           CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
devops-cluster-control-plane   146m         0%       725Mi           9%
devops-cluster-worker          29m          0%       343Mi           4%
```

Metrics Server remained operational after application cleanup.

### Screenshot

![Day 58 Cleanup](screenshots/07-day58-cleanup.png)

---

## Day 58 - What I Learned

Through these practical exercises, I learned:

1. How to install Metrics Server in a local KIND cluster.
2. How to monitor actual CPU and memory consumption using `kubectl top`.
3. The difference between resource requests, limits, and actual resource usage.
4. Why CPU requests are necessary for CPU-based HPA calculations.
5. How to create an HPA using the imperative `kubectl autoscale` command.
6. How to generate application load using a BusyBox Pod.
7. How Kubernetes automatically scales Deployment replicas based on CPU utilization.
8. How to configure HPA declaratively using `autoscaling/v2`.
9. How scale-up policies and scale-down stabilization windows control autoscaling behavior.
10. How to clean up application resources while retaining Metrics Server.

## Resources

- [Kubernetes Documentation - Metrics Server](https://github.com/kubernetes-sigs/metrics-server)
- [Kubernetes Documentation - Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [Kubernetes Documentation - HPA Behavior](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/#configurable-scaling-behavior)
- [Kubernetes Documentation - Resource Management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

---

**Challenge:** 90 Days of DevOps

**Day:** 58

**Topic:** Metrics Server and Horizontal Pod Autoscaler

**Status:** Completed