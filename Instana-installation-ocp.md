# IBM Instana Observability Self-Hosted Custom Edition
## Installation Guide for Red Hat OpenShift Container Platform

## Overview

This guide covers the installation of IBM Instana Observability Self-Hosted Custom Edition on Red Hat OpenShift Container Platform (OCP) in an air-gapped environment.

**Important:** Review all requirements before beginning installation. For detailed deployment instructions, visit: https://www.ibm.com/docs/en/SSE1JP5/src/pages/setup_and_manage/deployment-instructions.html#deployment_instructions__self_hosted_deployment

## Prerequisites

### Cluster Requirements

- **Dedicated OpenShift cluster** - Install Custom Edition on a dedicated cluster separate from application workloads
- **Cluster-level admin access** - Required to create and manage shared cluster objects
- **Compatible versions** - Verify version compatibility at: https://www.ibm.com/docs/en/SSE1JP5/src/pages/releases/self-hosted-releases.html#k8s-compatibility-matrix

### Custom Edition Components

The Custom Edition includes:
- Instana Operator
- Instana Backend

For release information:
- Backend releases: https://www.ibm.com/docs/en/SSE1JP5/src/pages/releases/self-hosted-releases.html#backend-releases
- Custom Edition releases: https://www.ibm.com/docs/en/SSE1JP5/src/pages/releases/self-hosted-releases.html#kubernetes-custom-edition-releases

### Data Store Requirements

The Instana backend requires multiple data stores for metrics, traces, logs, and other data. You can deploy data stores using:
- Third-party operators in your cluster
- Docker-based data stores on a single host

Reference: https://www.ibm.com/docs/en/instana-observability?topic=edition-setting-up-data-stores

## Air-Gapped Installation

An air-gapped environment is a physically isolated network designed for enhanced security. This section covers installing Custom Edition in such environments.

### Required Credentials and Tools

**Credentials:**
- Instana sales key
- Instana download key (`$DOWNLOAD_KEY`)
- Internal container registry credentials (username and password)

**Required Tools:**
- `kubectl` - Configured for your cluster
- `helm` - Version 3.x
- `docker` or `podman` - For image handling
- `skopeo` - For copying images between registries

**Permissions:**
- Access to an internet-connected machine for downloading artifacts
- Cluster administrator permissions for deployment

### Platform-Specific Images

**Note:** Examples use Linux x86_64 images. For other platforms:
- Linux on IBM Z and LinuxONE: https://www.ibm.com/docs/en/SSE1JP5/src/pages/self_hosted/kubernetes_operator/datastores/z/deploying.html
- Linux on Power: https://www.ibm.com/docs/en/SSE1JP5/src/pages/self_hosted/kubernetes_operator/datastores/ppc/deploying.html

## Installation Procedure

### Step 1: Download Artifacts (Internet-Connected Machine)

#### 1.1 Install Required Tools

**Install Instana kubectl Plugin:**
```bash
wget https://artifact-public.instana.io/artifactory/rel-generic-instana-virtual/infrastructure/kubectl/instana-kubectl-plugin-linux_amd64-<version>.tar.gz \
  --user=_ --password=$DOWNLOAD_KEY
```
Reference: https://www.ibm.com/docs/en/SSE1JP5/src/pages/self_hosted/kubernetes_operator/installing/kubectl_plugin.html

**Install Helm:**
```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```

**Verify Installation:**
```bash
kubectl-instana -v
```

#### 1.2 Retrieve Image Lists

**List compatible Instana images:**
```bash
kubectl-instana versions list-images -d $DOWNLOAD_KEY
```

**For a specific Instana version:**
```bash
kubectl-instana versions list-images -i <instana-version> -d $DOWNLOAD_KEY
```

**Expected output:**
```
artifact-public.instana.io/backend/acceptor:3.xxx.xxx-0
...
artifact-public.instana.io/backend/config-templates:3.xxx.xxx-0
artifact-public.instana.io/infrastructure/instana-enterprise-operator:1.9.0
artifact-public.instana.io/infrastructure/instana-enterprise-operator-webhook:1.9.0
```

#### 1.3 Authenticate to Instana Registry

**Set download key:**
```bash
export DOWNLOAD_KEY="<download_key>"
```

**Login using Skopeo:**
```bash
skopeo login -u _ -p $DOWNLOAD_KEY artifact-public.instana.io
```

**Login using Docker/Podman:**
```bash
docker login -u _ -p $DOWNLOAD_KEY artifact-public.instana.io
# OR
podman login -u _ -p $DOWNLOAD_KEY artifact-public.instana.io
```

#### 1.4 Download Data Store Images

**Create download directory:**
```bash
mkdir -p /opt/DataStore
cd /opt/DataStore
```

**Check the available image tags:**
Example:
```bash
skopeo list-tags docker://artifact-public.instana.io/self-hosted-images/3rd-party/operator/strimzi
```
Note: Change the repository and component name accordingly.


**Strimzi (Kafka):**
```bash
skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/self-hosted-images/3rd-party/operator/strimzi:<version-tag> \
  docker-archive:strimzi.tar:artifact-public.instana.io/self-hosted-images/3rd-party/operator/strimzi:<version-tag>

skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/self-hosted-images/3rd-party/datastore/kafka:<version-tag> \
  docker-archive:kafka.tar:artifact-public.instana.io/self-hosted-images/3rd-party/datastore/kafka:<version-tag>
```

**Elasticsearch:**
```bash
skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/self-hosted-images/3rd-party/operator/elasticsearch:<version-tag> \
  docker-archive:elkoperator.tar:artifact-public.instana.io/self-hosted-images/3rd-party/operator/elasticsearch:<version-tag>

skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/self-hosted-images/3rd-party/datastore/elasticsearch:<version-tag> \
  docker-archive:elk.tar:artifact-public.instana.io/self-hosted-images/3rd-party/datastore/elasticsearch:<version-tag>
```

**CloudNativePG (Postgres):**
```bash
skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/self-hosted-images/3rd-party/operator/cloudnative-pg:<version-tag> \
  docker-archive:cnpgoperator.tar:artifact-public.instana.io/self-hosted-images/3rd-party/operator/cloudnative-pg:<version-tag>

skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/self-hosted-images/3rd-party/datastore/cnpg-containers:<version-tag> \
  docker-archive:cnpg.tar:artifact-public.instana.io/self-hosted-images/3rd-party/datastore/cnpg-containers:<version-tag>
```

**Cassandra:**
```bash
skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/self-hosted-images/3rd-party/operator/cass-operator:<version-tag> \
  docker-archive:cassoperator.tar:artifact-public.instana.io/self-hosted-images/3rd-party/operator/cass-operator:<version-tag>

skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/self-hosted-images/3rd-party/datastore/cassandra:<version-tag> \
  docker-archive:css.tar:artifact-public.instana.io/self-hosted-images/3rd-party/datastore/cassandra:<version-tag>

skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/self-hosted-images/3rd-party/datastore/system-logger:<version-tag> \
  docker-archive:sylogger.tar:artifact-public.instana.io/self-hosted-images/3rd-party/datastore/system-logger:<version-tag>

skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/self-hosted-images/3rd-party/datastore/k8ssandra-client:<version-tag> \
  docker-archive:cssclient.tar:artifact-public.instana.io/self-hosted-images/3rd-party/datastore/k8ssandra-client:<version-tag>
```

**ClickHouse:**
```bash
skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/clickhouse-operator:<version-tag> \
  docker-archive:clickhouseoper.tar:artifact-public.instana.io/clickhouse-operator:<version-tag>

skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/clickhouse:<version-tag> \
  docker-archive:clickhouse.tar:artifact-public.instana.io/clickhouse:<version-tag>
```

**cert-manager:**
```bash
skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/jetstack/cert-manager-controller:<version-tag> \
  docker-archive:certcontroll.tar:artifact-public.instana.io/jetstack/cert-manager-controller:<version-tag>

skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/jetstack/cert-manager-webhook:<version-tag> \
  docker-archive:certwebhook.tar:artifact-public.instana.io/jetstack/cert-manager-webhook:<version-tag>

skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/jetstack/cert-manager-cainjector:<version-tag> \
  docker-archive:certcainject.tar:artifact-public.instana.io/jetstack/cert-manager-cainjector:<version-tag>

skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/jetstack/cert-manager-acmesolver:<version-tag> \
  docker-archive:certacm.tar:artifact-public.instana.io/jetstack/cert-manager-acmesolver:<version-tag>

skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/jetstack/cert-manager-startupapicheck:<version-tag> \
  docker-archive:certstart.tar:artifact-public.instana.io/jetstack/cert-manager-startupapicheck:<version-tag>
```

**ZooKeeper:**
```bash
skopeo copy --dest-tls-verify=false \
  docker://lachlanevenson/k8s-kubectl:<version-tag> \
  docker-archive:k8s-kubect.tar:lachlanevenson/k8s-kubectl:<version-tag>

skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/self-hosted-images/3rd-party/zookeeper-operator:<version-tag> \
  docker-archive:zookeeper-operator.tar:artifact-public.instana.io/self-hosted-images/3rd-party/zookeeper-operator:<version-tag>

skopeo copy --dest-tls-verify=false \
  docker://artifact-public.instana.io/self-hosted-images/3rd-party/zookeeper:<version-tag> \
  docker-archive:zookeeper.tar:artifact-public.instana.io/self-hosted-images/3rd-party/zookeeper:<version-tag>
```

#### 1.5 Download Instana Backend and Operator Images

**Create backend directory:**
```bash
mkdir -p /opt/backend
cd /opt/backend
```

**Generate image list:**
```bash
kubectl-instana versions list-images -d $DOWNLOAD_KEY > images.txt
```

**Create download script:**
```bash
#!/bin/bash
# Generate download commands from images.txt

> mirror_commands.txt

while read IMAGE; do
  NAME=$(echo "$IMAGE" | cut -d'/' -f3 | cut -d':' -f1)
  echo "skopeo copy --dest-tls-verify=false docker://$IMAGE docker-archive:${NAME}.tar:$IMAGE" >> mirror_commands.txt
done < images.txt
```

**Verify and execute:**
```bash
cat mirror_commands.txt
chmod +x mirror_commands.txt
sh mirror_commands.txt
```

#### 1.6 Download Helm Charts

**Create Helm directory:**
```bash
mkdir -p /opt/Helm
cd /opt/Helm
```

**Add Instana Helm repository:**
```bash
helm repo add instana https://artifact-public.instana.io/artifactory/rel-helm-customer-virtual \
  --username=_ --password=$DOWNLOAD_KEY
helm repo update
```

**Download charts:**
```bash
helm pull instana/ibm-clickhouse-operator --version=<version>
helm pull instana/strimzi-kafka-operator --version=<version>
helm pull instana/eck-operator --version=<version>
helm pull instana/cloudnative-pg --version=<version>
helm pull instana/cass-operator --version=<version>
helm pull instana/cert-manager --version=<version>
```

#### 1.7 Transfer Artifacts

Transfer the following directories to your OpenShift registry server or bastion host:
- `helm` binary
- `kubectl-instana` plugin
- `/opt/DataStore`
- `/opt/backend`
- `/opt/Helm`

### Step 2: Prepare Registry/Bastion Server

#### 2.1 Install Tools

```bash
# Copy utilities to system path
cp helm /usr/local/bin/
cp kubectl-instana /usr/local/bin/
```

**Verify required tools are available:**
- `skopeo`
- `podman` or `docker`

#### 2.2 Authenticate to Internal Registry

```bash
skopeo login -u <user> -p <password> <internal-image-registry-FQDN>:<port>
# OR
podman login -u <user> -p <password> <internal-image-registry-FQDN>:<port>
# OR
docker login -u <user> -p <password> <internal-image-registry-FQDN>:<port>
```

#### 2.3 Mirror Data Store Images

**Navigate to DataStore directory:**
```bash
cd /opt/DataStore
```

**Mirror Strimzi:**
```bash
skopeo copy docker-archive:strimzi.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/strimzi/strimzi:<version-tag>
skopeo copy docker-archive:kafka.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/strimzi/kafka:<version-tag>
```

**Mirror Elasticsearch:**
```bash
skopeo copy docker-archive:elkoperator.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/elasticsearch-operator:<version-tag>
skopeo copy docker-archive:elk.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/elasticsearch:<version-tag>
```

**Mirror Postgres:**
```bash
skopeo copy docker-archive:cnpgoperator.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/cloudnative-pg-operator:<version-tag>
skopeo copy docker-archive:cnpg.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/cnpg-containers:<version-tag>
```

**Mirror Cassandra:**
```bash
skopeo copy docker-archive:cassoperator.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/cass-operator:<version-tag>
skopeo copy docker-archive:css.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/cassandra:<version-tag>
skopeo copy docker-archive:sylogger.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/system-logger:<version-tag>
skopeo copy docker-archive:cssclient.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/k8ssandra-client:<version-tag>
```

**Mirror ClickHouse:**
```bash
skopeo copy docker-archive:clickhouseoper.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/clickhouse-operator:<version-tag>
skopeo copy docker-archive:clickhouse.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/clickhouse:<version-tag>
```

**Mirror cert-manager:**
```bash
skopeo copy docker-archive:certcontroll.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/cert-manager-controller:<version-tag>
skopeo copy docker-archive:certwebhook.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/cert-manager-webhook:<version-tag>
skopeo copy docker-archive:certcainject.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/cert-manager-cainjector:<version-tag>
skopeo copy docker-archive:certacm.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/cert-manager-acmesolver:<version-tag>
skopeo copy docker-archive:certstart.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/cert-manager-startupapicheck:<version-tag>
```

**Mirror ZooKeeper:**
```bash
skopeo copy docker-archive:zookeeper-operator.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/zookeeper-operator:<version-tag>
skopeo copy docker-archive:zookeeper.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/zookeeper:<version-tag>
skopeo copy docker-archive:k8s-kubect.tar \
  docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/k8s-kubectl:<version-tag>
```

#### 2.4 Mirror Instana Backend and Operator Images

**Navigate to backend directory:**
```bash
cd /opt/backend
```

**Generate mirror script:**
```bash
#!/bin/bash
# Generate registry mirror commands from images.txt

> mirror_to_registry.txt

while read IMAGE; do
  NAME=$(echo "$IMAGE" | cut -d'/' -f3 | cut -d':' -f1)
  TAG=$(echo "$IMAGE" | cut -d':' -f2)
  echo "skopeo copy docker-archive:${NAME}.tar docker://bastion.ocp4.csm-spgi.acme.es:8443/instana/${NAME}:${TAG}" >> mirror_to_registry.txt
done < images.txt
```

**Update repository paths for specific images:**

Open `mirror_to_registry.txt` and modify the following entries:

**Before:**
```bash
skopeo copy docker-archive:k8s.tar docker://<internal-image-registry-FQDN>:<port>/instana/envoy:1.36.5_v0.22.0
skopeo copy docker-archive:gateway-controller.tar docker://<internal-image-registry-FQDN>:<port>/instana/gateway-controller:1.10.0
```

**After:**
```bash
skopeo copy docker-archive:k8s.tar docker://<internal-image-registry-FQDN>:<port>/self-hosted-images/k8s/envoy:1.36.5_v0.22.0
skopeo copy docker-archive:gateway-controller.tar docker://<internal-image-registry-FQDN>:<port>/infrastructure/gateway-controller:1.10.0
```

**Execute mirror script:**
```bash
chmod +x mirror_to_registry.txt
sh mirror_to_registry.txt
```

This completes the image mirroring process to your internal registry.

## Next Steps

After completing the image mirroring:
1. Configure your OpenShift cluster for Instana deployment
2. Install data store operators using the mirrored Helm charts
3. Deploy the Instana backend using the Instana operator

For detailed deployment instructions, refer to the official IBM Instana documentation.