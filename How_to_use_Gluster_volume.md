# How to use Gluster volume

## Introduction

GlusterFS is a scalable clustered file-system. GlusterFS aggregates
storage bricks, that can be made of commodity hardware

## Quickstart

If you want to jump straight to the commands we will run, here are the
steps (execute from any kubernetes master node) :

**kubectl commands**

``` java
kubectl get endpoints -n com-att-cmlp  | grep gluster
kubectl get svc -n <namespace> | grep gluster
kubectl create -f gluster-endpoints.yaml
kubectl create -f gluster-service.yaml 
kubectl exec -it glusterfs-nxpr4 -n com-att-ocnp-mgmt  gluster volume status
kubectl exec -it <gluster-pod-0> gluster volume create <gluster-volume-name>  <peer0>:/opt/app/brick1 <peer1>:/opt/app/brick1 force 
kubectl exec -it <gluster-pod-0> gluster volume start <gluster-volume-name>
kubectl create -f gluster-pv.yaml

##########Verification and Validation
  
kubectl get ep,svc -n <namespace>
kubectl exec -it <gluster-pod> gluster volume status
kubectl exec -it <gluster-pod> gluster volume info

# Volumes are ready for consumption. Application needs to use the matching label in their volume claim template
# Refer to sample app-deployment yaml to see how the application can use this volume
```

| Line | Explanation                                                                                                                                                                    |
|------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1    | Check if gluster endpoint is created in the namespace that needs to use gluster volume                                                                                         |
| 2    | Check if gluster service is created in the namespace that needs to use gluster volume                                                                                          |
| 3    | Create gluster endpoints (if not exists already)                                                                                                                               |
| 4    | Create gluster service (if not exists already)                                                                                                                                 |
| 5    | Identify which bricks are available for use, this step is required if new gluster volume needs to be created                                                                   |
| 6    | Create gluster volume with all the bricks that volume is expected to use. By default 10 bricks are created on every gluster node . Bricks are named as brick1,brick2.. brick10 |
| 7    | Start the gluster volume created in step 6. a volume needs to be started before creating kubernetes volume                                                                     |
| 8    | Create Kubernetes persistence volume once gluster volume is created and started                                                                                                |

## YAML Files

**gluster-endpoints.yaml**

``` js
kind: Endpoints
apiVersion: v1
metadata:
  name: gluster
  namespace: <namespace>
subsets:
- addresses:
  - ip: <ip_address>
  ports:
  - port: 1
- addresses:
  - ip: <ip_address>
  ports:
  - port: 1
- addresses:
  - ip: <ip_address>
  ports:
  - port: 1
```

| Line | Explanation                                                                                                                                                                                                                                                                                                             |
|------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 2    | Specifies that this is an Enpoints object definition                                                                                                                                                                                                                                                                    |
| 4    | Name given to the endpoints. Note that the example enpoints yaml does not specify a namespace. Create same endpoints definition for each namespace that your application is hosted, to enable the applications within that namespace to access the Gluster volumes. (Add a namespace under metadata to this definition) |
| 5    | Namespace of the application which needs to use gluster pv                                                                                                                                                                                                                                                              |
| 6    | An array of IP addresses for each node in the Gluster pool. Currently, host names are not supported.                                                                                                                                                                                                                    |
| 9    | The port numbers are ignored, but must be legal port numbers. The value**1**is commonly used.                                                                                                                                                                                                                           |

**gluster-service.yaml**

``` js
apiVersion: v1
kind: Service
metadata:
  name: gluster
  namespace: <namespace>
spec:
  ports:
  - port: 1
```

| Line | Explanation                                                                                                                                                                            |
|------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 2    | Identifies that this YAML defines Kubernetes Service object.                                                                                                                           |
| 4    | Name of the Gluster Service. The endpoints name must match the service name. If the endpoints was created in a namespace, then the service must also be created in the same namespace. |
| 5    | Namespace of the application which needs to use gluster pv                                                                                                                             |
| 8    | The port should match the same port used in the endpoints.                                                                                                                             |

### Persistent Volumes

At this time, each Gluster volume requires a corresponding persistent
volume to be created in Kubernetes, so that the applications can claim
and use them.

**sample-app-pv.yaml**

``` js
apiVersion: v1
kind: PersistentVolume
metadata:
  name: sample-pv1
  labels:
    app: sample-app
spec:
  capacity:
    storage: 10Gi
  accessModes:
  - ReadWriteOnce
  glusterfs:
    endpoints: glusterfs-cluster
    path: /data-volume1
    readOnly: false
  persistentVolumeReclaimPolicy: Retain
```

| Line | Explanation                                                                                                        |
|------|--------------------------------------------------------------------------------------------------------------------|
| 2    | Identifies that this YAML file defines Kubernetes Persistent Volume Object                                         |
| 4    | Name of the PV                                                                                                     |
| 6    | Label for the PV (Volume Claims can be done on this basis)                                                         |
| 9    | Storage allocated to this PV                                                                                       |
| 10   | *accessModes* are used as labels to match a PV and a PVC. They currently do not define any form of access control. |
| 12   | Must be "glusterfs" to enable Kubernetes to use glusterfs plugin to provision the PV                               |
| 13   | Endpoints must be provided with the value as the name of the Gluster Service created earlier                       |
| 14   | Path must be mentioned as "/&lt;gluster-volume-name&gt;", as created using gluster volume commands                 |
| 15   | Boolean read only flag to define the access type of the volume                                                     |

Sample config for the application that needs to claim the gluster
volume. match labels in volumeClaimTemplates dictates which pv is
expected to the used

**sample-app-deployment.yaml**

``` js
apiVersion: "apps/v1beta1"
kind: StatefulSet
metadata: 
  name: adf-cassandra 
  namespace: com-att-ocnp-mgmt 
spec: 
  serviceName: adf-cassandra 
  replicas: 1
  template: 
    metadata: 
      annotations: 
        pod.alpha.kubernetes.io/initialized: "true"
      labels: 
        app: adf-cassandra 
        version: 1.0.0
    spec: 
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
          storage: 50Gi
      selector:
        matchLabels:
          app: adf-cassandra
```

| Line | Explanation                                    |
|------|------------------------------------------------|
| 112  | label of the volume that's expected to be used |
