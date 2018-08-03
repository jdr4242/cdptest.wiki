# DME Sidecar

# Introduction

DME SideCar is a lightweight container that can be added to any
Kubernetes pod and run alongside any containers in the pod. Its built
around nginx image that can be configured by the client on where the
traffic will go. It only does packet forwarding and load balancing based
on nginx's default configuration, and failover function is provided only
based on tcp return codes and not http return codes. It is a level 4
proxy without ssl termination. For more information on nginx, please
refer to nginx's official document. Currently the nginx version
DMESideCaris usingis 1.12.1, the latest stable nginx version as of
writing.

What DME SideCar is intended for is a simple lightweight packet
forwarding for services that is not JAVA based or choose to not use DME2
to contact other services. These clients creates services that needs to
talk to other services using DME2, but chose/decided not to. They can
instead add DME SideCar to the pod of the service, and call DME SideCar
instead, and DME SideCar can forward the requests/responses.

![](attachments/810911040/810911031.jpg)

The advantage of using DME SideCar is that it is very lightweight (less
than 130MB) and can be added to any pod. It is based on alpine linux so
it eliminates any unnecessary binaries in a regular base image like
openjdk. Also in DME SideCar, it does not process the traffic, it simply
forwards it, so that shortens the latency that a intensive http-style
proxy may have.

# Basic Features

### Dynamic Discovery/Routing

DME SideCar will be able to discover services through GRM-Edge on the
cluster based on the inputs client provided, and auto refresh every 5
minutes. For each service, DME SideCar can open different ports for
clients to direct requests to.

### Failover

Currently in nginx, the failover happens in these two circumstances:

1.  Error  
    Anerror occurred while establishing a connection with the server,
    passing a request to it, or reading the response header.
2.  Timeout  
    Atimeout has occurred while establishing a connection with the
    server (default 3s), passing a request to it (default 60s), or
    reading the response header (default 60s).

### Loadbalancing

As a default, the requests will be send in a round-robin fashion to all
available endpoints.

# Usage

Adding DME SideCar to your pod and configuring it is very
straightforward. In this example we are assuming a Kubernetes cluster is
all ready to use and you have suffucient knowledge on what the
service/deployment definition is in Kubernetes.

To add DME SideCar to your pod, you can simply add one additional
container in your deployment definition. (It is advised to use
deployments instead of ReplicationControllers, so we will not provide an
example for ReplicationControllers). Let's take a look at the following
example:

``` xml
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
 name: [--test-service-that-will-call-sidecar--]
 namespace: [--com-att-my-namespace--]
 labels:
 app: [--test-service-name--]
 routeoffer: [--test-service-route-offer--]
 version: [--test-service-version--]
spec:
 replicas: [--test-service-replicas-desired--]
 selector:
 matchLabels:
 app: [--test-service-name--]
 template:
 metadata:
 labels:
 app: [--test-service-name--]
 routeoffer: [--test-service-route-offer--]
 version: [--test-service-version--]
 spec:
 serviceAccount: [--test-service-account--]
 containers:
 - name: [--test-service-name--]
 image: somehost.com/com.att.my.namespace/test-service-that-will-call-sidecar:1.0.0
 imagePullPolicy: [--test-service-pull-policy--]
 ports:
 - containerPort: [--test-service-port--]
 - name: nginx-dme-sidecar        
        image: [--DME-SideCar-Offical-Certified-Versions--]
        imagePullPolicy: Always
        env:
          - name: DMESideCarDefinition
            valueFrom:
              configMapKeyRef:
                name: dme-sidecar-config-for-service-ABC
                key: DMESideCarDefinition
```

In the above example, the service test-service-that-will-call-sidecar is
created by the client, which will need to call other service, and will
use DME SideCar to do so. The part starting with "- name:
nginx-dme-sidecar" is what that client will need to add to create the
DME SideCar container in the same pod.

The name of the DME SideCar can be named based on your preference, in
the example we simply named it nginx-dme-sidecar.

The latest DME SideCar version is 1.1.3. The Docker image is located in
AT&T's internal repository based on Nexus.

# Configure DME SideCar

DME SideCar can be configured using a ConfigMap. From the previous
deployment definition, the "envFrom" part is the only configuration
needed for DME SideCar to function. As you can see, itis needing
aconfigmap calleddme-sidecar-config-for-service-ABC. You can pick your
own name for the configmap, butin that configmap it needs to contain at
least the "DMESideCarDefinition"variable:

``` xml
apiVersion: v1
kind: ConfigMap
metadata:
 name: dme-sidecar-config-for-service-ABC
 namespace: [--com-att-my-namespace--]
data:
 DMESideCarDefinition: '[{"svcName":"<serviceName1>","version":"<serviceVersion1>","env":"<serviceEnv1>","partner":"<partnerDesired1>","port":"<portThatNginxListensOn1>","protocol":"<protocolNeeded1>"},{"svcName":"<serviceName2>","version":"<serviceVersion2>","env":"<serviceEnv2>","partner":"<partnerDesired2>","port":"<portThatNginxListensOn2>","protocol":"<protocolNeeded2>"}]'
```

Note that the configmap name "dme-sidecar-config-for-service-ABC" should
be exactly the same name in the deployment yaml's name under
"configMapRef". The configmap and deployment should exist in the same
namespace.

Pretty print of the above json string "DMESideCarDefinition":

``` java
[
{
    "svcName":"<serviceName1>",
    "version":"<serviceVersion1>",
    "env":"<serviceEnv1>",
    "partner":"<partnerDesired1>",
    "port":"<portThatNginxListensOn1>",
    "protocol":"<protocolNeeded1>"
},
{
    "svcName":"<serviceName2>",
    "version":"<serviceVersion2>",
    "env":"<serviceEnv2>",
    "partner":"<partnerDesired2>",
    "port":"<portThatNginxListensOn2>",
    "protocol":"<protocolNeeded2>"
}
]
```

Clients can decide to use the same configmap for multiple DME SideCars:

![](attachments/810911040/810911032.jpg)

The following table explains each of the variables for the
DMESideCarDefinition input:

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th>Variable Name</th>
<th>Usage</th>
<th>Required</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>svcName</td>
<td>The complete service name of the service. Ex. com.att.aft.MyService.Service1</td>
<td>Yes</td>
</tr>
<tr class="even">
<td>version</td>
<td>The full number of the version string. Ex. 1.0.0</td>
<td>Yes</td>
</tr>
<tr class="odd">
<td>env</td>
<td>The env where the service is registered in. Ex. UAT, LAB, PERF, PROD</td>
<td>Yes</td>
</tr>
<tr class="even">
<td>partner</td>
<td>The partner desired.</td>
<td>Yes</td>
</tr>
<tr class="odd">
<td>port</td>
<td>The port that nginx should listen on for this combination. Only numbers allowed. Ex. 8000, 9001</td>
<td><p>Yes</p></td>
</tr>
<tr class="even">
<td>protocol</td>
<td>The protocol of the service of this combination. Ex. http, https. Right now the default is http</td>
<td>No</td>
</tr>
</tbody>
</table>

For the above example, DMESideCarDefinition will define what nginx will
route the request to at which port. For example, if the
DMESideCarDefinition looks like this:

``` xml
DMESideCarDefinition: '[{"svcName":"com.att.someservice","version":"1.0.0","env":"LAB","partner":"DEFAULT","port":"4500"},{"svcName":"com.att.service123","version":"2.1.3","env":"DEV","partner":"NORTH","port":"4501"}]'
```

nginx will route any request that comes to port 4500 to service
"com.att.someservice", version "1.0.0", environment "LAB", and partner
"DEFAULT". If you do not know the details your service is registered in,
you'll need to check in that service's deployment or service definition
or check GRM-Edge.

Most services are not configured withrouting configurationsyet. As a
result, there are no partner associated, you can simply put "DEFAULT" in
the partner field.

There's no protocol field in both set of the combinations, which means
DME SideCar will only route the requests to the "http" (default)
endpoints of that combination.

# Calling DME SideCar

With all the above configuration completed, other containers in the pod
can simply call the "port" specified in the DMESideCarDefinition. Using
the above example, your other container
(test-service-that-will-call-sidecar) will be able to call
"localhost:4500" and rest assured the traffic will be routed to
com.att.someservice\|1.0.0\|LAB\|DEFAULT. It can also call
"localhost:4501" and the traffic will be routed to
com.att.service123\|2.1.3\|DEV\|NORTH.

Note that this only works inside the pod. Other containers in other pods
cannot use "localhost:4500" or "localhost:4501" unless they also have
DME Sidecar configured the same way in their pods.

# Important Notes

1.  DME SideCar currently does not support routeoffer sequences in a
    partner due to the nature of nginx. All endpoints returned by that
    partner will be used in a pseudo-round-robin fashion, which is the
    default in nginx. An enhancement is planned.
2.  Failover on endpoints are possible. Nginx will failover to the next
    endpoint if it cannot reach it. However, it does not do failover
    based on the return code.
3.  Client is responsible for making sure that the ports are not
    occupied.

## Attachments:

![](images/icons/bullet_blue.gif)
[Graph1.JPG](attachments/810911040/810911031.jpg) (image/jpeg)  
![](images/icons/bullet_blue.gif)
[Graph2.JPG](attachments/810911040/810911032.jpg) (image/jpeg)  
