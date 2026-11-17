# Day 59 – Helm: Kubernetes Package Manager

## Overview

Helm is the package manager for Kubernetes. It helps us install, configure, upgrade, and manage Kubernetes applications using reusable packages called **Charts**.

Instead of manually maintaining multiple Kubernetes YAML manifests, Helm uses templates and configurable values to generate Kubernetes resources.

### Lab Environment

| Component | Version / Configuration |
|---|---|
| Operating System | Windows 11 |
| Terminal | Git Bash |
| Kubernetes | KIND |
| Kubernetes Version | v1.37.0 |
| Helm | v4.3.1 |
| Cluster Context | kind-devops-cluster |
| Namespace | default |
| Chart Repository | Bitnami |

---

## 1. Core Helm Concepts

Helm has three important concepts:

### 1.1 Chart

A Chart is a package containing Kubernetes resource templates, default configuration values, and metadata.

For example, a Bitnami NGINX chart contains templates required to deploy NGINX resources in Kubernetes.

### 1.2 Release

A Release is an installed instance of a Helm Chart.

The same chart can be installed multiple times using different release names and configurations.

Example:

```bash
helm install my-nginx bitnami/nginx
helm install custom-nginx bitnami/nginx
```

Both commands use the same chart but create two separate releases.

### 1.3 Repository

A Repository is a location that stores and distributes Helm Charts.

Example:

Bitnami provides a repository containing charts for applications such as NGINX.

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

### Understanding the relationship

```text
Helm Repository
      |
      v
   Helm Chart
      |
      v
 Helm Installation
      |
      v
    Release
      |
      v
Kubernetes Resources
```

---

## 2. Install and Verify Helm

Helm was installed on Windows using WinGet.

Verify the installation:

```bash
helm version
```

Check Helm configuration:

```bash
helm env
```

The installed version was:

```text
v4.3.1
```

The Kubernetes client version was v1.37.

The `helm env` command displays Helm-related environment settings, including configuration, cache, and data directories.

### Useful Commands

| Command | Purpose |
|---|---|
| `helm version` | Display Helm version |
| `helm env` | Display Helm environment |
| `helm list` | List installed releases |
| `helm repo list` | List configured repositories |
| `helm help` | Display Helm help |

**Screenshot:** `01-bitnami-nginx-installation.png`

---

## 3. Add a Repository and Search Charts

Add the Bitnami repository:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```

Update the repository index:

```bash
helm repo update
```

Search for NGINX:

```bash
helm search repo nginx
```

Search Bitnami charts:

```bash
helm search repo bitnami
```

The Bitnami search returned 144 charts.

### Important Difference

- `helm repo add` registers a chart repository.
- `helm repo update` refreshes the local repository index.
- `helm search repo` searches the charts available in configured repositories.

Updating a repository index does not automatically upgrade applications already installed in Kubernetes.

---

## 4. Install a Bitnami NGINX Chart

Install NGINX:

```bash
helm install my-nginx bitnami/nginx
```

Here:

| Part | Meaning |
|---|---|
| `helm install` | Installs a chart |
| `my-nginx` | Release name |
| `bitnami/nginx` | Repository alias and chart name |

The installation completed successfully.

Observed chart details:

| Property | Value |
|---|---|
| Release | my-nginx |
| Chart | nginx |
| Chart Version | 25.2.14 |
| Application Version | 1.31.8 |
| Revision | 1 |
| Status | deployed |

### Inspect Kubernetes Resources

```bash
kubectl get all
```

Inspect releases:

```bash
helm list
```

Inspect a particular release:

```bash
helm status my-nginx
```

Inspect generated Kubernetes manifests:

```bash
helm get manifest my-nginx
```

The installation created a Deployment, ReplicaSet, Pod, Service, and other chart-managed resources.

The initial NGINX Deployment had one replica, and its Pod reached Running status.

The Service type was LoadBalancer.

**Important KIND observation:** The LoadBalancer Service showed an external IP of `<pending>`. This is expected in a KIND cluster without a LoadBalancer implementation.

### Understanding Generated Manifests

Helm renders chart templates using configuration values and submits the resulting Kubernetes resources to the Kubernetes API server.

Helm also maintains release information and revision history.

**Security note:** Generated manifests may contain sensitive information. A Secret's Base64-encoded data is not encryption. Never publish private keys, passwords, or other secret values in screenshots or GitHub.

**Screenshots:**
- `02-nginx-kubernetes-resources.png`
- `03-helm-release-inspection.png`
- `04-helm-generated-manifests.png`

---

## 5. Customize Charts Using Values

Helm charts provide default values that can be overridden during installation.

Inspect the default Bitnami NGINX values:

```bash
helm show values bitnami/nginx
```

Some important default settings included:

- `replicaCount`
- `service.type`
- `resourcesPreset`
- `resources`

### 5.1 Customize Using --set

Install another release with three replicas and a NodePort Service:

```bash
helm install custom-nginx bitnami/nginx \
  --set replicaCount=3 \
  --set service.type=NodePort
```

Verify:

```bash
helm list
kubectl get deployments
kubectl get svc
kubectl get pods
```

Observed results:

| Property | Result |
|---|---|
| Release | custom-nginx |
| Replicas | 3 |
| Ready Replicas | 3 |
| Service Type | NodePort |
| Pod Status | Running |

The Service received NodePort assignments from Kubernetes.

### 5.2 Customize Using a Values File

For multiple configuration settings, using a YAML file is easier to maintain.

The file used in this lab is:

`custom-values.yml`

```yaml
# Number of NGINX replicas
replicaCount: 2

# Kubernetes Service configuration
service:
  type: NodePort

# Container resource requests and limits
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 250m
    memory: 256Mi
```

Install using the values file:

```bash
helm install nginx-from-file bitnami/nginx -f custom-values.yml
```

Inspect user-supplied values:

```bash
helm get values nginx-from-file
```

Verify Kubernetes resources:

```bash
kubectl get deployments
kubectl get svc
kubectl get pods
```

Observed results:

| Property | Result |
|---|---|
| Release | nginx-from-file |
| Replicas | 2 |
| Ready Replicas | 2 |
| Service Type | NodePort |
| CPU Request | 100m |
| Memory Request | 128Mi |
| CPU Limit | 250m |
| Memory Limit | 256Mi |

The deployment reached 2/2 Ready, and both Pods were Running.

The chart also warned that the `cloneStaticSiteFromGit.gitSync.resources` section was not configured. This was a separate chart component; the configured NGINX resource values were present in the release.

### --set vs -f

| Option | Purpose |
|---|---|
| `--set key=value` | Override individual values directly in a command |
| `-f values.yaml` | Supply configuration through a YAML file |

For larger configurations, a values file is generally easier to maintain and reuse.

**Screenshots:**
- `05-helm-customization-with-set.png`
- `06-helm-custom-values-file.png`
- `07-helm-values-verification.png`

---

## 6. Helm Upgrade and Rollback

Helm allows us to upgrade an existing release when application configuration changes.

### 6.1 Upgrade the Existing Release

Initially, `my-nginx` had one replica.

Upgrade it to five replicas:

```bash
helm upgrade my-nginx bitnami/nginx --set replicaCount=5
```

Verify:

```bash
kubectl get deployments
helm list
```

The upgrade succeeded.

Observed result:

| Property | Before | After |
|---|---:|---:|
| Replicas | 1 | 5 |
| Release Revision | 1 | 2 |
| Status | deployed | deployed |

### 6.2 Inspect Release History

```bash
helm history my-nginx
```

Helm showed:

| Revision | Operation | Status |
|---|---|---|
| 1 | Initial Installation | superseded |
| 2 | Upgrade | deployed |

### 6.3 Rollback to an Earlier Revision

Rollback the release to revision 1:

```bash
helm rollback my-nginx 1
```

Verify:

```bash
kubectl get deployments
helm history my-nginx
helm list
```

The Deployment returned to one replica.

Helm history showed:

| Revision | Operation | Status |
|---|---|---|
| 1 | Initial Installation | superseded |
| 2 | Upgrade | superseded |
| 3 | Rollback to revision 1 | deployed |

### Important Concept: Rollback Creates a New Revision

Rollback does not delete or overwrite the newer revision.

It creates a new revision using the configuration of the selected historical revision.

In this lab:

```text
Revision 1: Initial installation - 1 replica
       |
       v
Revision 2: Upgrade - 5 replicas
       |
       v
Revision 3: Rollback to revision 1 - 1 replica
```

This provides a history of changes to a Helm release.

**Screenshots:**
- `08-helm-upgrade-to-five.png`
- `09-helm-history-before-rollback.png`
- `10-helm-rollback-and-history.png`

---

## 7. Create a Custom Helm Chart

Helm can generate a starter chart structure using:

```bash
helm create my-app
```

The command created:

```text
my-app/
├── Chart.yaml
├── charts/
├── templates/
│   ├── _helpers.tpl
│   ├── deployment.yaml
│   ├── hpa.yaml
│   ├── httproute.yaml
│   ├── ingress.yaml
│   ├── NOTES.txt
│   ├── service.yaml
│   ├── serviceaccount.yaml
│   └── tests/
│       └── test-connection.yaml
└── values.yaml
```

### 7.1 Important Chart Files

| File | Purpose |
|---|---|
| `Chart.yaml` | Chart metadata and version |
| `values.yaml` | Default configurable values |
| `templates/` | Kubernetes resource templates |
| `templates/deployment.yaml` | Deployment template |
| `templates/service.yaml` | Service template |
| `_helpers.tpl` | Reusable template helpers |
| `charts/` | Chart dependencies |
| `NOTES.txt` | Instructions displayed after installation |

### 7.2 Chart.yaml

The generated Chart.yaml contained:

```yaml
apiVersion: v2
name: my-app
description: A Helm chart for Kubernetes
type: application
version: 0.1.0
appVersion: "1.16.0"
```

Important fields:

- `apiVersion`: Helm chart format version.
- `name`: Chart name.
- `type`: Chart type.
- `version`: Chart package version.
- `appVersion`: Application version represented by the chart.

### 7.3 Configure values.yaml

The generated chart initially had one replica.

The image configuration was:

```yaml
replicaCount: 1

image:
  repository: nginx
  pullPolicy: IfNotPresent
  tag: ""
```

I changed the values to:

```yaml
replicaCount: 3

image:
  repository: nginx
  pullPolicy: IfNotPresent
  tag: "1.25"
```

This configured the chart to deploy three replicas using the `nginx:1.25` image.

### 7.4 Understand Go Template Syntax

Helm uses Go templates to generate Kubernetes manifests.

Example:

```yaml
spec:
  replicas: {{ .Values.replicaCount }}
```

Helm reads `replicaCount` from values.yaml and inserts the configured value.

For example:

```yaml
replicaCount: 3
```

The generated Kubernetes manifest becomes:

```yaml
spec:
  replicas: 3
```

Another example:

```yaml
image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

With the configured values, Helm generates:

```yaml
image: "nginx:1.25"
```

Common template expressions:

| Expression | Meaning |
|---|---|
| `{{ .Values.replicaCount }}` | Reads a value from values.yaml |
| `{{ .Values.image.repository }}` | Reads image repository |
| `{{ .Chart.Name }}` | Returns chart name |
| `{{ .Release.Name }}` | Returns release name |

### 7.5 Validate the Chart

Run:

```bash
helm lint my-app
```

Result:

```text
1 chart(s) linted, 0 chart(s) failed
```

Helm displayed an informational recommendation that an icon be added to Chart.yaml. It was not a validation failure.

### 7.6 Render Templates Without Installing

Run:

```bash
helm template my-release ./my-app
```

This renders the Kubernetes YAML without creating resources in the cluster.

The generated Deployment contained:

```yaml
spec:
  replicas: 3
```

And:

```yaml
image: "nginx:1.25"
imagePullPolicy: IfNotPresent
```

The rendered Service type was ClusterIP.

### 7.7 Install the Custom Chart

Install:

```bash
helm install my-release ./my-app
```

Verify:

```bash
helm list
kubectl get deployments
kubectl get pods
kubectl get svc
```

Observed result:

| Property | Result |
|---|---|
| Release | my-release |
| Chart | my-app |
| Revision | 1 |
| Replicas | 3 |
| Ready Replicas | 3 |
| Image | nginx:1.25 |
| Service Type | ClusterIP |

All three Pods reached Running status.

### 7.8 Upgrade the Custom Chart

Upgrade the release to five replicas:

```bash
helm upgrade my-release ./my-app --set replicaCount=5
```

Verify:

```bash
helm list
kubectl get deployments
kubectl get pods
helm history my-release
```

Observed result:

| Property | Before | After |
|---|---:|---:|
| Replicas | 3 | 5 |
| Ready Replicas | 3 | 5 |
| Release Revision | 1 | 2 |

All five NGINX Pods reached Running status.

**Screenshots:**
- `11-helm-create-custom-chart.png`
- `12-helm-custom-values-edited.png`
- `13-custom-chart-install-three-replicas.png`
- `14-custom-chart-upgrade-five-replicas.png`

---

## 8. Cleanup

After completing the exercises, all four Helm releases were uninstalled.

Commands:

```bash
helm uninstall my-nginx
helm uninstall custom-nginx
helm uninstall nginx-from-file
helm uninstall my-release
```

Verify cleanup:

```bash
helm list
kubectl get deployments
kubectl get pods
kubectl get svc
```

Observed result:

- No Helm releases remained.
- No application Deployments remained.
- No application Pods remained.
- No application Services remained.
- The default Kubernetes Service remained.

The Bitnami repository and Metrics Server were not removed.

The working custom chart directory was used for the lab and cleaned up separately. The submission values file was retained in the repository.

**Screenshot:** `15-helm-cleanup.png`

---

## 9. Important Helm Commands – Quick Revision

| Command | Purpose |
|---|---|
| `helm version` | Check Helm version |
| `helm env` | Display Helm environment |
| `helm repo add` | Add a chart repository |
| `helm repo update` | Refresh repository index |
| `helm repo list` | List repositories |
| `helm search repo` | Search charts |
| `helm show values` | Inspect default chart values |
| `helm install` | Install a chart |
| `helm list` | List releases |
| `helm status` | Inspect a release |
| `helm get values` | View user-supplied values |
| `helm get manifest` | View generated manifests |
| `helm upgrade` | Upgrade an existing release |
| `helm history` | View release revisions |
| `helm rollback` | Restore a previous revision |
| `helm create` | Create a chart scaffold |
| `helm lint` | Validate a chart |
| `helm template` | Render templates locally |
| `helm uninstall` | Remove a release |

---

## 10. Common Confusions

### Chart vs Release

A Chart is the package. A Release is an installed instance of that package.

### Repository Update vs Release Upgrade

`helm repo update` refreshes the local chart repository index.

`helm upgrade` changes an installed release.

They perform different operations.

### helm template vs helm install

`helm template` renders Kubernetes YAML without installing it.

`helm install` installs the chart and creates Kubernetes resources.

### --set vs -f

`--set` passes individual configuration overrides through the command line.

`-f` supplies configuration through a YAML file.

### Upgrade vs Rollback

Upgrade applies new configuration and creates a new release revision.

Rollback restores an earlier configuration but also creates a new revision.

### Chart Name vs Release Name

In:

```bash
helm install my-nginx bitnami/nginx
```

`my-nginx` is the release name, while `bitnami/nginx` identifies the chart.

---

## 11. Interview Questions and Answers

### Q1. What is Helm in Kubernetes?

Helm is a package manager for Kubernetes. It uses reusable charts containing templates and values to install and manage Kubernetes applications.

### Q2. What is a Helm Chart?

A Helm Chart is a package containing Kubernetes resource templates, default values, and metadata required to deploy an application.

### Q3. What is a Helm Release?

A release is an installed instance of a Helm chart. The same chart can have multiple releases with different names and configurations.

### Q4. What is a Helm Repository?

A repository stores and distributes Helm charts. We can add repositories and search for available charts.

### Q5. What is values.yaml?

It is the configuration file containing default values used by chart templates. Users can override these values during installation or upgrade.

### Q6. What is the difference between --set and -f?

`--set` passes individual configuration values directly through the command line, whereas `-f` loads configuration from a YAML file.

### Q7. What does helm template do?

It renders chart templates into Kubernetes YAML without installing the chart or creating resources in the cluster.

### Q8. What does helm lint do?

It checks a chart for common structural and template-related problems before installation.

### Q9. What happens during helm upgrade?

Helm applies updated chart configuration to an existing release and records a new release revision.

### Q10. What happens during helm rollback?

Helm restores the configuration of a previous revision and creates a new revision. It does not overwrite the existing revision history.

### Q11. How can you check Helm release history?

Use:

```bash
helm history <release-name>
```

### Q12. How do you uninstall a Helm release?

Use:

```bash
helm uninstall <release-name>
```

---

## 12. How to Explain Helm in an Interview

"Helm is the package manager for Kubernetes. It simplifies application deployment by packaging Kubernetes manifests into reusable charts.

A chart contains templates, default values, and metadata. When we install a chart, Helm creates a release in the Kubernetes cluster.

We can customize deployments using values.yaml or the --set option. Helm also supports upgrades, rollback, and release history.

I practiced this by deploying the Bitnami NGINX chart, customizing replicas and Service types, performing an upgrade and rollback, and creating my own Helm chart using helm create."

---

## 13. Hands-on Learning Summary

During this lab, I completed the following:

- Installed and verified Helm v4.3.1.
- Configured the Bitnami chart repository.
- Searched for available charts.
- Installed the Bitnami NGINX chart.
- Inspected generated Kubernetes resources and release information.
- Customized releases using --set.
- Created and used a custom values YAML file.
- Configured CPU and memory requests and limits.
- Upgraded a release from one replica to five.
- Rolled back to an earlier revision.
- Created a custom Helm chart using helm create.
- Updated chart values to use nginx:1.25 and three replicas.
- Validated the chart using helm lint.
- Rendered manifests using helm template.
- Installed the custom chart and upgraded it from three to five replicas.
- Uninstalled all four releases and verified cleanup.

**Final result:** Successfully completed Day 59 – Helm: Kubernetes Package Manager.

---

## 14. Repository Structure

```text
2026/day-59/
├── README.md
├── day-59-helm.md
├── custom-values.yml
└── screenshots/
    ├── 01-bitnami-nginx-installation.png
    ├── 02-nginx-kubernetes-resources.png
    ├── 03-helm-release-inspection.png
    ├── 04-helm-generated-manifests.png
    ├── 05-helm-customization-with-set.png
    ├── 06-helm-custom-values-file.png
    ├── 07-helm-values-verification.png
    ├── 08-helm-upgrade-to-five.png
    ├── 09-helm-history-before-rollback.png
    ├── 10-helm-rollback-and-history.png
    ├── 11-helm-create-custom-chart.png
    ├── 12-helm-custom-values-edited.png
    ├── 13-custom-chart-install-three-replicas.png
    ├── 14-custom-chart-upgrade-five-replicas.png
    └── 15-helm-cleanup.png
```

---

**Day 59 Complete – Helm: Kubernetes Package Manager**

`#90DaysOfDevOps` `#DevOpsKaJosh` `#TrainWithShubham`