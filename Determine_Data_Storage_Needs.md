# Determine Data Storage Needs

Most services will have some sort of database and data storage needs.  
Before you code your service, you’ll likely need to evaluate and choose
the types and technologies you need.

# 1 Database Types and Provisioning

## Introduction

When selecting Database for your micro Service, remember a few good
rules of thumb.

### Start with the need in mind

Unpredictable queries are almost always the root cause of database
performance problems. If no one queried your database, then your
performance metrics would be great. To make unpredictable queries
predictable you need to take as much on-the-fly computation out of the
system as you can.

To do that, you have to anticipate what your users will ask for and have
it ready (or as close to ready as possible) ahead of time. If you can
consistently have those answers ready, then consider a database with
semantics to match.

### Choose the right data model

Each database is built for its own unique type of workload. Its authors
have made intentional trade-offs to make their database good at some
things while sacrificing flexibility or performance in other categories.

When you start with the end in mind and have a good notion of how users
will access your data will, you should be able to pick a database that
best matches that pattern.

### Remember that disks are fast—and memory is faster

Networks get faster every day. The key to building performance services
involving disk access is reading from the disk in a predictable way.

That said, memory is much faster than disk—but also really, really
expensive. If you have a small data set, then serving data out of memory
will give you significant performance improvements. However, if choosing
in-memory caches for performance reasons, consider using another
disk-based persistence as a backing map. Without this, if you lose data
in memory-cache, it can still be served frompersistent storage.

### Consider both reads and writes

Data isn’t actually useful unless it’s in a database. Too often,
engineers forget about the process of loading data and end up with
performance bottlenecks; the database is so busy servicing writes that
it can’t service reads.

The good news is that you can predict writes much better than you can
reads. In most cases, you’re better off issuing writes in large,
infrequent batches than trying to do many small, frequent writes.
Another effective strategy is to use a queue to buffer writes as a
mechanism for throttling throughput.  
  

**Need to scale**

A database world often bases horizontal-scaling on data partitioning,
i.e. each node contains only part of the data. In vertical-scaling, the
data resides on a single node, and scaling occurs through multi-core,
i.e. spreading the load between that machine's CPU and RAM resources.

With horizontal-scaling, it's often easier to scale dynamically by
adding more machines into the existing pool, while a single machine's
capacity often limits vertical-scaling. Scaling beyond that capacity
often involves downtime and comes with an upper limit.

### RDBMS or NoSQL

The decision to select a traditional RDBMS (Relational DataBase
Management System) or a non-traditional NoSQL system is critical in
creating a customer-driven system, as it impacts the performance, data
storage and operation of everything that occurs in interactions with
your consumers. Each of the database types listed below has specific
strengths and weaknesses that lend themselves best to particular tasks.
For instance, a **General Purpose Database** that supports
[ACID](https://en.wikipedia.org/wiki/ACID) design would best serve a
transactional system built for order processing, but a system that
doesn't support things like
[Atomicity](https://en.wikipedia.org/wiki/Atomicity_%28database_systems%29)
and
[Consistency](https://en.wikipedia.org/wiki/Consistency_%28database_systems%29)
would not.

**Distributed Table-Oriented Databases** that can handle large data
loads and operations while allowing for distributed placement (e.g.
geographical affinity) have better solutions for large fault-tolerant
data sets or ones that can survive with "[eventual
consistency](https://en.wikipedia.org/wiki/Eventual_consistency)" (like
a metrics database). **Massive Parallel Processing Databases** can
handle processing and analyzing large data sets for results unavailable
in real time, while **Key-Value Databases** can handle smaller sets that
must prioritize speed.

One important thing to keep in mind is the [CAP
Theorem](https://en.wikipedia.org/wiki/CAP_theorem), which will help
guide your database selection as seen here ([full
link](http://blog.nahurst.com/visual-guide-to-nosql-systems)):

![](https://phaven-prod.s3.amazonaws.com/files/image_part/asset/607361/CausfGVcU2tskB-TR5b8CMm8Keg/large_media_httpfarm5static_mevIk.png)

## Databases to consider

Now that you know the key considerations for selecting a database, see
the following categories and vendors to get started.

### General purpose databases

**Examples:** [Postgres](http://www.postgresql.org/),
[MySQL](https://www.mysql.com/), [MongoDB](https://www.mongodb.org/),
[MSSQL](https://www.microsoft.com/en-us/server-cloud/products/sql-server/)

These databases,mostly relational (excep MongoDB), work well serving
small to large-sized data sets in a high-throughput environment with
multiple query patterns. They all support some type of secondary
indexing as well, making it easy to add new methods for accessing your
data quickly.

Note that this type of database can be problematic for very large data
sets, or for workloads distributed across multiple machines (except for
MongoDB, which natively supports clustering—[but somewhat complex
architecture
pattern](https://docs.mongodb.org/manual/core/sharded-cluster-architectures-production/)).

### Distributed table-oriented databases

**Examples:** [Cassandra](http://cassandra.apache.org/),
[DynamoDB](https://aws.amazon.com/dynamodb),
[HBase](https://hbase.apache.org/),
[BigTable](https://cloud.google.com/bigtable/)

Unlike their relational cousins, these databases forego certain features
to make it possible to scale out across a cluster. Each has its own set
of tradeoffs and features, so investigate them individually.

### Key-value databases

**Examples:**
[Redis,](http://redis.io/)[Riak](http://basho.com/products/riak-kv/),
[S3](https://aws.amazon.com/s3/),
[SimpleDB](https://aws.amazon.com/simpledb/)

These databases are best suited for when you know exactly what data you
want to look up. Even though some of them support secondary indexes, you
should consider them in the context of being key-value only.

The main considerations in this category will be level of scale and
[read
consistency](https://en.wikipedia.org/wiki/Consistency_%28database_systems%29).
Redis, while highly consistent, can’t handle very large data sets.
Alternately, Riak can scale out to whatever your ops team can handle,
but sometimes it takes a bit before you can read what you just wrote.

### Massive Parallel processing(MPP) databases

**Examples:** [Impala](http://impala.io/),
[SparkSQL](http://spark.apache.org/sql/),
[BigQuery](https://cloud.google.com/bigquery/),
[Redshift](https://aws.amazon.com/redshift/),
[Hive](https://hive.apache.org/), [Presto](https://prestodb.io/)

Traditionally, MPP databases have deployed when in-house analyst teams
need the ability to slice-and-dice (very, very large) data sets at will.
Concurrent reads to these types of databases are very limited.

# 2 Flat Storage Types and Provisioning

## Introduction to Persistent Volumes

A Kubernetes feature called a Persistent Volume (PV) allows Kubernetes
to offer persistent storage to pods based on their claim for the
storage. This is useful because the pod's ephemeral file system loses
anything written to it when it stops or fails. A PV appears as another
disk volume available to the pod's file system that remains when the pod
stops. If the pod restarts, the volume reconnects, making it available
to the pod again, even if it starts on a different node in the cluster.

The Kubernetes cluster administrator has to define a persistent volume;
they give it a name and a size, and assign labels or tags to identify
it. Then a developer creating a microService defines a PVC (persistent
volume claim) in their pod that specifies the same tags, size, etc. When
they deploy the pod, K8s uses the claim's information to match and link
to an existing PV. You can think of it as turning in a claim ticket for
an item at a pickup window. You turn in your ticket (PVC) and receive
the item that matches its description (PV). We'll describe these further
in the following paragraphs.

A pod connects to a PV in two parts. First, the Persistent Volume
itself, defines some amount of storage that the pods can use. The
administrator can assign the PV to a specific storage class, with labels
to identify its use and settings to tell K8s how to manage the volume.
The storage location, also configurable, can go on disks attached to the
cluster nodes or accessed over a network-attached file system. When
using the network-attached system, CDP will use the Gluster FS
open-source implementation. (Gluster is a file system that admin can
install on PVs.)

The second part, persistent volume claim (PVC), is a definition from the
pod that specifies storage needs, access modes, and selectors. When the
pod starts, the PVC can find the PV that matches the size and selectors
specified. The PVC is referenced in the "Volume" element of the pod
definition.

The PV is a cluster resource defined within Kubernetes. The PVC, defined
within the POD, identifies the pod's need for storage. When the pod
starts, the PVC and PV are bound together and the PV is mounted for the
POD as a filesystem. The PV and PVC determine the access mode. Look for
a detailed discussion of this Kubernetes feature on the [Kubernetes
Concepts](https://kubernetes.io/docs/concepts/)web site, in the
[Persistent
Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)article.

### Storage terms

-   Brick: GlusterFS's basic unit of storage, represented by an
        export directory on a server in the trusted storage pool.
-   Volume: A logical collection of bricks. Most Gluster Storage
        management operations happen on the volume.
-   Cluster/Storage Pool: A trusted pool of linked computers working
        together, resembling a single computing resource.

### Storage provisioning steps for nodes without raw storage

-   Gluster Deployment (Performed by T2 using Blueprint)

        • GlusterFS deployed (as daemon set) on all nodes

        • 10 bricks created on every node  
          

-   PV creation (Performed by T2 using Jenkins job)

        • Identifies available bricks

        • Creates PVC specifying sequence of bricks & PV size

        • Creates a Gluster service and endpoint in the namespace

        • Hands over PV name and label  
          

-   Consumption
        • Statefulset
        • Deployment yaml contains volumeMount (mount path) volumeclaim
        template volumeclaim template (PV label and PV size)

        • At container start, K8s creates PVC (Persistent Volume Claim)
        and binds to PV, then mounts the directory on to the bricks

        • When the container goes down, PV and PVC remain as-is. When
        the container comes back, it will use the same PVC.

        • Deployment/Replica set

        • App owner creates PVC using storage annotation. Heketi will
        create PV and then K8s will bind the PVC to the PV. (*Heketi*
        provides a RESTful management interface you can use to manage
        the life cycle of GlusterFS volumes. source:
        [Github.com](http://Github.com))

        • Deployment yaml contains volumeMount (mount path) volumeclaim
        template (PVC name).

        • At container start, K8s mounts the directory onto the path
        provided in PV.

        • When container goes down, PV and PVC remain as-is; When it
        comes back, they will use the same PVC.

### Storage provisioning steps for nodes with raw storage

-   Cluster Deployment (Performed by T2 using Blueprint)  
        • GlusterFS deployed (as daemon set) on all nodes

        • Heketi deployed as a deployment (in turn as a replica-set)
        that ensures at least one pod is always running in the
        cluster.  
        • Available Disks loaded to Heketi  
        • 2 storage classes created – non-replicated and replicated
        (RF=2)  
          
    -   Consumption

• Statefulset

• Deployment yaml contains volumeMount (mount path) volumeclaim template
volumeclaim template (storage annotation and PV size)

• At container start, Heketi creates PV, K8s creates PVC and binds the
PVC to PV, and then mounts the directory on to the bricks

• When the container goes down, PV and PVC remain as-is. When it comes
back, it will use the same PVC

• Deployment/Replica set

• App owner creates PVC using storage annotation. Heketi will create PV
and then K8s will bind the PVC to the PV

• Deployment yaml contains volumeMount (mount path) volumeclaim template
(PVC name)

• At container start, K8s mounts the directory on to the bricks

• When the container goes down, PV and PVC remain as-is; when it comes
back it will use the same PVC  
  

**Sample PV Definition**

**Statefulset**

``` java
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
        image: "zlp11313.vci.att.com:5100/com.att.adf/casspaas:3.0.5-001" 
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
        # - name: CASSANDRA_GC_STDOUT 
        #  value: "true" 
        volumeMounts: 
        - name: cassandra 
          mountPath: /var
          # Use following node selector when host volume is used
          nodeSelector: {
            "kubernetes.io/hostname": "node-1,node-2",
          } 
  volumeClaimTemplates:
  - metadata:
      name: cassandra
    spec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 5Gi
      selector:
        matchLabels:
          cassandra: adf-cassandra
```

### Sample PV Claim (PVC)

**PVC**

``` java
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  labels:
    name: mariadb-sm
  name: mysql-base-claim
  namespace: com-att-dbaas
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  selector:
    matchLabels:
      app: mariadb-sm
  volumeName: mysql-base
```

### Sample POD Definition using the PVC

**Deployment**

``` java
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: mariadb-sm
  labels:
    app: mariadb-sm
  namespace: com-att-dbaas
spec:
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: mariadb-sm
    spec:
      containers:
      - image: zlp11313.vci.att.com:5300/com.att.dbaas/mariadb:10.2.6-att
        name: mariadb-sm
        env:
        - name: MYSQL_USER
          value: appuser
        - name: MYSQL_DATABASE
          value: appdb
        - name: MYSQL_PASSWORD
          value: AppPass123
        ports:
        - containerPort: 3306
          protocol: TCP
        volumeMounts:
        - mountPath: /opt/app/mysql
          name: mysql-base
      volumes:
      - name: mysql-base
        persistentVolumeClaim:
          claimName: mysql-base-claim
```

# 3 Bad Practices

While deploying a stateful application, avoid following bad practices:

-   Using ReadwriteMany Persistent Volume(PV)
-   Using one Persistent Volume(PV) for all mounted path.
-   Use separate PV for every mount path.
-   Ex: For Cassandra, use a separate volume for commitlog,
            data, backup and saved caches. For mysql use separate PV for
            backup, data, log, iblogs, binlogs
-   Keeping application logs in persistent volume

# 4 - Request Capacity Needs

Evaluate the demand and projected capacity that the microService will
require. You’ll need this to request the right amount of resources from
the runtime environment(s) that will host it. You can request the
capacity your cluster administrator or support team.
