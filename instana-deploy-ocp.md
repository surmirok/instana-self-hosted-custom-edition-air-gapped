# IBM Instana Observability Self-Hosted Custom Edition
## Deployment Guide for Red Hat OpenShift Container Platform

## Overview

This guide provides step-by-step instructions for deploying IBM Instana Observability Self-Hosted Custom Edition on Red Hat OpenShift Container Platform (OCP).

## Prerequisites

Before beginning the deployment, ensure the following requirements are met:

- All steps from the Installation Guide document are completed
- All required container images are mirrored to your internal image registry
- Helm charts are downloaded and available on the registry/bastion server
- You have cluster administrator access to the OpenShift cluster

## Deployment Procedure

### Step 1: Create Namespaces

Create all required namespaces for Instana components:

```bash
for ns in cert-manager instana-kafka instana-clickhouse instana-postgres instana-cassandra instana-elastic instana-core instana-units instana-operator; do 
  kubectl create namespace $ns
done
```

### Step 2: Configure Image Pull Secrets

Create image pull secrets in all Instana namespaces to access your internal registry:

```bash
for ns in cert-manager instana-kafka instana-clickhouse instana-postgres instana-cassandra instana-elastic instana-core instana-units instana-operator; do 
  kubectl create secret docker-registry instana-registry \
    --docker-server=<internal-image-registry> \
    --docker-username=<your_internal_artifactory_username> \
    --docker-password=<your_internal_artifactory_password> \
    -n $ns
done
```

## Data Store Installation

### Install Kafka (Strimzi)

#### 1. Switch to Kafka Namespace

```bash
cd /opt/Helm
oc project instana-kafka
```

#### 2. Install Strimzi Kafka Operator

Install the Strimzi operator using Helm (version 0.51.0):

```bash
helm install strimzi ./$(ls | grep 'strimzi*' | head -1) \
  --version 0.51.0 \
  -n instana-kafka \
  --create-namespace \
  --set image.imagePullSecrets[0].name="instana-registry" \
  --set image.registry=<internal-image-registry> \
  --set image.name=strimzi \
  --set image.tag=0.51.0_v0.32.0 \
  --set kafka.image.registry=<internal-image-registry> \
  --set kafka.image.name=kafka \
  --set kafka.image.tag=0.51.0_v0.32.0
```

**Verify deployment:**
```bash
helm list
```

#### 3. Create Kafka Broker

Create `kafka-broker.yaml`:

```yaml
apiVersion: kafka.strimzi.io/v1
kind: KafkaNodePool
metadata:
  labels:
    strimzi.io/cluster: instana
  name: kafka
  namespace: instana-kafka
spec:
  replicas: 3
  roles:
    - broker
  storage:
    type: jbod
    volumes:
      - deleteClaim: true
        id: 0
        size: 50Gi
        type: persistent-claim
  template:
    pod:
      tmpDirSizeLimit: 500Mi
```

**Deploy broker:**
```bash
oc apply -f kafka-broker.yaml -n instana-kafka
```

#### 4. Create Kafka Controller

Create `kafka-controller.yaml`:

```yaml
apiVersion: kafka.strimzi.io/v1
kind: KafkaNodePool
metadata:
  name: controller
  namespace: instana-kafka
  labels:
    strimzi.io/cluster: instana
spec:
  replicas: 3
  roles:
    - controller
  storage:
    deleteClaim: true
    size: 50Gi
    type: persistent-claim
  template:
    pod:
      tmpDirSizeLimit: 500Mi
status:
  clusterId: t_B0CQdxSJq9qd2faXvp4g
  conditions: []
  labelSelector: 'strimzi.io/cluster=instana,strimzi.io/name=instana-kafka,strimzi.io/kind=Kafka,strimzi.io/pool-name=controller'
  nodeIds:
    - 0
    - 1
    - 2
  observedGeneration: 1
  replicas: 3
  roles:
    - controller
```

**Deploy controller:**
```bash
oc apply -f kafka-controller.yaml -n instana-kafka
```

#### 5. Create Kafka Cluster

Create `kafka.yaml`:

```yaml
apiVersion: kafka.strimzi.io/v1
kind: Kafka
metadata:
  annotations:
    strimzi.io/kraft: enabled
    strimzi.io/node-pools: enabled
  name: instana
  namespace: instana-kafka
  labels:
    strimzi.io/cluster: instana
spec:
  entityOperator:
    template:
      pod:
        tmpDirSizeLimit: 100Mi
    userOperator:
      image: '<internal-image-registry-fqdn>:<port>/<repository>/strimzi/strimzi:0.51.0_v0.32.0'
  kafka:
    authorization:
      superUsers:
        - strimzi-kafka-user
      type: simple
    config:
      default.replication.factor: 3
      max.message.bytes: 52428800
      message.max.bytes: 52428800
      min.insync.replicas: 2
      offsets.topic.replication.factor: 3
      replica.fetch.max.bytes: 52428800
      transaction.state.log.min.isr: 2
      transaction.state.log.replication.factor: 3
    listeners:
      - authentication:
          type: scram-sha-512
        configuration:
          useServiceDnsDomain: true
        name: scram
        port: 9092
        tls: false
        type: internal
    template:
      pod:
        tmpDirSizeLimit: 100Mi
    version: 4.1.1
```

**Deploy Kafka:**
```bash
oc apply -f kafka.yaml -n instana-kafka
```

**Check status:**
```bash
oc wait kafka/instana --for=condition=Ready --timeout=300s -n instana-kafka
```

#### 6. Create Kafka User

Create `strimzi-kafka-user.yaml`:

```yaml
apiVersion: kafka.strimzi.io/v1
kind: KafkaUser
metadata:
  name: strimzi-kafka-user
  namespace: instana-kafka
  labels:
    strimzi.io/cluster: instana
spec:
  authentication:
    type: scram-sha-512
  authorization:
    acls:
      - host: '*'
        operations:
          - All
        resource:
          name: '*'
          patternType: literal
          type: topic
      - host: '*'
        operations:
          - All
        resource:
          name: '*'
          patternType: literal
          type: group
    type: simple
```

**Apply Kafka user:**
```bash
oc apply -f strimzi-kafka-user.yaml -n instana-kafka
```

**Verify status:**
```bash
oc wait kafka/instana --for=condition=Ready --timeout=300s -n instana-kafka
```

**Retrieve and save the Kafka user password:**
```bash
oc get secret strimzi-kafka-user -n instana-kafka --template='{{index .data.password | base64decode}}' && echo
```

### Install Elasticsearch

#### 1. Switch to Elasticsearch Namespace

```bash
oc project instana-elastic
```

#### 2. Install Elasticsearch Operator

Install the ECK operator using Helm (version 3.3.1):

```bash
helm install elastic-operator ./$(ls | grep 'eck*' | head -1) \
  -n instana-elastic \
  --create-namespace \
  --version=3.3.1 \
  --set image.repository=<internal-image-registry>/<internal-image-repository-path>/elasticsearch-operator \
  --set image.tag=3.3.1_v0.32.0
```

**Check status:**
```bash
helm list
```

#### 3. Create Elasticsearch Service Account

```bash
oc create serviceaccount elasticsearch -n instana-elastic
```

#### 4. Deploy Elasticsearch Cluster

Create `elastic.yaml`:

```yaml
apiVersion: elasticsearch.k8s.elastic.co/v1
kind: Elasticsearch
metadata:
  name: instana
  namespace: instana-elastic
spec:
  monitoring:
    logs: {}
    metrics: {}
  http:
    service:
      metadata: {}
      spec: {}
    tls:
      certificate: {}
      selfSignedCertificate:
        disabled: true
  auth: {}
  transport:
    service:
      metadata: {}
      spec: {}
    tls:
      certificate: {}
      certificateAuthorities: {}
  nodeSets:
    - config:
        node.store.allow_mmap: false
      count: 3
      name: default
      podTemplate:
        metadata: {}
        spec:
          containers: null
          imagePullSecrets:
            - name: instana-registry
          serviceAccountName: elasticsearch
      volumeClaimTemplates:
        - metadata:
            name: elasticsearch-data
          spec:
            accessModes:
              - ReadWriteOnce
            resources:
              requests:
                storage: 20Gi
  remoteClusterServer:
    service:
      metadata: {}
      spec: {}
  version: 8.18.6
  image: '<internal-image-registry-fqdn>:<port>/<repository>/elasticsearch:8.18.6_v0.25.0'
  updateStrategy:
    changeBudget: {}
```

**Deploy Elasticsearch:**
```bash
oc apply -f elastic.yaml -n instana-elastic
```

**Check status:**
```bash
oc wait elasticsearch/instana --for=condition=ReconciliationComplete --timeout=300s -n instana-elastic
```

**Retrieve and save the Elasticsearch password:**
```bash
oc get secret instana-es-elastic-user -n instana-elastic -o go-template='{{.data.elastic | base64decode}}' && echo
```

### Install PostgreSQL

#### 1. Determine File System Group ID

For Red Hat OpenShift, determine the allowed user range:

```bash
oc project instana-postgres
oc get namespace instana-postgres -o yaml
```

**Example output:**
```yaml
apiVersion: v1
kind: Namespace
metadata:
  annotations:
    openshift.io/sa.scc.uid-range: 1000750000/10000
  labels:
    kubernetes.io/metadata.name: instana-postgres
  name: instana-postgres
```

The `openshift.io/sa.scc.supplemental-groups` annotation contains the allowed ID range. In this example, use `1000750000` as the file system group ID.

#### 2. Install PostgreSQL Operator

Install CloudNativePG operator using Helm (version 0.27.1):

```bash
helm install cnpg cloudnative-pg-0.27.1.tgz \
  --set image.repository=<internal-image-registry>/<internal-image-repository-path>/cloudnative-pg-operator \
  --set image.tag=v1.29.0_v0.33.0 \
  --version=0.27.1 \
  --set containerSecurityContext.runAsUser=<UID from namespace> \
  --set containerSecurityContext.runAsGroup=<UID from namespace> \
  -n instana-postgres
```

**Check status:**
```bash
helm list
```

#### 3. Generate PostgreSQL Password

```bash
openssl rand -base64 24 | tr -cd 'a-zA-Z0-9' | head -c32; echo
```

#### 4. Create PostgreSQL Secret

Create `postgres-secret.yaml`:

```yaml
kind: Secret
apiVersion: v1
metadata:
  name: instanaadmin
type: Opaque
stringData:
  username: instanaadmin
  password: <user-generated-password>
```

**Apply secret:**
```bash
oc apply -f postgres-secret.yaml -n instana-postgres
```

#### 5. Deploy PostgreSQL Cluster

Create `postgres.yaml`:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: postgres
spec:
  instances: 3
  imageName: <internal-image-registry>/<internal-image-repository-path>/cnpg-containers:15_v0.37.0
  imagePullPolicy: IfNotPresent
  imagePullSecrets:
    - name: instana-registry
  postgresql:
    parameters:
      shared_buffers: 32MB
      pg_stat_statements.track: all
      auto_explain.log_min_duration: '10s'
    pg_hba:
      - local     all          all                            trust
      - host      all          all          0.0.0.0/0         md5
      - local     replication  standby                        trust
      - hostssl   replication  standby      all               md5
      - hostnossl all          all          all               reject
      - hostssl   all          all          all               md5
  managed:
    roles:
    - name: instanaadmin
      login: true
      superuser: true
      createdb: true
      createrole: true
      passwordSecret:
        name: instanaadmin
  bootstrap:
    initdb:
      database: instanaadmin
      owner: instanaadmin
      secret:
        name: instanaadmin
  superuserSecret:
    name: instanaadmin
  storage:
    size: 1Gi
```

**Deploy PostgreSQL:**
```bash
oc apply -f postgres.yaml -n instana-postgres
```

### Install Cassandra

#### 1. Install cert-manager

Cassandra requires cert-manager for certificate generation.

```bash
oc project cert-manager
```

**Install cert-manager using Helm (version 1.20.2):**
```bash
helm install cert-manager cert-manager-v1.20.2.tgz \
  --namespace cert-manager \
  --create-namespace \
  --version v1.20.2 \
  --set crds.enabled=true \
  --set prometheus.enabled=false \
  --set image.repository=<internal-image-registry>/<internal-image-repository-path>/cert-manager-controller \
  --set webhook.image.repository=<internal-image-registry>/<internal-image-repository-path>/cert-manager-webhook \
  --set cainjector.image.repository=<internal-image-registry>/<internal-image-repository-path>/cert-manager-cainjector \
  --set acmesolver.image.repository=<internal-image-registry>/<internal-image-repository-path>/cert-manager-acmesolver \
  --set startupapicheck.image.repository=<internal-image-registry>/<internal-image-repository-path>/cert-manager-startupapicheck
```

**Check status:**
```bash
helm list
oc get pods -n cert-manager
```

#### 2. Configure Cassandra Security Context

```bash
oc project instana-cassandra
```

Create `cassandra-scc.yaml` (OpenShift only):

```yaml
apiVersion: security.openshift.io/v1
kind: SecurityContextConstraints
metadata:
  name: cassandra-scc
runAsUser:
  type: MustRunAs
  uid: 999
seLinuxContext:
  type: RunAsAny
fsGroup:
  type: RunAsAny
allowHostDirVolumePlugin: false
allowHostNetwork: true
allowHostPorts: true
allowPrivilegedContainer: false
allowHostIPC: true
allowHostPID: true
readOnlyRootFilesystem: false
users:
  - system:serviceaccount:instana-cassandra:cass-operator
  - system:serviceaccount:instana-cassandra:cassandra
```

**Apply security context:**
```bash
oc apply -f cassandra-scc.yaml
```

#### 3. Install Cass Operator

Install Cassandra operator using Helm (version 0.63.1):

```bash
helm install cass-operator cass-operator-0.63.1.tgz \
  -n instana-cassandra \
  --create-namespace \
  --version=0.63.1 \
  --set securityContext.runAsGroup=999 \
  --set securityContext.runAsUser=999 \
  --set image.registry=<internal-image-registry> \
  --set image.repository=cass-operator \
  --set image.tag=1.29.0_v0.39.0 \
  --set appVersion=1.29.0_v0.39.0
```

**Check status:**
```bash
helm list
```

#### 4. Deploy Cassandra Cluster

Create `cassandra.yaml`:

```yaml
apiVersion: cassandra.datastax.com/v1beta1
kind: CassandraDatacenter
metadata:
  name: cassandra
spec:
  clusterName: instana
  serverType: cassandra
  serverImage: <internal-image-registry>/<internal-image-repository-path>/cassandra:4.1.10_v0.38.0
  k8ssandraClientImage: <internal-image-registry>/<internal-image-repository-path>/k8ssandra-client:0.8.9_v0.32.0
  systemLoggerImage: <internal-image-registry>/<internal-image-repository-path>/system-logger:1.29.0_v0.23.0
  serverVersion: 4.1.10
  podTemplateSpec:
    spec:
      serviceAccountName: cassandra
      imagePullSecrets:
        - name: instana-registry
      containers:
      - name: cassandra
  managementApiAuth:
    insecure: {}
  size: 3
  allowMultipleNodesPerWorker: false
  resources:
    requests:
      cpu: 2000m
      memory: 8Gi
    limits:
      cpu: 4000m
      memory: 16Gi
  storageConfig:
    cassandraDataVolumeClaimSpec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 30Gi
  config:
    jvm-server-options:
      initial_heap_size: "4G"
      max_heap_size: "8G"
      additional-jvm-opts:
        - -Dcassandra.allow_unsafe_aggressive_sstable_expiration=true
    cassandra-yaml:
      authenticator: org.apache.cassandra.auth.PasswordAuthenticator
      authorizer: org.apache.cassandra.auth.CassandraAuthorizer
      role_manager: org.apache.cassandra.auth.CassandraRoleManager
      memtable_flush_writers: 8
      auto_snapshot: false
      gc_warn_threshold_in_ms: 10000
      otc_coalescing_strategy: DISABLED
      memtable_allocation_type: offheap_objects
      num_tokens: 256
      drop_compact_storage_enabled: true
```

**Deploy Cassandra:**
```bash
oc apply -f cassandra.yaml -n instana-cassandra
```

**Retrieve and save the Cassandra superuser password:**
```bash
oc get secret instana-superuser -n instana-cassandra --template='{{index .data.password | base64decode}}' && echo
```

### Install ClickHouse

#### 1. Configure ClickHouse Security Context

Switch to the ClickHouse namespace and create security context (OpenShift only):

Create `clickhouse-scc.yaml`:

```yaml
apiVersion: security.openshift.io/v1
kind: SecurityContextConstraints
metadata:
  name: clickhouse-scc
runAsUser:
  type: RunAsAny
seLinuxContext:
  type: RunAsAny
fsGroup:
  type: RunAsAny
supplementalGroups:
  type: RunAsAny
allowHostDirVolumePlugin: false
allowHostNetwork: true
allowHostPorts: true
allowPrivilegedContainer: false
allowHostIPC: true
allowHostPID: true
readOnlyRootFilesystem: false
users:
  - system:serviceaccount:instana-clickhouse:clickhouse-operator
  - system:serviceaccount:instana-clickhouse:clickhouse-operator-ibm-clickhouse-operator
  - system:serviceaccount:instana-clickhouse:clickhouse
  - system:serviceaccount:instana-clickhouse:clickhousekeeper
```

**Apply security context:**
```bash
oc apply -f clickhouse-scc.yaml
```

#### 2. Install ClickHouse Operator

Install ClickHouse operator using Helm (version 1.2.0):

```bash
helm install clickhouse-operator ibm-clickhouse-operator-v1.2.29.tgz \
  -n instana-clickhouse \
  --version=v1.2.0 \
  --set operator.image.repository=<internal-image-registry>/<internal-image-repository-path>/clickhouse-operator \
  --set operator.image.tag=v1.2.29
```

**Check status:**
```bash
helm list
```

#### 3. Create ClickHouseKeeper Service Account

```bash
oc create sa clickhousekeeper -n instana-clickhouse
```

#### 4. Deploy ClickHouseKeeper

Create `clickhouse_keeper.yaml`:

```yaml
apiVersion: "clickhouse-keeper.altinity.com/v1"
kind: "ClickHouseKeeperInstallation"
metadata:
  name: clickhouse-keeper
  namespace: instana-clickhouse
spec:
  configuration:
    clusters:
      - name: "local"
        layout:
          replicasCount: 3
    settings:
        logger/level: "information"
        logger/console: "true"
        listen_host: "0.0.0.0"
        keeper_server/snapshot_storage_path: /var/lib/clickhouse-keeper/coordination/snapshots/store
        keeper_server/log_storage_path: /var/lib/clickhouse-keeper/coordination/logs/store
        keeper_server/storage_path: /var/lib/clickhouse-keeper/
        keeper_server/tcp_port: "2181"
        keeper_server/four_letter_word_white_list: "*"
        keeper_server/coordination_settings/raft_logs_level: "information"
        keeper_server/raft_configuration/server/port: "9444"
        prometheus/endpoint: "/metrics"
        prometheus/port: "7000"
        prometheus/metrics: "true"
        prometheus/events: "true"
        prometheus/asynchronous_metrics: "true"
        prometheus/status_info: "false"
        zookeeper/node/host: "localhost"
        zookeeper/node/port: "9181"
  templates:
    podTemplates:
      - name: clickhouse-keeper
        spec:
          containers:
            - name: clickhouse-keeper
              imagePullPolicy: IfNotPresent
              image: <internal-image-registry>/<internal-image-repository-path>/clickhouse:25.8.13.73-2-lts-ibm
              command:
                - clickhouse-keeper
                - --config-file=/etc/clickhouse-keeper/keeper_config.xml
              resources:
                requests:
                  memory: "1Gi"
          serviceAccountName: clickhousekeeper
          imagePullSecrets:
            - name: instana-registry
          securityContext:
            fsGroup: 0
            runAsGroup: 0
            runAsUser: 1001
          initContainers:
            - name: server-id-injector
              imagePullPolicy: IfNotPresent
              image:  <internal-image-registry>/<internal-image-repository-path>/clickhouse:25.8.13.73-2-lts-ibm
    volumeClaimTemplates:
      - name: log-storage-path
        spec:
          storageClassName: <storage_class_name>
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 20Gi
      - name: snapshot-storage-path
        spec:
          storageClassName: <storage_class_name>
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 20Gi
```

**Deploy ClickHouseKeeper:**
```bash
oc apply -f clickhouse_keeper.yaml -n instana-clickhouse
```

#### 5. Create ClickHouse Service Account

```bash
oc create sa clickhouse -n instana-clickhouse
```

#### 6. Deploy ClickHouse Cluster

Create `clickhouse_installation.yaml`:

```yaml
apiVersion: clickhouse.altinity.com/v1
kind: ClickHouseInstallation
metadata:
  name: instana
  namespace: instana-clickhouse
spec:
  configuration:
    clusters:
      - layout:
          replicasCount: 2
          shardsCount: 1
        name: local
        schemaPolicy:
          replica: None
          shard: None
        templates:
          podTemplate: clickhouse
    files:
      config.d/storage.xml: |
        <clickhouse>
          <storage_configuration>
            <disks>
              <default/>
              <cold_disk>
                <path>/var/lib/clickhouse-cold/</path>
              </cold_disk>
            </disks>
            <policies>
              <logs_policy>
                <volumes>
                  <data>
                    <disk>default</disk>
                  </data>
                  <cold>
                    <disk>cold_disk</disk>
                  </cold>
                </volumes>
              </logs_policy>
              <logs_policy_v4>
                <volumes>
                  <tier1>
                    <disk>default</disk>
                  </tier1>
                  <tier2>
                    <disk>cold_disk</disk>
                  </tier2>
                </volumes>
              </logs_policy_v4>
            </policies>
          </storage_configuration>
        </clickhouse>
    profiles:
      default/max_threads: 16
      default/max_query_size: 1048576
      default/background_pool_size: 32
      default/use_uncompressed_cache: 0
      default/prefer_localhost_replica: 1
      default/allow_experimental_database_replicated: 1
      default/max_memory_usage: 10000000000
      default/load_balancing: random
      default/joined_subquery_requires_alias: 0
      default/log_query_views: 1
      default/insert_distributed_sync: 1
      default/distributed_directory_monitor_batch_inserts: 1
      default/distributed_directory_monitor_split_batch_on_failure: 1
      default/allow_experimental_analyzer: 0
      default/enable_http_compression: 1
      default/max_execution_time: 100
      default/log_queries: 1
      default/background_schedule_pool_size: 32
    quotas:
      default/interval/duration: 3600
      default/interval/errors: 0
      default/interval/execution_time: 0
      default/interval/queries: 0
      default/interval/read_rows: 0
      default/interval/result_rows: 0
    settings:
      max_concurrent_queries: 200
      max_partition_size_to_drop: 0
      max_table_size_to_drop: 0
      remote_servers/all-replicated/secret: clickhouse-default-pass
      remote_servers/all-sharded/secret: clickhouse-default-pass
      remote_servers/local/secret: clickhouse-default-pass
    users:
      clickhouse-user/networks/ip: '::/0'
      clickhouse-user/password: clickhouse-pass
      default/password: clickhouse-default-pass
    zookeeper:
      nodes:
        - host: clickhouse-keeper-headless.instana-clickhouse
  defaults:
    templates:
      dataVolumeClaimTemplate: instana-clickhouse-data-volume
      logVolumeClaimTemplate: instana-clickhouse-log-volume
      serviceTemplate: service-template
  license:
    accept: true
  templates:
    podTemplates:
      - name: clickhouse
        spec:
          containers:
            - command:
                - clickhouse-server
                - '--config-file=/etc/clickhouse-server/config.xml'
              image: '<internal-image-registry>/<internal-image-repository-path>/clickhouse:25.8.13.73-2-lts-ibm'
              name: instana-clickhouse
              volumeMounts:
                - mountPath: /var/lib/clickhouse-cold/
                  name: instana-clickhouse-data-cold-volume
            - args:
                - while true; do sleep 30; done;
              command:
                - /bin/sh
                - '-c'
                - '--'
              image: '<internal-image-registry>/<internal-image-repository-path>/clickhouse:25.8.13.73-2-lts-ibm'
              name: clickhouse-log
          imagePullSecrets:
            - name: instana-registry
          serviceAccountName: clickhouse
    serviceTemplates:
      - generateName: 'clickhouse-{chi}'
        name: service-template
        spec:
          ports:
            - name: http
              port: 8123
            - name: tcp
              port: 9000
          type: ClusterIP
    volumeClaimTemplates:
      - name: instana-clickhouse-data-volume
        spec:
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 100Gi
      - name: instana-clickhouse-log-volume
        spec:
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 1Gi
      - name: instana-clickhouse-data-cold-volume
        spec:
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 100Gi
```

**Note:** By default, `clickhouse-user` and `clickhouse-pass` are configured as credentials.

**Deploy ClickHouse:**
```bash
oc apply -f clickhouse_installation.yaml -n instana-clickhouse
```

## Instana Backend Installation

### Install Instana Enterprise Operator

#### 1. Create Values File

Create a `values.yaml` file with the following content:

```yaml
operator:
  image:
    registry: <internal-image-registry>
    repository: <internal-image-repository-path>/instana-enterprise-operator
webhook:
  image:
    registry: <internal-image-registry>
    repository: <internal-image-repository-path>/instana-enterprise-operator-webhook
imagePullSecrets:
  - name: instana-registry
```

#### 2. Apply Instana Operator

```bash
kubectl-instana operator apply -n instana-operator --values <pathtoFile>/values.yaml
```

#### 3. Verify Deployment

```bash
oc get all -n instana-operator
```

### Deploy Instana Core

#### 1. Create Required Secrets

##### TLS Certificate Secret

**Create SAN configuration file (`san.conf`):**

```ini
[req]
default_bits = 4096
prompt = no
default_md = sha256
x509_extensions = req_ext
req_extensions = req_ext
distinguished_name = dn

[dn]
C=<two_letter_country_code>
ST=<site>
L=<location>
O=<organization>
OU=<organizational_unit>
emailAddress=<email_address>
CN = <base_domain>

[req_ext]
subjectAltName = @alt_names

[alt_names]
DNS.1 = <base_domain>
DNS.2 = ingress.<base_domain>
DNS.3 = oopamp-acceptor.<base_domain>
DNS.4 = otlp-grpc.<base_domain>
DNS.5 = otlp-http.<base_domain>
DNS.6 = <unit_name>-<tenant_name>.<base_domain>
```

**Generate self-signed certificate:**
```bash
openssl req -x509 -newkey rsa:2048 -keyout tls.key -out tls.crt -days 3650 -nodes -config san.conf
```

**Create TLS secret:**
```bash
oc create secret tls instana-tls --namespace instana-core --cert=path/to/tls.crt --key=path/to/tls.key
```

##### Core Configuration Secret

**Generate Diffie-Hellman parameters:**
```bash
openssl dhparam -out dhparams.pem 2048
```

**Create `config.yaml` for Core secret:**

```yaml
# Diffie-Hellman parameters
dhParams: |
  -----BEGIN DH PARAMETERS-----
  <content from dhparams.pem>
  -----END DH PARAMETERS-----

# Instana credentials
repositoryPassword: <your_download_key>
salesKey: <your_sales_key>
tokenSecret: <random_12_char_string>

# Storage configuration
storageConfigs:
  rawSpans:
    s3Config:
      accessKeyId: ...
      secretAccessKey: ...
    gcloudConfig:
      serviceAccountKey: ...

# SAML/OIDC configuration
serviceProviderConfig:
  keyPassword: <key_password>
  pem: |
    -----BEGIN RSA PRIVATE KEY-----
    <snip/>
    -----END RSA PRIVATE KEY-----
    -----BEGIN CERTIFICATE-----
    <snip/>
    -----END CERTIFICATE-----

# Proxy configuration (if required)
proxyConfig:
  user: <proxy_user>
  password: <proxy_password>

# Email configuration
emailConfig:
  smtpConfig:
    user: <smtp_user>
    password: <smtp_password>
  sesConfig:
    accessKeyId: ...
    secretAccessKey: ...

# Custom CA certificates (optional)
customCACert: |
  -----BEGIN CERTIFICATE-----
  <snip/>
  -----END CERTIFICATE-----

# Data store configurations
datastoreConfigs:
  kafkaConfig:
    adminUser: strimzi-kafka-user
    adminPassword: <RETRIEVED_FROM_KAFKA_SECRET>
    consumerUser: strimzi-kafka-user
    consumerPassword: <RETRIEVED_FROM_KAFKA_SECRET>
    producerUser: strimzi-kafka-user
    producerPassword: <RETRIEVED_FROM_KAFKA_SECRET>
  elasticsearchConfig:
    adminUser: elastic
    adminPassword: <RETRIEVED_FROM_ELASTICSEARCH_SECRET>
    user: elastic
    password: <RETRIEVED_FROM_ELASTICSEARCH_SECRET>
  postgresConfigs:
    - user: instanaadmin
      password: <RETRIEVED_FROM_POSTGRES_SECRET>
      adminUser: instanaadmin
      adminPassword: <RETRIEVED_FROM_POSTGRES_SECRET>
  cassandraConfigs:
    - user: instana-superuser
      password: <RETRIEVED_FROM_CASSANDRA_SECRET>
      adminUser: instana-superuser
      adminPassword: <RETRIEVED_FROM_CASSANDRA_SECRET>
  clickhouseConfigs:
    - user: clickhouse-user
      password: clickhouse-pass
      adminUser: clickhouse-user
      adminPassword: clickhouse-pass
```

**Create Core secret:**
```bash
oc create secret generic instana-core --namespace instana-core --from-file=path/to/config.yaml
```

#### 2. Create Core Resource

Create `core.yaml` (version 3.315.590-0):

```yaml
apiVersion: instana.io/v1beta2
kind: Core
metadata:
  name: instana-core
  namespace: instana-core
spec:
  geoDbUrl: ' '
  imagePullSecrets:
    - name: instana-registry
  repositoryURL: 'https://artifact-public.instana.io/artifactory/rel-generic-instana-virtual/'
  operationScopes:
    - core
    - global
  gatewayConfig:
    controller:
      config: {}
      imageConfig:
        registry: '<internal-image-registry>:<port>'
    disableTLS: false
    gateway:
      adminListener: 127.0.0.1
      config: {}
      imageConfig:
        registry: '<internal-image-registry>:<port>'
      loadBalancerConfig:
        enabled: false
        externalTrafficPolicy: Local
      logLevel: error
      overloadManager:
        heapShrinkSaturationThreshold: 50
        heapShrinkScalingThreshold: 25
        maxHeapSizePercent: 90
  acceptors:
    otlp: {}
  operationMode: normal
  portalConfig: {}
  domains: {}
  deploymentStrategyType: RollingUpdate
  agentAcceptorConfig:
    host: ingress.<base-domain>
    port: 443
  baseDomain: <base-domain>
  storageConfigs:
    rawSpans:
      pvcConfig:
        accessModes:
          - ReadWriteMany
        resources:
          requests:
            storage: 100Gi
        storageClassName: <file_storage_class>
  datastoreConfigs:
    cassandraConfigs:
      - authEnabled: true
        datacenter: cassandra
        hosts:
          - instana-cassandra-service.instana-cassandra.svc.cluster.local
        isAmazonKeyspaces: false
        replicationFactor: 1
        strategy: NetworkTopologyStrategy
    clickhouseConfigs:
      - authEnabled: true
        clusterName: local
        hosts:
          - chi-instana-local-0-0.instana-clickhouse.svc
          - chi-instana-local-0-1.instana-clickhouse.svc
    elasticsearchConfig:
      authEnabled: true
      clusterName: instana
      defaultIndexReplicas: 0
      defaultIndexRoutingPartitionSize: 2
      defaultIndexShards: 5
      hosts:
        - instana-es-default.instana-elastic.svc.cluster.local
      isAmazonOpensearch: false
    kafkaConfig:
      authEnabled: true
      hosts:
        - instana-kafka-bootstrap.instana-kafka.svc.cluster.local
      replicationFactor: 1
      saslMechanism: SCRAM-SHA-512
      securityProtocol: SASL_PLAINTEXT
    postgresConfigs:
      - authEnabled: true
        hosts:
          - postgres-rw.instana-postgres.svc.cluster.local
  resourceProfile: small
  imageConfig:
    registry: '<internal-image-registry>:<port>'
    repository: <repository-name>
    tag: 3.315.590-0
  emailConfig: {}
```

**Deploy Core:**
```bash
oc apply -f path/to/core.yaml
```

**Verify deployment:**
```bash
oc get pods -n instana-core
oc get core -n instana-core
```

**Expected output:**
```
NAME           VERSION   INSTANA VERSION   DB MIGRATION STATUS   COMPONENTS STATUS
instana-core   1.2.0     3.289.589-0       Ready                 Ready
```

### Deploy Instana Unit and Tenant

#### 1. Create Unit Configuration Secret

Create `config-unit.yaml`:

```yaml
# Initial admin user (must be valid email)
# NOTE: Only used during initial setup
initialAdminUser: myuser@example.com

# Initial admin password
# NOTE: Only used during initial setup
initialAdminPassword: mypass

# Instana licenses
licenses: [ "license1", "license2" ]

# Agent keys
agentKeys:
  - myagentkey

# Download key
downloadKey: mydownloadkey
```

**Download licenses:**
```bash
kubectl instana license download --sales-key <SalesKey>
```

**Or manually:**
```bash
curl https://instana.io/onprem/license/download/v2/allValid?salesId=<your-SalesKey> -o license.json
```

**Create Unit secret:**
```bash
oc create secret generic tenant0-unit0 --namespace instana-units --from-file=config.yaml=/path/to/config-unit.yaml
```

#### 2. Create Unit Resource

Create `unit.yaml`:

```yaml
apiVersion: instana.io/v1beta2
kind: Unit
metadata:
  namespace: instana-units
  name: tenant0-unit0
spec:
  # Reference to Core
  coreName: instana-core
  coreNamespace: instana-core

  # Tenant name (lowercase alphanumeric, max 15 chars, starts with letter)
  tenantName: tenant0

  # Unit name
  unitName: unit0

  # Resource profile (small/medium/large)
  resourceProfile: large
```

**Deploy Unit:**
```bash
oc apply -f path/to/unit.yaml
```

**Verify deployment:**
```bash
oc get pods -n instana-units
oc get unit -n instana-units
```

**Expected output:**
```
NAME           VERSION   INSTANA VERSION   DB MIGRATION STATUS   COMPONENTS STATUS
instana-unit   1.2.0     3.289.589-0       Ready                 Ready
```

## Configure Endpoints

### Create OpenShift Routes

#### 1. Expose Agent Acceptor

```bash
oc create route passthrough acceptor \
  --hostname=ingress.<base_domain> \
  --service=acceptor \
  --port=8443 \
  -n instana-core
```

#### 2. Expose OpenTelemetry Acceptors

```bash
oc create route passthrough opamp-acceptor \
  --hostname=opamp-acceptor.<base_domain> \
  --service=gateway \
  --port=https \
  -n instana-core

oc create route passthrough otlp-http-acceptor \
  --hostname=otlp-http.<base_domain> \
  --service=gateway \
  --port=https \
  -n instana-core

oc create route passthrough otlp-grpc-acceptor \
  --hostname=otlp-grpc.<base_domain> \
  --service=gateway \
  --port=https \
  -n instana-core
```

#### 3. Expose Gateway Endpoints

```bash
oc create route passthrough base-domain \
  --hostname=<base_domain> \
  --service=gateway \
  --port=https \
  -n instana-core

oc create route passthrough <unitName>-<tenantName>-ui \
  --hostname=<unitName>-<tenantName>.<base_domain> \
  --service=gateway \
  --port=https \
  -n instana-core
```

## DNS Configuration

Create A records in your DNS for the following subdomains pointing to your service public IPs:

- `<base_domain>` - Parent domain for all subdomains
- `ingress.<base_domain>` - Agent Acceptor/Ingress service
- `opamp-acceptor.<base_domain>` - OpenTelemetry collector management (OpAMP)
- `otlp-http.<base_domain>` - Telemetry data over OTLP HTTP
- `otlp-grpc.<base_domain>` - Telemetry data over OTLP gRPC (more efficient)
- `<unit-name>-<tenant-name>.<base_domain>` - Tenant unit UI access

## Access Instana Dashboard

Access the Instana UI using:

```
https://<unitName>-<tenantName>.<base_domain>
```

**Troubleshooting:** If you encounter SSL connection errors, verify that routes are configured with the correct service and endpoints by editing the route configuration.

## Deployment Complete

Your Instana Self-Hosted Custom Edition deployment on Red Hat OpenShift is now complete!