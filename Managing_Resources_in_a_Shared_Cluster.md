# Managing Resources in a Shared Cluster

We take a three step approach to ensuring clusters do not go over
capacity.

## Identify

We ask new clients up front about the containers they plan to run in a
shared cluster and the resource requirements of those containers.

We monitor actual usage and provide analytics with Grafana.

When clients are using large amounts of resouces, we contact them to
determine if they need to scale down or move their containers to another
cluster.

## Clean-up

If a cluster or namespace is reaching capacity, engage namespace owners
to:

1.  Identify namespace resourcesthat are no longer needed.
2.  Identify namespace resources that are consuming a disproportionate
    amount of cluster resources.
3.  Remove resources from the namespace if required.
4.  Alert developers if memory leaks are suspected.

## Limit

Cluster Admins should apply ResourceQuotas and LimitRanges to each
namespace. Here's an example command and file followed by the field
definitions:

**kubectl command, replace com-att-example with target namespace**

``` bash
kubectl apply -f default-rq-lr.yml -n com-att-example
```

**default-rq-lr.yml**

``` text
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-resources
spec:
  hard:
    pods: "100"
    requests.cpu: "2"
    requests.memory: 4Gi
    limits.cpu: "4"
    limits.memory: 8Gi
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: storage-resources
spec:
  hard:
    requests.storage: 100Gi
    persistentvolumeclaims: "10"
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: network-resources
spec:
  hard:
    services: "50"
    services.loadbalancers: "20"
    services.nodeports: "20"
---
# Sets default limit and request for pods that do not specify them
apiVersion: v1
kind: LimitRange
metadata:
  name: limits
spec:
  limits:
  - default:
      cpu: 200m
      memory: 1Gi
    defaultRequest:
      cpu: 100m
      memory: 256Mi
    type: Container
```

#### Compute Resource Quotas

pods - The max number of pods per namespace. requests.cpu - Across all
pods in a non-terminal state, the sum of CPU requests cannot exceed this
value. requests.memory - Across all pods in a non-terminal state, the
sum of memory requests cannot exceed this value. limits.cpu - Across all
pods in a non-terminal state, the sum of CPU limits cannot exceed this
value. limits.memory - Across all pods in a non-terminal state, the sum
of memory limits cannot exceed this value.

#### Storage Resource Quotas

requests.storage - Across all persistent volume claims, the sum of
storage requests cannot exceed this value. persistentvolumeclaims - The
total number of persistent volume claims that can exist in the
namespace.

#### Network Resource Quotas

services - The total number of services that can exist in the namespace.
services.loadbalancers - The total number of services of type load
balancer that can exist in the namespace. services.nodeports - The total
number of services of type node port that can exist in the namespace.

#### Default Pod Requests and Pod Limits

default.cpu - The default CPU limit in a namespace if a pod does not
specify one. default.memory - The default memory limit in a namespace if
a pod does not specify one. defaultRequest.cpu - The default CPU request
in a namespace if a pod does not specify one. defaultRequest.memory -
The default memory request in a namespace if a pod does not specify one.
