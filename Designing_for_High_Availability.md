# Designing for High Availability

-   [Concepts](#DesigningforHighAvailability-external-Concepts)
    -   [Server
        Outages](#DesigningforHighAvailability-external-ServerOutages)
    -   [Data Center
        Outages](#DesigningforHighAvailability-external-DataCenterOutages)
    -   [Database
        Outages](#DesigningforHighAvailability-external-DatabaseOutages)
-   [AT&T
    Technologies](#DesigningforHighAvailability-external-AT&TTechnologies)
    -   [Kubernetes](#DesigningforHighAvailability-external-Kubernetes)
    -   [Docker](#DesigningforHighAvailability-external-Docker)
    -   [GRMEdge](#DesigningforHighAvailability-external-GRMEdge)
    -   [Messaging](#DesigningforHighAvailability-external-Messaging)
    -   [Lightweight Gateway
        (LGW)](#DesigningforHighAvailability-external-LightweightGateway(LGW))
-   [Best
    Practices](#DesigningforHighAvailability-external-BestPractices)

Availability of a software solution is defined as the amount of time
that the service is usable to the end user. In highly critical
applications, we need to ensure that the services performed by the
system are available as much as possible. This requires architecting the
solution to eliminate any single points of failure, that requests can be
directed to any available service, and that services can be started and
stopped at will without affecting the availability.

This is not something that happens automatically. There are many
frameworks and tools that***enable*** highly available solutions, but
using them does not automatically ensure high availability. It is
possible for example to use DME as your messaging framework, which
allows for and supports high availability, but not be a highly available
solution. Using DME for messaging but then only starting one instance of
the service, or placing all copies in the same data center, does not
guarantee high availability.

<a id="DesigningforHighAvailability-external-Concepts"></a>

## Concepts

This can be seen when you understand all of the technologies and
frameworks that are involved in getting a request from a client to the
service and back. Lets take a look at a typical flow of a request and
examine all the places where it can fail, and then design solutions for
these failures to ensure high availability. This discussion is
conceptual, and later we will use actual products and technologies we
use here at AT&T to demonstrate how we do it.

![](attachments/806595537/806595449.png)

In this rather simplistic diagram, it should be obvious that there are
many places where the access to the service running on the server can be
disrupted. Any network outage, such as a failure of a router, switch, or
a disconnected line breaks the access. Additionally, network traffic
flows through firewalls to ensure secure access and gateways to direct
requests to appropriate services. Ultimately, the service itself may
need to access a database (or other services) to perform the requested
operation, often over network connections. Any disruption to any part of
this simple interaction results in the service not being available.

Everything in this system is susceptible to outages. Outages may be
caused by software failures due to defects, upgrades that fail,
configuration, or any number of other possible problems. Outages may be
caused by hardware failures as well, such as a failing processor, bad
memory, power supply failures, and other equipment failures.
Additionally, outages can be caused by loss of power to the systems,
such as in a black-out caused by storms, earthquakes, fires, or human
interaction (a contractor with a backhoe, for example). Sometimes
outages are needed to be able to upgrade equipment or replace software
applications, adjust configurations, and other maintenance and
enhancement operations.

Basically, anything can fail for any number of reasons, and something
<span class="underline">**WILL**</span> fail at some point in time. We
cannot prevent failures, and we may actually need outages to be able to
support our system, so how do we allow for failures and outages and
still deliver service?

Lets look at the problem from the bottom up and fix it one step at a
time.

<a id="DesigningforHighAvailability-external-ServerOutages"></a>

### Server Outages

Our server can fail at any time. If we deploy our service on one server,
there will be some point in the future when that server will fail (power
gets unplugged, the processor fails, etc). It is inevitable, and it will
happen.

If we can tolerate the outage and the recovery time to correct it, we
may not need to do anything about it. In this case, the application does
not need high availability and can tolerate the outage. However, many
applications are mission critical and must be available at all times. In
that case, we need to distribute copies of our service across multiple
servers.

If I were to deploy multiple copies on different servers, then any one
server failure would not prevent my application from servicing requests.
We would need to place some form of load balancer ahead of the servers
to distribute the requests across the set of servers. A *load balancer*
is any device, software, or server that is designed to route requests
across some set of servers in some fashion (such as round-robin,
weighted round-robin, etc). Network-based load balancer appliances
exist, as do server implementations, and software components that can be
configured and "plugged into" servers (such as the Apache load balancer
plugin for the Apache Web Server). It is even possible to write load
balancer functions into applications. How this is done is not important
for the conceptual discussion, just understanding what it does.

This is a typical approach and is usually referred to as a***cluster***.

![](attachments/806595537/806595450.png)

In this approach, any requests being processed by the failing server are
failed, but other requests continue to work correctly.

But what if that is not sufficient? How would we restart the failed
requests and not expose <span class="underline">***ANY***</span> client
to an outage, even the clients that were using the server that failed?

In that case, we would need the services themselves to be stateless, and
allow the client to detect the failure and automatically retry the
request. This can be done with stateful services as well, but it is much
more difficult, expensive, and complicated. When using microServices,
the principles require the service to be stateless and idempotent, thus
allowing any request to simply be retried on any available service
instance.

<a id="DesigningforHighAvailability-external-DataCenterOutages"></a>

### Data Center Outages

Unfortunately, placing multiple copies of a service on a cluster of
servers does not guarantee high availability. What if all of the servers
in the cluster are in the same rack, in the same data center? A power
outage to the rack could shutdown the entire cluster, or the outage of
the data center itself could make the entire cluster inaccessible.

We can solve that problem by deploying to multiple clusters in the same
data center, and ensuring that the clusters are on different power
supplies, in different racks, and served by different network
connections. But is that enough?

![](attachments/806595537/806595451.png)

How can an entire data center fail? Remember, the accessibility of the
service is determined from the client. Anything that prevents the client
from accessing that data center, whether or not the cause is the data
center itself, is an outage. A network failure getting to the data
center would result in an outage, as well as failures within the data
center that cause accessibility to be lost to the cluster.

Another cause of a "data center" outage may be maintenance or upgrade
activities. Usually, all of the versions of the service running in a
cluster need to be updated at or near the same time. Hardware may need
maintenance to keep it running well. Data centers may need to
reconfigure hardware or software they run to allow for expansion or
enhancements.

We can mitigate our risks to these types of failures by deploying to
multiple clusters, running in separate data centers.

![](attachments/806595537/806595452.png)

The network infrastructure the client uses to access the data centers is
highly redundant and can tolerate failures, much the same way we can now
by distributing our service across multiple clusters in multiple data
centers. By using standard network services such as DNS round-robin
support, we can associate our URL to multiple data centers and allow the
network to route requests between them. Additionally, here at AT&T we
have sophisticated messaging software frameworks such as DME that
provide this capability as well (we'll discuss that in the next
section).

<a id="DesigningforHighAvailability-external-DatabaseOutages"></a>

### Database Outages

Databases can be susceptible to outages because of hardware failures,
data center failures, and many more. Basically, since we are using a
network to access our database, it is as susceptible to the same outages
as any application. This is mitigated by using clusters of database
servers, just as we did for our service above. It is a little more
involved, because databases need to replicate persistent data and
updates across all of the servers, but from an availability perspective,
it is the same. In this case, the diagram above can actually be redrawn
as follows:

![](attachments/806595537/806595453.png)

Naturally, database access from the service is sensitive to network
latency, so we should favor a direct, local connection to some server in
a local cluster if at all possible. Rather than directing the requests
from the server to a remote database, it is better to fail the request
and let it fail-over to another data center. The reason for this is that
the interaction between the application component and the database is
far more intensive than between the client and the service. It is better
to reroute a request for service to another data center where the
database can be accessed than to attempt to process the request using
the remote database (across the network to the other data centers).

------------------------------------------------------------------------

<a id="DesigningforHighAvailability-external-AT&amp;TTechnologies"></a>

## AT&T Technologies

We have several technologies which we use that make high availability
easier. However, simply using these technologies does not guarantee high
availability. The application must still be architected based on the
concepts above.

<a id="DesigningforHighAvailability-external-Kubernetes"></a>

### Kubernetes

First, lets look at how we implement clusters for CDP. CDP uses a
software product named Kubernetes (also abbreviated as k8s). Kubernetes
is a cluster software solution that includes management functions and
the ability to start and stop services running in "pods" on any number
of "nodes". A node in this context is some processing system, either
virtual or real. A pod is a Kubernetes construct that is basically a
packaging of related services (1 or more) that are always run together
(similar to a JEE "ear" file in concept).

![](attachments/806595537/806595454.png)

In a cluster managed by Kubernetes, there is one master node, and any
number of worker nodes. The master node is responsible for the
management of the entire cluster. It is responsible for managing the
workload deployed to the cluster, and includes registries to keep track
of the various services it is managing, a web-based console for access
to management functions, replication controllers that manage the number
of instances deployed, and more.

Every cluster must have one master node. It does not run any of the
workload deployed to the cluster.

Every cluster must have at least one worker node as well. However, a
cluster can have any number of worker nodes, and there are usually quite
a few. The worker nodes are where the services deployed to the cluster
actually run.

Within each worker node we deploy one or more pods. A pod is a grouping
of one or more containers (each containing one microService) that we
need to always run together. Pods allow similar microServices, or
microServices that have dependencies on each other and need to be
co-located, to be deployed and run as a group.

Kubernetes allows pods to be identified and additional information to be
added through the use of labels. A label is a name/value pair that is
associated with the pod, and can contain anything that you want. Labels
can be searched and used to filter sets of pods on the management
display and are often used to label specific aspects or characteristics
of the pods. For example, you could use a label named "ENVIRONMENT" and
define values of "DEV", "TEST", or "PROD" to differentiate between test,
development, and production pods.

<a id="DesigningforHighAvailability-external-Docker"></a>

### Docker

Each pod runs at least one Docker container. The image that contains the
microService and all of its dependencies (software needed to run the
instance) are packaged together. The container pulls the image from an
image repository (not shown here) and starts and runs the microService.

The contents that are run in a Docker container are defined by a
Dockerfile that is used to create the image. This docker file defines
all of the dependent environment requirements for the microService. It
also contains "annotations" that define additional capabilities or
requirements that are needed to support the microService. These
annotations are placed within the image file when it is created, and can
be examined when the image is deployed.

<a id="DesigningforHighAvailability-external-GRMEdge"></a>

### GRMEdge

CDP adds support to the Kubernetes cluster via a product named GRMEdge,
which examines the annotations of any deployed container for DME2
endpoint configuration. Using the Dockerfile annotations you can define
all of the service specific information. GRMEdge recognizes the
annotations and uses them to publish the services existence in the GRM
registry.

![](attachments/806595537/806595455.png)

This support added to Kubernetes means that the microServices themselves
are not aware that they are being published in GRM, and that they can be
accessed via DME2. That capability is "automatic", IF (and only if) the
microService includes the correct annotations and tags. The
microServices need not contain any of the DME2 or GRM support library,
unless they themselves are clients to other DME services (use DME2 to
call other services).

<a id="DesigningforHighAvailability-external-Messaging"></a>

### Messaging

One of the most common problems encountered by client software in a
distributed system of services is the locating of the services, and then
figuring out which one to call. Services move around, and may be scaled
up or down to meet demand. They are dynamic, and can be started on any
server in a Kubernetes cluster. This means that the client of the
services has no way to know or predict where a service will be running.

The solution of locating and calling services is encompassed within the
DME2 software system. This system is a standard messaging system that we
use in AT&T to register the existence of services, locate them, route
messages (requests and responses) between the client and the service,
and to handle fail-over and retry. DME2 also provides advanced routing
capabilities such as versioning, class of service, and more. It isthe
standard message routing framework used here.

When the "service" is started, GRMEdge (added to Kubernetes) recognizes
the service, discovers the endpoint configuration annotations, and
registers the service endpoint existence within a registry. This enables
any software that needs to access that service to "look up" the service
in the registry, find its endpoint, and then call it. Any client or
other component needing access to that service uses DME2 libraries, and
using a DME2 URL provides information that DME2 needs to be able to
locate the service and route a message to it for processing.

The registry of service endpoints is actually maintained by a product
called GRM (Global Resource Manager). DME uses GRM to maintain the
registry, and to locate endpoints. DME performs all of the message
routing operations.

Lets take a simplified look at how DME and GRM work to locate services
and route messages.

![](attachments/806595537/806595456.png)

Lets walk through the process in sequence:

1.  The service is started somewhere in a pod running on Kubernetes.
    GRMEdge (added to Kubernetes) detects the appropriate annotations
    present in the microService image, and uses them to register the
    service in the GRM registry.
2.  At some later time, a client application needs to access the
    service. It supplies a URL that identifies the service desired to
    the DME support. The URL identifies the service name and version (as
    well as other information). The DME support added to the client uses
    that information to look up the service endpoint in the GRM
    registry.
3.  The client uses DME2 to send a request "message" to the service
    directly, and receive the response from the microService.

Note, in this exchange there is no high availability provided by
default. If we were to create a single instance of our service, it is
still susceptible to failures and outages just as in the conceptual
discussion above. Where DME/GRM have added support is in the ability to
locate and call dynamically deployed services, but it is capable of a
lot more...

So, how do I use DME and GRM to get high availability? The solution is
the same as the discussion above, you need to create multiple, stateless
instances of the service and deploy them into multiple clusters across
multiple data centers. What happens when we do that?

![](attachments/806595537/806595457.png)

Now, when we deploy multiple instances of the service, DME2 provides the
ability to load balance (remember the load balancer above in the
conceptual discussion) requests across the multiple instances. The
sequence changes a little bit, as follows:

1.  When each service starts they are registered with GRM (by GRMEdge)
    just as before. Note, that multiple services can register with the
    same name and version, but will have different locations
    (instances). That's ok, GRM records them all. Also, they don't have
    to start all at the same time, and in fact any additional services
    can be started at any time.
2.  The client requests access using DME2, which still looks up the
    service using its name, version, and other information just as
    before. It does not change at all just because there are more than
    one instance to choose from now.
3.  DME2 will then route the request message to the "best" service
    instance that can support it. This is done by picking the service
    instance that is closest to the client to reduce network latency. If
    multiple requests are made from the same or different clients, DME2
    can load balance the requests across any number of instances
    automatically. If an instance were to become unavailable for any
    reason, DME2 can reroute the request to the surviving services
    automatically.

Now, we can achieve high availability using DME2 and GRM by creating
multiple instances, deploying them to multiple clusters, and across
multiple data centers. We have eliminated any single points of failure
(Don't worry, GRM and DME2 are themselves distributed and geo-redundant,
so they are not single points of failure themselves).

<a id="DesigningforHighAvailability-external-LightweightGateway(LGW)"></a>

### Lightweight Gateway (LGW)

Another component provided by CDP is the lightweight gateway (LGW). This
gateway can be configured to operate as an internal or external gateway,
and provides access to microServices from the public internet and from
the company intranet as appropriate. Complete information about the
lightweight gateway is available in the [LGW
Design](LGW_-_Design).

<a id="DesigningforHighAvailability-external-BestPractices"></a>

## Best Practices

1.  Have 2 or more of everything.
    1.  Ensure you have 2 or more clusters with your namespace in
        it.Request additional namespacesif you need it.
    2.  Ensure that each of your services are running in 2 or more
        locations.
    3.  [Ensure you have 2 or more replicas of your pods. Scale your pod
        to at least 2 replicas even if you don't need it for load
        purposes.](Configure_multiple_replicas_for_POD)
2.  Ensure you have a low request value for both CPU and RAM. This is
    the minimum values that Kubernetes reserves for your pod. You also
    need to set Limits to a value that makes sense.
3.  [Use DME2](https://github.com/att/DME)
    1.  CDP will register your service endpoints in DME2 automatically
        once[you include the right
        annotations.](Registering_endpoints_from_Kubernetes_Cluster)
    2.  Use local[GRM Edge](https://github.com/att/GRM-Edge/wiki)
    3.  [Understand the basics
        of](https://github.com/att/GRM-Edge/wiki)[Routing
        Rules](How-to_-_Defining_Routing_Rules_for_a_Service)[.](https://github.com/att/GRM-Edge/wiki)
4.  [Use LGW](LGW_-_Design)
5.  Fail fast
    1.  Ensure you have implemented a [reasonable readiness probe and
        liveness probe](Health_Checks).

## Attachments:

![](images/icons/bullet_blue.gif) [Points of
Failures.png](attachments/806595537/806595449.png) (image/png)  
![](images/icons/bullet_blue.gif) [Simple
Cluster.png](attachments/806595537/806595450.png) (image/png)  
![](images/icons/bullet_blue.gif) [Clusters same
Data Center.png](attachments/806595537/806595451.png) (image/png)  
![](images/icons/bullet_blue.gif) [Clusters in
Different Data Center with db
replication.png](attachments/806595537/806595452.png) (image/png)  
![](images/icons/bullet_blue.gif) [Database
failure and reroute to other data
center.png](attachments/806595537/806595453.png) (image/png)  
![](images/icons/bullet_blue.gif) [K8S
Structure.png](attachments/806595537/806595454.png) (image/png)  
![](images/icons/bullet_blue.gif) [k8s cluster
with grm edge.png](attachments/806595537/806595455.png) (image/png)  
![](images/icons/bullet_blue.gif) [DME access to
service on k8s.png](attachments/806595537/806595456.png) (image/png)  
![](images/icons/bullet_blue.gif) [DME Load
Balancing.png](attachments/806595537/806595457.png) (image/png)  
