# How to Work Around Shared Cluster Quotas

## About Cluster Quotas:

Each namespace has been set with the following Resource
Quotas:compute-resources,storage-resources, andnetwork-resources.

1.Compute Resource Quotas

pods - The max number of pods per namespace.  
requests.cpu - Across all pods in a non-terminal state, the sum of CPU
requests cannot exceed this value.  
requests.memory - Across all pods in a non-terminal state, the sum of
memory requests cannot exceed this value.  
limits.cpu - Across all pods in a non-terminal state, the sum of CPU
limits cannot exceed this value.  
limits.memory - Across all pods in a non-terminal state, the sum of
memory limits cannot exceed this value.

The default quota limits for a namespace:

-   4 CPUs
-   8G memory

The default quota requests for a namespace:

-   2 CPUs
-   4G memory

#### 2. Storage Resource Quotas

requests.storage - Across all persistent volume claims, the sum of
storage requests cannot exceed this value.  
persistentvolumeclaims - The total number of persistent volume claims
that can exist in the namespace.

#### 3. Network Resource Quotas

services - The total number of services that can exist in the
namespace.  
services.loadbalancers - The total number of services of type load
balancer that can exist in the namespace.  
services.nodeports - The total number of services of type node port that
can exist in the namespace.

## Adding Resource Limits:

In order to avoid cluster quota issues and make sure your resources get
deployed successfully, you will need to set up resource limits within
your deployment yaml files.

Make sure that you set your limits to smaller than what your total
namespace limits are. Make sure you set your requests to at least what
is. This can be seen below in lines 22-24.

**Example yaml file**

``` java
apiVersion: v1
kind: Pod
metadata:
  name: frontend
spec:
  containers:
  - name: db
    image: mysql
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
  - name: wp
    image: wordpress
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "1Gi"
        cpu: "500m"
```

##  Solving Cluster Quota Issues:

If you are reaching an error similar to the following, it is because you
have reached your quota on our shared kubernetes cluster.  

    Error creating: pods "test-service-1970623756-" is forbidden:
      exceeded quota: 
        compute-resources,
          requested: requests.cpu=500m, requests.memory=4Gi,
          used:      requests.cpu=200m, requests.memory=1Gi,
          limited:   requests.cpu=500m, requests.memory=1Gi

#### Resolution:

To make sure you can deploy your pod under these limits you will need to
modify your yaml file to set the limits and resources to be used. Follow
the example above in 'Adding Resource Limits'.

For more info:

<https://kubernetes.io/docs/resources-reference/v1.5/#resourcerequirements-v1>  
[https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/)
