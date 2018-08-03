# Persistence Volume for container in Kubernetes platform

## Background

On-disk files in a container are short-lived, which presents some
problems for non-trivial applications when running in containers. First,
when a container crashes kubelet will restart it, but the files will be
lost - the container starts with a clean state.

Kubernetes `Volume` abstraction solves this problem

-   Volumes are initialized when a container is created.
-   Data volumes can be shared and reused among containers.
-   Changes to a data volume are made directly.
-   Data volumes persist even if the container itself is deleted.

At its core, a volume is just a directory, possibly with some data in
it, which is accessible to the containers in a pod. How that directory
comes to be, the medium that backs it, and the contents of it are
determined by the particular volume type used.

To use a volume, a pod specifies what volumes to provide for the pod
(the `spec.volumes` field) and where to mount those into containers(the
`spec.containers.volumeMounts` field).

## Types of Volumes

Kubernetes supports several types of Volumes., however in our platform
following types are supported:

-   `hostPath`
-   `glusterfs`

## Additional Resources

-   [FAQ -- Persistent Volumes](FAQ_--_Persistent_Volumes)
-   [How to convert a distributed gluster volume to
    distributed-replicated](How_to_convert_a_distributed_gluster_volume_to_distributed-replicated)
-   [How to deploy Gluster](How_to_deploy_Gluster)
-   [How to remove bricks from Distributed Gluster
    volume](How_to_remove_bricks_from_Distributed_Gluster_volume)
-   [How to remove bricks from Replicated Gluster
    volume](How_to_remove_bricks_from_Replicated_Gluster_volume)
-   [How to use Gluster volume](How_to_use_Gluster_volume)
-   [How to use HostPath Volume](How_to_use_HostPath_Volume)
-   [Persistence Volume usage for static and dynamic
    volume](Persistence_Volume_usage_for_static_and_dynamic_volume)
