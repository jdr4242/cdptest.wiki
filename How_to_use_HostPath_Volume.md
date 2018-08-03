# How to use HostPath Volume

Pod security policies now prohibit non-root users to use any kind of
host path volumes, unless using a pvc to claim a hostpath based pv
created by cluster admins.

## Introduction

A `hostPath` volume mounts a file or directory from the host node’s
filesystem into your pod. This is not something that most Pods will
need, but it offers a powerful escape hatch for some applications.

Take following precautions when using this type of volume:

-   Use node selector (with node labels) for the pods to be scheduled in
    specific nodes , otherwise on pod restart if Kubernetes schedules
    the pod in different node then it will not be able to find the
    existing data
-   Directories created on the underlying hosts are only writable by
    root. You either need to run your process as root in a [privileged
    container](https://kubernetes.io/docs/user-guide/security-context)
    or modify the file permissions on the host to be able to write to a
    `hostPath` volume

## Quickstart

If you want to jump straight to the commands we will run, here are the
steps (execute from any kubernetes master node) :

**kubectl commands**

``` java
# Create node label 
$ kubectl label nodes <your-node-name> nodetype=cassandra

# Verify that your chosen node has a nodetype=cassandra label
$ kubectl get nodes --show-labels

# Create persistent volume 
$ kubectl create -f pv.yaml -n <namespace>

# Validate the volumes are created and available. Expected pvs should be showing in available state
$ kubectl get pv -n <namespace>

# Deploy Application
$ kubectl create -f cassandra-statefulset.yaml -n <namespace>

# validate containers are attaching to the volume
$ kubectl get pvc -n <namespace>

# Validate the volumes are attached to pods. Expected pvs should be showing in Bound state
$ kubectl get pv -n <namespace>
```

#### Example host path volume

``` java
kind: PersistentVolume
apiVersion: v1
metadata:
  name: cassandra-pv-1
  labels:
    cassandra: adf-cassandra
spec:
  accessModes:
    - ReadWriteOnce
  capacity:
    storage: 25Gi
  hostPath:
    path: /data/cassandra/adf/

---
kind: PersistentVolume
apiVersion: v1
metadata:
  name: cassandra-pv-2
  labels:
    cassandra: adf-cassandra
spec:
  accessModes:
    - ReadWriteOnce
  capacity:
    storage: 25Gi
  hostPath:
    path: /data/cassandra/adf/
---
kind: PersistentVolume
apiVersion: v1
metadata:
  name: cassandra-pv-3
  labels:
    cassandra: adf-cassandra
spec:
  accessModes:
    - ReadWriteOnce
  capacity:
    storage: 25Gi
  hostPath:
    path: /data/cassandra/adf/
```

#### Example application config

nodeSelector should reflect the hosts on which persistence volume is
mounted. nodeSelector element will fit in the same level as containers

``` java
apiVersion: "apps/v1beta1"
kind: StatefulSet
metadata: 
  name: adf-cassandra 
  namespace: com-att-ocnp-mgmt 
spec: 
  serviceName: adf-cassandra 
  replicas: 3 
  template: 
    metadata: 
      annotations: 
        pod.alpha.kubernetes.io/initialized: "true" 
      labels: 
        app: adf-cassandra 
        version: 1.0.0
    spec: 
      # Use following node selector when host volume is used
      nodeSelector: 
        node: adf-cassandra 
      containers: 
      - name: adf-cassandra        
        image: "<IMAGE_REGISTRY>:5100/com.att.adf/casspaas:3.0.5-001" 
        imagePullPolicy: Always
        ports: 
        - containerPort: 7000 
          name: intra-node 
        - containerPort: 7001 
          name: tls-intra-node 
        - containerPort: 7199 
          name: jmx 
        - containerPort: 9042 
          name: cql 
        env: 
          - name: AAF_SECURITY 
            valueFrom: 
              configMapKeyRef: 
                key: AAF_SECURITY 
                name: adf-cassandra-config 
          - name: AAF_ID 
            valueFrom: 
              configMapKeyRef: 
                key: AAF_ID 
                name: adf-cassandra-config
          - name: AAF_PASSWORD 
            valueFrom: 
              configMapKeyRef: 
                key: AAF_PASSWORD 
                name: adf-cassandra-config 
         - name: CASSANDRA_NAMESPACE 
            valueFrom: 
              configMapKeyRef: 
                key: CASSANDRA_NAMESPACE 
                name: adf-cassandra-config 
          - name: JMX_USERNAME 
            valueFrom: 
              configMapKeyRef: 
                key: JMX_USERNAME 
                name: adf-cassandra-config 
          - name: JMX_PASSWORD 
            valueFrom: 
              configMapKeyRef: 
                key: JMX_PASSWORD 
                name: adf-cassandra-config
          - name: MAX_HEAP_SIZE 
            valueFrom: 
              configMapKeyRef: 
                key: MAX_HEAP_SIZE 
                name: adf-cassandra-config
          - name: MIN_HEAP_SIZE 
            valueFrom: 
              configMapKeyRef: 
                key: MIN_HEAP_SIZE 
                name: adf-cassandra-config
          - name: HEAP_NEWSIZE 
            valueFrom: 
              configMapKeyRef: 
                key: HEAP_NEWSIZE 
                name: adf-cassandra-config
        - name: CASSANDRA_CLUSTER 
            valueFrom: 
              configMapKeyRef: 
                key: CASSANDRA_CLUSTER 
                name: adf-cassandra-config 
          - name: CASSANDRA_SEED_PROVIDER 
            valueFrom: 
              configMapKeyRef: 
                key: CASSANDRA_SEED_PROVIDER 
                name: adf-cassandra-config 
          - name: POD_NAMESPACE 
            valueFrom: 
              fieldRef: 
                fieldPath: metadata.namespace 
          - name: POD_IP 
            valueFrom: 
              fieldRef: 
                fieldPath: status.podIP 
          - name: GEOLOCATION 
            value: "abc" 
          - name: CASSANDRA_OPEN_JMX 
            value: "true" 
        volumeMounts: 
        - name: cassandra 
          mountPath: /var
  volumeClaimTemplates:
  - metadata:
      name: cassandra
    spec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 25Gi
      selector:
        matchLabels:
          cassandra: adf-cassandra
```
