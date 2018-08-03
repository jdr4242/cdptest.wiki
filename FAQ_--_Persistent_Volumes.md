# FAQ -- Persistent Volumes

This page intends to provide most commonly asked questions related to
usage of Persistent Volumes in a Kubernetes cluster.

-   [Introduction](#FAQ--PersistentVolumes-external-Introduction)
-   [Lifecycle of a volume and
    claim](#FAQ--PersistentVolumes-external-Lifecycleofavolumeandclaim)
    -   [Provisioning](#FAQ--PersistentVolumes-external-Provisioning)
        -   [Static](#FAQ--PersistentVolumes-external-Static)
        -   [Dynamic](#FAQ--PersistentVolumes-external-Dynamic)
        -   [Binding](#FAQ--PersistentVolumes-external-Binding)
    -   [Using](#FAQ--PersistentVolumes-external-Using)
    -   [Reclaiming](#FAQ--PersistentVolumes-external-Reclaiming)
    -   [Q&A](#FAQ--PersistentVolumes-external-Q&A)
-   [Heketi CLI
    Commands](#FAQ--PersistentVolumes-external-HeketiCLICommands)

<a id="FAQ--PersistentVolumes-external-Introduction"></a>

## Introduction

A PersistentVolume (PV) is a piece of storage in the cluster that has
been provisioned by an administrator. It is a resource in the cluster
just like a node is a cluster resource. PVs are volume plugins like
Volumes, but have a lifecycle independent of any individual pod that
uses the PV.

A PersistentVolumeClaim (PVC) is a request for storage by a user. It is
similar to a pod. Pods consume node resources and PVCs consume PV
resources. Pods can request specific levels of resources (CPU and
Memory). Claims can request specific size and access modes (e.g., can be
mounted once read/write or many times read-only).

StorageClass allows a user to consume abstract storage resources,
without exposing users to the details of how those volumes are
implemented.

<a id="FAQ--PersistentVolumes-external-Lifecycleofavolumeandclaim"></a>

## Lifecycle of a volume and claim

PVs are resources in the cluster. PVCs are requests for those resources
and also act as claim checks to the resource. The interaction between
PVs and PVCs follows this lifecycle:

<a id="FAQ--PersistentVolumes-external-Provisioning"></a>

### Provisioning

There are two ways PVs may be provisioned: statically or dynamically.

<a id="FAQ--PersistentVolumes-external-Static"></a>

#### Static

A cluster administrator creates a number of PVs. They carry the details
of the real storage which is available for use by cluster users. They
exist in the Kubernetes API and are available for consumption.

<a id="FAQ--PersistentVolumes-external-Dynamic"></a>

#### Dynamic

This provisioning is based on StorageClasses: the PVC must request a
[storage
class](https://kubernetes.io/docs/concepts/storage/storage-classes/) and
the administrator must have created and configured that class in order
for dynamic provisioning to occur.

In CDP we use Heketi for dynamic volume provisioning.

Heketi is an Opensource project which provides a RESTful management
interface to manage the life cycle of GlusterFS volumes.

<a id="FAQ--PersistentVolumes-external-Binding"></a>

#### Binding

A user creates, or has already created in the case of dynamic
provisioning, a PersistentVolumeClaim with a specific amount of storage
requested and with certain access modes. A control loop in the master
watches for new PVCs, finds a matching PV (if possible), and binds them
together. If a PV was dynamically provisioned for a new PVC, the loop
will always bind that PV to the PVC. Otherwise, the user will always get
at least what they asked for, but the volume may be in excess of what
was requested. Once bound, PersistentVolumeClaim binds are exclusive,
regardless of how they were bound. A PVC to PV binding is a one-to-one
mapping.

Claims will remain unbound indefinitely if a matching volume does not
exist. Claims will be bound as matching volumes become available. For
example, a cluster provisioned with many 50Gi PVs would not match a PVC
requesting 100Gi. The PVC can be bound when a 100Gi PV is added to the
cluster

<a id="FAQ--PersistentVolumes-external-Using"></a>

### Using

Pods use claims as volumes. The cluster inspects the claim to find the
bound volume and mounts that volume for a pod. Once a user has a claim
and that claim is bound, the bound PV belongs to the user.

<a id="FAQ--PersistentVolumes-external-Reclaiming"></a>

### Reclaiming

When a user is done with their volume, they can delete the PVC objects
which allows reclamation of the resource. Once the claim is deleted PV
goes to Released state in which case it can't be bound to any claim.
Cluster administrator can re-purpose the PV – make it available using
kubectl operation– removing the claim details and changing status or
delete it if no longer required

<a id="FAQ--PersistentVolumes-external-Q&amp;A"></a>

### Q&A

![](images/icons/grey_arrow_down.png)How can I
see my PVs

-   PVs are cluster level resource. Static PVs are created by cluster
    admin and until an application's claim has bound to the PV,
    application owner can't see the PV. Cluster admin will be able to
    look up PVs by label
-   Once PVC has bound to the PV, application owner can describe the PVC
    and identify the PV .

**Find PV by label**

``` bash
# Command with an example response
$ kubectl get pv -l app=storm-zk-pv
NAME                   CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS    CLAIM                                                                             STORAGECLASS   REASON    AGE
storm-zookeeper-pv-1   5Gi        RWO            Retain           Bound     com-att-adf/storm1766-07-zookeeper-datadir-storm1766-07-zookeeper-statefulset-2                            51d
storm-zookeeper-pv-2   5Gi        RWO            Retain           Bound     com-att-adf/storm1766-07-zookeeper-datadir-storm1766-07-zookeeper-statefulset-1                            51d
storm-zookeeper-pv-3   5Gi        RWO            Retain           Bound     com-att-adf/storm1766-07-zookeeper-datadir-storm1766-07-zookeeper-statefulset-0                            51d
```

**Find PV for a PVC**

``` bash
# Command with an example response
$ kubectl get pvc storm1766-07-zookeeper-datadir-storm1766-07-zookeeper-statefulset-0 -n com-att-adf
NAME                                                                  STATUS    VOLUME                 CAPACITY   ACCESS MODES   STORAGECLASS   AGE
storm1766-07-zookeeper-datadir-storm1766-07-zookeeper-statefulset-0   Bound     storm-zookeeper-pv-3   5Gi        RWO                           51d
```

![](images/icons/grey_arrow_down.png)How can I
claim my PVs

-   A PersistentVolumeClaim (PVC) is a request for storage by a user. It
    is similar to a pod. Pods consume node resources and PVCs consume PV
    resources.
-   PVC for Statefulset is created by Kubernetes when first time a pod
    is created out of that Statefulset. Statefulset yaml needs to
    include volumeClaimTemplate specifying pv details like label, size
    and access type
-   PVC for Deployment/ReplicaSet has to be created by user. PVC yaml
    needs to include volumeClaimTemplate specifying pv details like
    label, size and access typeRefer to sample PV template yaml  
    .

**Sample Statefulset yaml with volumeClaimTemplate**  Expand source

``` bash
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

**PVC template**  Expand source

``` bash
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-base-claim
  namespace: com-att-adf
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  selector:
    matchLabels:
      app: mariadb-sm
```

![](images/icons/grey_arrow_down.png)How can I
reclaim my PV

-   Deleting a PVC to release a PV is not recommended if application
    wants to reuse the same PV. Once a PVC is deleted PV will go to
    Released state. To make the PV reusable by the same client Cluster
    administrator has to be engaged .

![](images/icons/grey_arrow_down.png)How can I
cleanup my PV

-   Application owner should be able to cleanup it's own PV through
    application's container. Login to the container and cd to the mount
    path. Deletes/modifications can be done directly from the mount
    path.
-   If the application is not running and PV needs to be cleaned up in
    order to start the application then cluster admin needs to be
    contacted to perform cleanup
-   For data cleanup in development/poc env, application can change the
    docker image to `nginx`:latest temporarily. This will allow
    container to start and cleanup can be done from it's mount path.
    This approach is not recommended for Production

![](images/icons/grey_arrow_down.png)How can I
increase my persistence volume limit

Persistence volume limit can be increased by cluster admin whenever
required. Following gluster command needs to be executed from any
gluster container in the cluster  
*gluster volume quota $volume limit-usage / $new-limit*  
*gluster volume quota$volume list /*

![](images/icons/grey_arrow_down.png)What are the
pre-requisites that need to be looked for, before deploying heketi?

-   All nodes of the cluster must have gluster client utilities
    installed
-   Raw disks are available on the storage nodes of the cluster. Heketi
    uses raw disks to format and partition raw disks dynamically, based
    on the requests received from applications for persistent storage.
-   The raw disks must not be mounted already.

**Command to check for client utitlities**

``` bash
# Command with an example response
$ rpm -aq | grep gluster
glusterfs-libs-3.7.1-16.0.1.el7.centos.x86_64
glusterfs-api-3.7.1-16.0.1.el7.centos.x86_64
glusterfs-client-xlators-3.7.1-16.0.1.el7.centos.x86_64
glusterfs-fuse-3.7.1-16.0.1.el7.centos.x86_64
glusterfs-3.7.1-16.0.1.el7.centos.x86_64
```

**Command to check for raw disks**

``` bash
# Device list can be obtained through this command. Make sure the usable disks are not mounted (e.g. /dev/vdb)
$ lsblk
NAME     MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
vda      253:0    0   80G  0 disk
├─vda1   253:1    0  512M  0 part /boot
├─vda2   253:2    0    8G  0 part [SWAP]
└─vda3   253:3    0 71.5G  0 part /
vdb      253:16   0  160G  0 disk 
```

![](images/icons/grey_arrow_down.png)I have a
kubernetes cluster to be used for application deployment. Can I use
heketi?

To be able to use heketi for storage requirements, the following must
already be available on the cluster:

-   glusterfs daemonset in com-att-ocnp-mgmt namespace (glusterfs pods
    running on all nodes)
-   heketi deploymentin com-att-ocnp-mgmt namespace (heketi pod running
    on one node)
-   storage classes for claiming dynamically provisioned volumes

``` java
# must return a gluster daemonset
$ kubectl -n com-att-ocnp-mgmt get ds glusterfs

# must return heketi deployment
$ kubectl -n com-att-ocnp-mgmt get deploy heketi

# must return glusterfs pods with STATUS column as 'Running' and READY column as '1/1' on all nodes of the cluster
$ kubectl -n com-att-ocnp-mgmt get po | grep glusterfs

# must return one heketi pod with STATUS column as 'Running' and READY column as '1/1' 
$ kubectl -n com-att-ocnp-mgmt get po | grep heketi

# must return storage classes available in the cluster for applications to use for dynamic volume provisioning
$ kubectl get storageclass
```

![](images/icons/grey_arrow_down.png)How do I
install heketi?

**Heketi** gets installed by default on the kubernetes clusters managed
by CDP.

![](images/icons/grey_arrow_down.png)I already
have GlusterFS installed on my cluster. Can I deploy heketi as well?

Yes. Heketi uses glusterfs as an underlying volume provisioning system.
Actual volumes are created by GlusterFS, Heketi is just an interface for
Kubernetes to interact with GlusterFS using configurations and no manual
activity at all.

![](images/icons/grey_arrow_down.png)Is Heketi
secure?

Yes. Heketi is deployed with security by default. As Heketi provides a
rest based interface, outsiders cannot invoke rest APIs exposed by
Heketi without knowing heketi secret. To more about the kubernetes
secret used by Heketi, check with the system admins (T2/T3 teams). See
Heketi CLI commands to know more about how to access heketi service.

![](images/icons/grey_arrow_down.png)How do I
check heketi logs?

Heketi logs are written onto standard output. That means the following
command can display the heketi logs on the console itself.

``` java
$ kubectl -n com-att-ocnp-mgmt logs <heketi-pod-name>
```

Additionally, if configured, ELK can also display heketi logs.

![](images/icons/grey_arrow_down.png)How do I add
new storage node to a cluster?

Addition of new nodes needs to be done by editing the topology config
map. Make sure new nodes are added at the end of the topology json.
After the config map is edited, heketi pod needs to be manually
restarted.

**Example of topology config map**

``` bash
apiVersion: v1 
kind: ConfigMap 
metadata: 
  name: heketi-topology
  namespace: com-att-ocnp-mgmt
  labels: 
    glusterfs: heketi-topology
    heketi: topology
data: 
  topology.json: |-
    {
      "clusters": [{
          "nodes": [

            { "node": { "hostnames": { "manage": [ "node1-hostname" ], "storage": [ "node1-ip" ] }, "zone": 1 },
              "devices": [ "device" ]
            },
            { "node": { "hostnames": { "manage": [ "node2-hostname" ], "storage": [ "node2-ip" ] }, "zone": 1 },
              "devices": [ "device" ]
            },
            { "node": { "hostnames": { "manage": [ "node3-hostname" ], "storage": [ "node3-ip" ] }, "zone": 1 },
              "devices": [ "device" ]
            }
          ]
        }]
    }
```

``` java
# sequence of commands to update the topology when new nodes are added
# edit the config map (heketi-topology.yaml) to add the new nodes at the end
$ kubectl -n com-att-ocnp-mgmt replace -f heketi-topology.yaml
$ kubectl -n com-att-ocnp-mgmt delete <heketi-pod-name>

# the current heketi pod will be deleted, and kubernetes should schedule new heketi pod in one of the nodes of the cluster
# as soon as new heketi pod starts up, the topology is automatically loaded and new nodes will be available for use immediately
```

See Using Heketi CLI commands to verify if the new nodes were added to
heketi

![](images/icons/grey_arrow_down.png)How do I
remove unused nodes/storage from a cluster?

Updating topology config map to remove the nodes will not remove the
nodes from the heketi configuration. Removal of nodes needs to be done
by issuing heketi-cli commands.

See Using Heketi CLI commands to verify if the new nodes were added to
heketi

![](images/icons/grey_arrow_down.png)Heketi is
getting deployed, but the pod is not ready yet. Can my application still
claim volumes?

Yes, the PVC created by the application will be in pending state till
the time heketi pod comes up to running state. As soon as heketi pod
comes to running state, it starts serving the requests and the PVC will
be fulfilled.

![](images/icons/grey_arrow_down.png)Heketi pod
is restarting, do I have any impact on existing/new volumes?

No. Once the volume is created and is claimed successfully by the
application, there is no dependency on heketi pod for the application to
use its volume. However, new requests will only be honoured after the
heketi pod comes up into running state.

![](images/icons/grey_arrow_down.png)How to find
out if my cluster has heketi managed storage?

Refer to the question: "I have a kubernetes cluster to be used for
application deployment. Can I use heketi?"

![](images/icons/grey_arrow_down.png)What changes
do I make to my application deployment config to claim volumes in a
cluster that has only GlusterFS installed?

In a Kubernetes cluster where only GlusterFS is installed (and heketi is
not installed), a request needs to be submitted to T2/T3 teams to
manually provision a gluster volume that can be used by the application.
Once the gluster volume is provisioned, PVC config of the application
needs to be modified to be able to use the volume.

**Sample PVC config for gluster volumes**

``` js
# Modify application pods to use the gluster volumes
# Include the following in the statefulset yaml, for each volumeMount that needs a gluster volume.
  volumeClaimTemplates:
  - metadata:
      name: <name as given under volumeMounts section)
    spec:
      accessModes:
      - ReadWriteOnce
      resources:
        requests:
          storage: $STORAGE (use the same value as the volumes were created)
      selector:
        matchLabels:
          app: $VOLUMELABEL (use the same as used when volumes were created)
```

![](images/icons/grey_arrow_down.png)What changes
do I make to my application deployment config to claim volumes in a
cluster that has Heketi installed?

PVC config of the application must specify the required storage class to
claim volumes in a cluster where heketi manages the storage.

**Sample PVC to be used for deployment with single replica like
mysql,mariadb**

``` js
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
 name: _PVC_NAME_
 annotations:
   volume.beta.kubernetes.io/storage-class: heketi-replicate
spec:
 accessModes:
  - ReadWriteOnce
 resources:
   requests:
     storage: _STORAGE_
```

**Sample PVC to be used for statefulset with multiple replicas like
cassandra, mongo**

``` js
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
 name: _PVC_NAME_
 annotations:
   volume.beta.kubernetes.io/storage-class: heketi-non-replicate
spec:
 accessModes:
  - ReadWriteOnce
 resources:
   requests:
     storage: _STORAGE_
```

``` java
Once the pvc is created:
$ kubectl get pv
NAME                                       CAPACITY   ACCESSMODES   RECLAIMPOLICY   STATUS    CLAIM                                STORAGECLASS                     REASON    AGE
pvc-3f05c00c-7e1f-11e7-bd4f-fa163eaf09e7   50Gi       RWO           Delete          Bound     default/heketi-pvc-50gi              heketi-storage-class                       2s
pvc-3f0d6fcc-7e1f-11e7-bd4f-fa163eaf09e7   50Gi       RWO           Delete          Bound     default/heketi-pvc-replicated-50gi   heketi-storage-class-replicate             2s
 
$ kubectl get pvc -o wide
NAME                         STATUS    VOLUME                                     CAPACITY   ACCESSMODES   STORAGECLASS                     AGE
heketi-pvc-50gi              Bound     pvc-3f05c00c-7e1f-11e7-bd4f-fa163eaf09e7   50Gi       RWO           heketi-storage-class             41s
heketi-pvc-replicated-50gi   Bound     pvc-3f0d6fcc-7e1f-11e7-bd4f-fa163eaf09e7   50Gi       RWO           heketi-storage-class-replicate   41s
```

![](images/icons/grey_arrow_down.png)What options
do I have while requesting for storage on Heketi managed cluster?

By default, two storage classes will be available on heketi enabled
clusters.

-   Storage class for replicated volumes - Use this storage class in the
    application's pvc config if the application does not have a built-in
    mechanism of replicating its volumes and requires data with high
    availability. e.g. Databases like mysql, mariadb, etc.
-   Storage class for non-replicated volumes - Use this storage class in
    the application's pvc config if the application has built-in
    mechanism for replicating its storage, or when the application's
    data does not have high availability requirements.e.g. Databases
    like Cassandra.

![](images/icons/grey_arrow_down.png)How do I
create replicated volumes for my application?

Use the heketi storage class that provides replicated volumes

``` java
# include this annotation in pvc config
annotations:
  volume.beta.kubernetes.io/storage-class: heketi-replicate
```

![](images/icons/grey_arrow_down.png)How do I
create non-replicated volumes for my application?

Use the heketi storage class that provides non-replicated volumes

``` java
# include this annotation in pvc config
annotations:
  volume.beta.kubernetes.io/storage-class: heketi-non-replicate
```

![](images/icons/grey_arrow_down.png)How can
applications in any namespace use storage via heketi?

Without heketi, the admin has to create an endpoints and a service in
the application's namespace for the application to access the gluster
volume. With Heketi, applications in any namespace can use storage via
heketi by using storage classes; endpoints and service creation is
automatically managed.

![](images/icons/grey_arrow_down.png)I am done
using my application. What happens to the storage that my application
had claimed?

By default, the PVs created using heketi (when an application's pvc
config has heketi storage classes for replicated or non-replicated
volumes) have recycle policy as 'delete'. This means if the PVC (that
was created by the application) is deleted, the PV and the corresponding
gluster volume is also deleted. All data is lost, as soon as the PVC is
deleted.

If the application needs to be removed temporarily for any reason and a
redeployment requires the data to be available, make sure that the PVC
created by the application is not deleted. When the application is
redeployed, the same PVC will be reused.

![](images/icons/grey_arrow_down.png)I want to
remove my application from the cluster, but I want to keep the volumes
so that I can schedule a backup process after my application is
undeployed. Can I continue to keep the volumes?

Yes. The volumes can be kept even after the application is removed, even
if the application is never required to be deployed again, or a new
storage volume is required for the next deployment of the application.
The default behavior will not allow this, and hence a request to the
system admins (T2/T3 teams) needs to be submitted to change the default
behavior of the PV created.

System admins can then modify the PV using the following command to
modify the behavior of the volume

``` java
$ kubectl patch pv <pvname> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

This will make sure that the PV is not deleted, when the PVC is deleted.
If the application creates the PVC, then a new PV is created.

To get the data from the volume that is retained, use the following
command:

``` java
$ sudo mount -t glusterfs <ip_address>:vol_212f9b21c455d19a0f8009e98bb2191b /mnt/glusterfs
```

Once the data is recovered, issue the following commands to clean up

``` java
$ heketi-cli delete volume id
$ kubectl delete pv <pvname>
```

![](images/icons/grey_arrow_down.png)How do I
delete unused PVs in Kubernetes?

Unused PVs should not be available in the kubernetes cluster. This is
only possible if the recycle policy of the PVs was modified later. These
must be removed as soon as the data is retrieved from the volumes, so
that the storage space can be reused by other applications that required
storage space. Issue the following commands to remove unused PVs in
Kubernetes:

``` java
$ kubectl delete pv <pvname>
```

Issuing only this command does not remove the underlying gluster volume
and hence does not free up any space.

![](images/icons/grey_arrow_down.png)How do I
remove volumes that were created by Heketi and are not in use anymore?

Unused PVs should not be available in the kubernetes cluster. This is
only possible if the recycle policy of the PVs was modified later. These
must be removed as soon as the data is retrieved from the volumes, so
that the storage space can be reused by other applications that required
storage space. Issue the following commands to remove volumes that are
not is use anymore:

``` java
$ heketi-cli delete volume id
```

Issuing only this command will free up the space, but will not remove
Kubernete Volumes. This means that an application requiring volume may
be able to claim this volume, but will not be able to use it any more,
resulting in mount failure of the volumes in the application pod.

![](images/icons/grey_arrow_down.png)My
application pod in a cluster where heketi is managing the storage. It is
in Pending state for a long time. What could be the problem?

It is possible that the application has requested for storage that is
larger than the available space in the cluster (through the storage size
in the PVC config). Identify the name of the PVC by describing the
application pod, and describe the PVC to view its events. It should show
"No Space" if required amount of storage is not available in the
cluster.

``` java
# Describe PVC command would show events as example given below: (Output truncated for easier readability)
$ kubectl -n $APPNS describe pvc <pvc-name>
...
Events:
  FirstSeen     LastSeen        Count   From                            SubObjectPath   Type            Reason                  Message
  ---------     --------        -----   ----                            -------------   --------        ------                  -------
  1m            8s              5       persistentvolume-controller                     Warning         ProvisioningFailed      Failed to provision volume with StorageClass "heketi-non-replicate": glusterfs: create volume err: error creating volume No space.
```

<a id="FAQ--PersistentVolumes-external-HeketiCLICommands"></a>

## Heketi CLI Commands

![](images/icons/grey_arrow_down.png)Setup Heketi
CLI

Heketi CLI is included in the heketi pod. The commands can be invoked
within the pod. However, it is best to set it up on the remote node
before trying to executing it.

``` java
# Retrieve the name of the heketi pod
heketi_pod=$(kubectl -n com-att-ocnp-mgmt get pod --no-headers --show-all --selector="heketi" | awk '{print $1}')

# Heketi CLI commands are secure, and hence can be executed only using the secret
# Get the secret into a variable
secret=$(kubectl -n $NS exec -it $heketi_pod -- cat /secret/key)

# Create an alias for the heketi-cli, that can be used for all heketi-cli commands with proper arguments
alias hcli='kubectl -n $NS exec -it ${heketi_pod} -- heketi-cli -s http://localhost:8080 --user admin --secret'

# All further heketi commands can be executed using the hcli
# Make sure these commands are executed in the same shell
```

![](images/icons/grey_arrow_down.png)View
Topology

**View topology**

``` bash
$ hcli $secret topology info
```

**Sample output**

``` bash
Cluster Id: 4efadf5dcee356e867616dc0fadf7fd6

    Nodes:

        Node Id: 2402a5287c4bb34a003ec1c3ae227bb6
        State: online
        Cluster Id: 4efadf5dcee356e867616dc0fadf7fd6
        Zone: 1
        Management Hostname: ci-pdk1-ks4080-724-k8sme-1
        Storage Hostname: <ip_address>
        Devices:
                Id:13893f5d436b3e98837052cc174142f8   Name:/dev/vdb            State:online    Size (GiB):159     Used (GiB):0       Free (GiB):159     
                        Bricks:

        Node Id: b37b6f1a3f35bb3f5c99d40a405da6cd
        State: online
        Cluster Id: 4efadf5dcee356e867616dc0fadf7fd6
        Zone: 1
        Management Hostname: ci-pdk1-ks4080-724-k8sn-2
        Storage Hostname: <ip_address>
        Devices:
                Id:dcb57bbf78d3417023d684fc220a90ae   Name:/dev/vdb            State:online    Size (GiB):159     Used (GiB):0       Free (GiB):159     
                        Bricks:

        Node Id: c2931c63e2637bf4b7356a4c2b515037
        State: online
        Cluster Id: 4efadf5dcee356e867616dc0fadf7fd6
        Zone: 1
        Management Hostname: ci-pdk1-ks4080-724-k8sne-1
        Storage Hostname: <ip_address>
        Devices:
                Id:66277b42094fac029ceda1b00a15a670   Name:/dev/vdb            State:online    Size (GiB):159     Used (GiB):0       Free (GiB):159     
                        Bricks:

        Node Id: d48f6878279a3ba5bffeeada7a819d50
        State: online
        Cluster Id: 4efadf5dcee356e867616dc0fadf7fd6
        Zone: 1
        Management Hostname: ci-pdk1-ks4080-724-k8sne-2
        Storage Hostname: <ip_address>
        Devices:
                Id:15746a1659d708695947e3033f5bb867   Name:/dev/vdb            State:online    Size (GiB):159     Used (GiB):0      Free (GiB):159     
                        Bricks:

        Node Id: e8f22f7257e7e5f93715b26c4f5258ca
        State: online
        Cluster Id: 4efadf5dcee356e867616dc0fadf7fd6
        Zone: 1
        Management Hostname: ci-pdk1-ks4080-724-k8sn-1
        Storage Hostname: <ip_address>
        Devices:
                Id:d2ca9c7d1b19abef3610b1c8b42012d8   Name:/dev/vdb            State:online    Size (GiB):159     Used (GiB):0       Free (GiB):159     
                        Bricks:
```

![](images/icons/grey_arrow_down.png)Load
Topology

Topology is loaded into heketi automatically. The command below is given
only for reference purposes only.

``` java
$ hcli $secret topology load --json=topology.json
```

![](images/icons/grey_arrow_down.png)View Volumes

``` java
$ hcli $secret volume list
Id:00cb6e231800a7c669b37c135e07f5c6    Cluster:4efadf5dcee356e867616dc0fadf7fd6    Name:vol_00cb6e231800a7c669b37c135e07f5c6
Id:4e8872420b52b517ccd6f9fe09537150    Cluster:4efadf5dcee356e867616dc0fadf7fd6    Name:vol_4e8872420b52b517ccd6f9fe09537150
```

![](images/icons/grey_arrow_down.png)Remove
Devices

``` java
$ hcli $secret device delete <device-id>
```

![](images/icons/grey_arrow_down.png)Remove Nodes

``` java
$ hcli $secret node delete <node-id>
```

![](images/icons/grey_arrow_down.png)Other
operations

The following operations must be performed by updating the topology file
and loading it to heketi  

-   Add / Remove volumes
-   Add devices
-   Add nodes

NAME CAPACITY ACCESS MODES RECLAIM POLICY STATUS CLAIM STORAGECLASS
REASON AGE  
storm-zookeeper-pv-1 5Gi RWO Retain Bound
com-att-adf/storm1766-07-zookeeper-datadir-storm1766-07-zookeeper-statefulset-2
51d  
storm-zookeeper-pv-2 5Gi RWO Retain Bound
com-att-adf/storm1766-07-zookeeper-datadir-storm1766-07-zookeeper-statefulset-1
51d  
storm-zookeeper-pv-3 5Gi RWO Retain Bound
com-att-adf/storm1766-07-zookeeper-datadir-storm1766-07-zookeeper-statefulset-0
51d  
  

A PersistentVolumeClaim (PVC) is a request for storage by a user. It is
similar to a pod. Pods consume node resources and PVCs consume PV
resources. PVC Staefulset is created by Kubernetes when first time a pod
is created out of that Statefulset. Staefulset yaml template need to
include volumeClaimTemplate
