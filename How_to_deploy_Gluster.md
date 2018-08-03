# How to deploy Gluster

Caution

GlusterFS installation on CDP clusters is now carried out using the
cluster installation process.

## Quickstart

**Steps to be executed**

``` bash
## Label the nodes that will host the Gluster Pods. Replace the <nodename> with the hostname of the kubernetes node.
kubectl label nodes ${node} storagenode=glusterfs
## Note that the host storage of the nodes where GlusterFS pods are running, will be considered for volumes that can be claimed by applications.
## If a Gluster pod is not setup on one of the nodes, then the storage of that node can be considered within the pool.
## A standard label can be used in placed "storagenode=glusterfs" if necessary.

# Deploy GlusterFS pods as Daemonset
kubectl create -f glusterfs-daemonset.yaml

## Attach to first Gluster pod and execute gluster peer probe commands to for a GlusterFS Cluster
## No need to execute this from all Gluster pods
kubectl exec -it <gluster-pod-0> gluster peer probe <peer1>
 
## Attach to each Gluster pod and verify if all of them show the others as their peers
kubectl exec -it <gluster-pod> gluster peer status
```

## YAML Files

**glusterfs-daemonset.yaml**

``` js
apiVersion: extensions/v1beta1
kind: DaemonSet
metadata:
  labels:
    app: glusterfs
  name: glusterfs
  namespace: com-att-ocnp-mgmt
spec:
  template:
    metadata:
      labels:
        app: glusterfs
    spec:
      containers:
      - name: glusterfs
        image: <IMAGE_REGISTRY>:5100/com.att.adf/gluster:1.0.0
        imagePullPolicy: Always
        livenessProbe:
          exec:
            command:
            - "/bin/bash"
            - "-c"
            - systemctl status glusterd.service
          failureThreshold: 15
          periodSeconds: 25
          successThreshold: 1
          timeoutSeconds: 3
          initialDelaySeconds: 40
        readinessProbe:
          exec:
            command:
            - "/bin/bash"
            - "-c"
            - systemctl status glusterd.service
          failureThreshold: 15
          periodSeconds: 25
          successThreshold: 1
          timeoutSeconds: 3
          initialDelaySeconds: 40
        securityContext:
          capabilities: {}
          privileged: true
        volumeMounts:
        - mountPath: "/opt/app/brick1"
          name: brick1
        - mountPath: "/opt/app/brick2"
          name: brick2
        - mountPath: "/opt/app/brick3"
          name: brick3
        - mountPath: "/opt/app/brick4"
          name: brick4
        - mountPath: "/opt/app/brick5"
          name: brick5
        - mountPath: "/opt/app/brick6"
          name: brick6
        - mountPath: "/opt/app/brick7"
          name: brick7 
        - mountPath: "/opt/app/brick8"
          name: brick8
        - mountPath: "/opt/app/brick9"
          name: brick9
        - mountPath: "/opt/app/brick10"
          name: brick10          
        - mountPath: "/etc/gluster"
          name: gluster-etc
        - mountPath: "/var/log/gluster"
          name: gluster-logs
        - mountPath: "/var/lib/glusterd"
          name: gluster-config
        - mountPath: "/dev"
          name: gluster-dev
        - mountPath: "/sys/fs/cgroup"
          name: gluster-cgroup
      dnsPolicy: ClusterFirst
      hostNetwork: true
      restartPolicy: Always
      securityContext: {}
      terminationGracePeriodSeconds: 1
      nodeSelector:
        storagenode: glusterfs
      volumes:
      - hostPath:
          path: "/opt/app/brick1"
        name: brick1
      - hostPath:
          path: "/opt/app/brick2"
        name: brick2
      - hostPath:
          path: "/opt/app/brick3"
        name: brick3
      - hostPath:
          path: "/opt/app/brick4"
        name: brick4
      - hostPath:
          path: "/opt/app/brick5"
        name: brick5
      - hostPath:
          path: "/opt/app/brick6"
        name: brick6
      - hostPath:
          path: "/opt/app/brick7"
        name: brick7
      - hostPath:
          path: "/opt/app/brick8"
        name: brick8
      - hostPath:
          path: "/opt/app/brick9"
        name: brick9
      - hostPath:
          path: "/opt/app/brick10"
        name: brick10        
      - hostPath:
          path: "/etc/gluster"
        name: gluster-etc
      - hostPath:
          path: "/var/log/gluster"
        name: gluster-logs
      - hostPath:
          path: "/var/lib/glusterd"
        name: gluster-config
      - hostPath:
          path: "/dev"
        name: gluster-dev
      - hostPath:
          path: "/sys/fs/cgroup"
        name: gluster-cgroup
```
