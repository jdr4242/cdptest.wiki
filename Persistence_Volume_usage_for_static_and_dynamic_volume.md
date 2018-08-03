# Persistence Volume usage for static and dynamic volume

## Static Volume Usage

In a Kubernetes cluster, where heketi is not available a request needs
to be submitted to for Cluster owner to provision a persistence volume
that can be used by the application. Once the persistence volume is
provisioned, containers using these persistence volumes will be able to
start. Statefulset or PVC config of the application needs to include
persistence volume details like pv label, pv size and access mode.

Sample volumeClaimTemplate for Statefulset using static persistence
volume

**volumeClaimTemplate for statefulset**  Expand source

``` text
  volumeClaimTemplates:
  - metadata:
      name: $CLAIM_NAME
    spec:
      accessModes:
      - ReadWriteOnce
      resources:
        requests:
          storage: $STORAGE (use the same value as the volumes were created)
      selector:
        matchLabels:
          app: $VOLUMELABEL
# where $CLAIM_NAME should match the name given under volumeMount section, $STORAGE should be same as requested PV size and $VOLUMELABEL should match pv label
# metadata section needs to be repeated for each volumeMount.
```

Sample PersistenceVolumeClaim using static persistence volume

**PVC template to be used for deployments like mysql,mariadb**  Expand
source

``` text
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
 name: $PVC_NAME
spec:
 accessModes:
  - ReadWriteOnce
 resources:
   requests:
     storage: $STORAGE
 selector:
   matchLabels:
     app: $VOLUMELABEL
# where $PVC_NAME is the claim name, $STORAGE should be same as requested PV size and $VOLUMELABEL should match pv label
```

## Dynamic Volume Usage

In a Kubernetes cluster, where heketi is available, PV will be
dynamically created when a PVC is created i.e. for statefulset
application once the statefulset is deployed PV and PVC will created
automatically before pod is created. For other mode of deployments like
Deployment or ReplicaSet, PersistenceVolumeClaim needs to be created by
the application. PersistenceVolume will be created automatically when
PersistenceVolumeClaim is deployed.Statefulset or PVC config of the
application needs to include storage annotation.

Sample volumeClaimTemplate for Statefulset using dynamic persistence
volume

**volumeClaimTemplate for statefulset**  Expand source

``` text
  volumeClaimTemplates:
  - metadata:
      name: $CLAIM_NAME
       annotations: volume.beta.kubernetes.io/storage-class: heketi-non-replicate
    spec:
      accessModes:
      - ReadWriteOnce
      resources:
        requests:
          storage: $STORAGE (use the same value as the volumes were created)
# where $CLAIM_NAME should match the name given under volumeMount section, $STORAGE should be same as requested PV size and $VOLUMELABEL should match pv label
# metadata section needs to be repeated for each volumeMount.
#For replicated volume, use heketi-replicate storage class
```

Sample PersistenceVolumeClaim which needs replicated PersistenceVolume -
this is suitable for mysql, mariadb

**PVC template to be used for deployments like mysql,mariadb**  Expand
source

``` text
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
 name: $PVC_NAME
 annotations:
   volume.beta.kubernetes.io/storage-class: heketi-replicate
spec:
 accessModes:
  - ReadWriteOnce
 resources:
   requests:
     storage: $STORAGE
```

Sample PersistenceVolumeClaim which does not want replicated
PersistenceVolume

**PVC template to be used for deployments askign for non-replicated
volume**  Expand source

``` text
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
 name: $PVC_NAME
 annotations:
   volume.beta.kubernetes.io/storage-class: heketi-non-replicate
spec:
 accessModes:
  - ReadWriteOnce
 resources:
   requests:
     storage: $STORAGE
```

## Seed changes to support both static and dynamic volume

volumeClaimTemplates section in Statefulset yaml will be slightly
different for static and dynamic volume.

seeds should maintain2 stateulset yaml template for these scenarios..

Introduce following new input params to apply respective statefulset
yaml based on storage type.

VOLUME\_TYPE, valid values would be STATIC/DYNAMIC. Default should be
STATIC.

REPLICATED\_VOLUME, valid valued would be Yes/no. Default should be Yes

For VOLUME\_TYPE=STATIC volumeClaimTemplates should include following
selector. selector will be in the same label as resources.

**volumeClaimTemplate for statefulset**  Expand source

``` text
 selector:
   matchLabels:
     app: $VOLUMELABEL
```

For VOLUME\_TYPE=DYNAMIC, REPLICATED\_VOLUME also should be required.

For VOLUME\_TYPE=DYNAMIC and REPLICATED\_VOLUME=Yes following storage
annotation needs to be added under metadata in the same label as name

**PVC template to be used for deployments like mysql,mariadb**  Expand
source

``` text
 annotations:
   volume.beta.kubernetes.io/storage-class: heketi-replicate
```

For VOLUME\_TYPE=DYNAMIC and REPLICATED\_VOLUME=No following storage
annotation needs to be added under metadata in the same label as name

**PVC template to be used for deployments like mysql,mariadb**  Expand
source

``` text
 annotations:
   volume.beta.kubernetes.io/storage-class: heketi-non-replicate
```

  
