# Registering endpoints from Kubernetes Cluster

## Requirements for Service Endpoint Creation in Kubernetes

1.  A Pod in a running state
2.  A service exposing the pod in \#1.
    1.  GRMEdge (and Kubernetes) matches based on all the selector
        labels in the service matching 1 to 1 to the labels on the pod.
    2.  The service has to belong in the same namespace as the pod.
3.  Mechid need to have correct permissions to register and end point in
    that namespace.

**Note: there is an issue with registration permissions checks when
auth-token is present in your namespace. Work around: Remove it ( From
UI , check under namespace Config and Storage → Secrets → auth-token,
delete auth-token ) and restart your pods.**

1.  Required labels on the service are set - seen below.

**Label Selector Values**

<table>
<thead>
<tr class="header">
<th><div>
Name
</div></th>
<th><div>
Required
</div></th>
<th><div>
Notes
</div></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>app</td>
<td>Yes</td>
<td>Can be in any format that Kubernetes accepts but no &quot;.&quot; are allowed. Additionally, this field is case sensitive. Any capitals must be used on the lookup as well.</td>
</tr>
<tr class="even">
<td>version</td>
<td>Yes</td>
<td><p>Must be in format &quot;major.minor.patch&quot;. All are required for registration.</p>
<p>Ex: &quot;1.0.0&quot;</p></td>
</tr>
<tr class="odd">
<td>routeoffer</td>
<td>No</td>
<td>Needs to be a String value</td>
</tr>
</tbody>
</table>

**Example YAML Files**

**Example Service YAML**  Expand source

``` java
apiVersion: v1
kind: Service
metadata:
  name: helloworld-svc
  namespace: com-att-clientx
  annotations:
    property1: "value1"
    property2: "value2"
spec:
  ports:
  - name: https
    nodePort: 32001
    port: 80
    protocol: TCP
    targetPort: 8080
  selector:
    app: helloworld
    version: 1.0.0
    routeoffer: TEST
  sessionAffinity: None
  type: NodePort
status:
  loadBalancer: {}
```

**Example Deployment YAML**  Expand source

``` java
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  labels:
    app: helloworld
    routeoffer: TEST
    version: 1.0.0
  name: helloworld-deploy
  namespace: com-att-clientx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: helloworld
  template:
    metadata:
      labels:
        app: helloworld
        routeoffer: TEST
        version: 1.0.0
    spec:
      containers:
        image: dockercentral.it.att.com:5100/com.att.clientx/helloworld:1.0.0
        imagePullPolicy: Always
        name: helloworld
        ports:
        - containerPort: 8080
          name: http
          protocol: TCP
```

**Example RC YAML**  Expand source

``` java
apiVersion: v1
kind: ReplicationController
metadata:
  name: helloworld
  namespace: com-att-clientx
spec:
  replicas: 1
  selector:
    app: helloworld
  template:
    metadata:
      labels:
        app: helloworld
        version: 1.0.0
        routeoffer: TEST
    spec:
      containers:
      - name: helloworld
        image: <IMAGE_REGISTRY>:5100/com-att-ocnp-mgmt/helloworld:1.0.0
        imagePullPolicy: Always
        ports:
        - containerPort: 8080
          name: https 
```

**Example RC Yaml With GRM\_NS override**  Expand source

``` java
apiVersion: v1
kind: ReplicationController
metadata:
  name: helloworld
  namespace: com-att-clientx
spec:
  replicas: 1
  selector:
    app: helloworld
  template:
    metadata:
      annotations:
        GRM_NS: com-att-ocnp-override-ns
      labels:
        app: helloworld
        version: 1.0.0
        routeoffer: TEST
    spec:
      containers:
      - name: helloworld
        image: <IMAGE_REGISTRY>:5100/com-att-ocnp-mgmt/helloworld:1.0.0
        imagePullPolicy: Always
        ports:
        - containerPort: 8080
          name: https 
```

**Example RC Yaml With GRM\_ENV override**  Expand source

``` java
apiVersion: v1
kind: ReplicationController
metadata:
  name: helloworld
  namespace: com-att-clientx
spec:
  replicas: 1
  selector:
    app: helloworld
  template:
    metadata:
      annotations:
        GRM_ENV: DEV
      labels:
        app: helloworld
        version: 1.0.0
        routeoffer: TEST
    spec:
      containers:
      - name: helloworld
        image: <IMAGE_REGISTRY>:5100/com-att-ocnp-mgmt/helloworld:1.0.0
        imagePullPolicy: Always
        ports:
        - containerPort: 8080
          name: https 
```

**Example RC Yaml With Override Hosts and Port**  Expand source

``` java
This was designed for the MTS environment. It is currently not recommended to override host and port.
 
apiVersion: v1
kind: Service
metadata:
  name: helloworld-svc
  namespace: com-att-clientx
  annotations:
    override_registration_URL: "localhost.example.com"
    override_registration_port: "8080"
spec:
  ports:
  - name: https
    nodePort: 32001
    port: 80
    protocol: TCP
    targetPort: 8080
  selector:
    app: helloworld
    version: 1.0.0
    routeoffer: TEST
  sessionAffinity: None
  type: NodePort
status:
  loadBalancer: {}
```

## Service End Point Details

The following tabledefines the mapping of fields in the ServiceEndPoint
object of GRM to Kubernetes Service/Pod fields.

<table>
<thead>
<tr class="header">
<th><div>
<div>
ServiceEndPoint Field
</div>
</div></th>
<th><div>
<div>
Object Type
</div>
</div></th>
<th><div>
<div>
Coming from
</div>
</div></th>
<th><div>
<div>
Source from K8 Objects
</div>
</div></th>
<th><div>
Default Values
</div></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>name</td>
<td>String</td>
<td><div class="content-wrapper">
<p>namespace &quot;.&quot; app</p>
<p>Prior to 1.1.5:</p>
namespace &quot;.&quot; serviceName
</div></td>
<td><div class="content-wrapper">
<p>Service Object-&gt;metadata-&gt;namespace &quot;.&quot; Service Object-&gt;spec-&gt;selector-&gt;app</p>
<p><strong>Note:</strong> environment has been stripped out of the end of namespace</p>
<p>Prior to 1.1.12:</p>
Service Object-&gt;metadata-&gt;namespace &quot;.&quot; Service Object-&gt;spec-&gt;selector-&gt;app
<p>Prior to 1.1.5:</p>
Service Object-&gt;metadata-&gt;namespace &quot;.&quot; Service Object-&gt;metadata-&gt;name
</div></td>
<td>NA</td>
</tr>
<tr class="even">
<td>version</td>
<td>VersionDefinition</td>
<td>Label selector's version</td>
<td>Service Object-&gt;labelSelector-&gt;version</td>
<td>NA</td>
</tr>
<tr class="odd">
<td>envContext</td>
<td>String</td>
<td><p>Value after last &quot;-&quot; in Label's namespace</p>
<p>ex: com-att-ocnp-lab is lab</p>
<p>Overriding envContext: GRM_ENV annotation on pod. see above examples</p></td>
<td><p>last part of Service Object-&gt;metadata-&gt;namespace. If no env found, use default value.</p>
<p><br />
Overriding envContext: pod -&gt; metadata -&gt; annotation -&gt; GRM_ENV</p></td>
<td><p>configmap grmedge-config value for</p>
<p>PLATFORM_RUNTIME_GRMEDGE_DEFAULT_ENV</p></td>
</tr>
<tr class="even">
<td>hostAddress</td>
<td>String</td>
<td>Pod's &quot;hostIP&quot;</td>
<td>Pod Object-&gt;hostIP</td>
<td>NA</td>
</tr>
<tr class="odd">
<td>listenPort</td>
<td>String</td>
<td>Service's &quot;nodePort&quot;</td>
<td>Service Object-&gt;nodePort</td>
<td>NA</td>
</tr>
<tr class="even">
<td>latitude</td>
<td>String</td>
<td>Edge-Service's local latitude</td>
<td>Edge-Service's local latitude</td>
<td>local latitude or 1</td>
</tr>
<tr class="odd">
<td>longitude</td>
<td>String</td>
<td>Edge-Service's local longitude</td>
<td>Edge-Service's local longitude</td>
<td>local longitude or 1</td>
</tr>
<tr class="even">
<td>registrationTime</td>
<td>dateTime</td>
<td>Time when registered with edge-service</td>
<td>Use current time at registration</td>
<td>Current Time</td>
</tr>
<tr class="odd">
<td>expirationTime</td>
<td>dateTime</td>
<td>Default to forever</td>
<td>Default to forever</td>
<td>forever</td>
</tr>
<tr class="even">
<td>contextPath</td>
<td>String</td>
<td>Client will specify during client call</td>
<td>Leave blank</td>
<td>NA</td>
</tr>
<tr class="odd">
<td>routeOffer</td>
<td>String</td>
<td>Label selector's routeoffer</td>
<td>Service Object-&gt;labelSelector-&gt;routeoffer</td>
<td><p>configmap grmedge-config value for</p>
<p>PLATFORM_RUNTIME_GRMEDGE_DEFAULT_ROUTEOFFER</p></td>
</tr>
<tr class="even">
<td>containerVersionDefinitionName</td>
<td>String</td>
<td>Not used</td>
<td>Not used for now, leave empty</td>
<td><p>NA</p></td>
</tr>
<tr class="odd">
<td>statusInfo</td>
<td>StatusInfo</td>
<td>RUNNING</td>
<td>status = RUNNING, all others blank</td>
<td>RUNNING</td>
</tr>
<tr class="even">
<td>eventStatusInfo</td>
<td>StatusInfo</td>
<td>RUNNING</td>
<td>status = RUNNING, all others blank</td>
<td>RUNNING</td>
</tr>
<tr class="odd">
<td>validatorStatusInfo</td>
<td>StatusInfo</td>
<td>RUNNING</td>
<td>status = RUNNING, all others blank</td>
<td>RUNNING</td>
</tr>
<tr class="even">
<td>operationalInfo</td>
<td>OperationalInfo</td>
<td>Specified by edge-service</td>
<td>createdBy=edge,createdTimestamp=current time at registration, all others blank</td>
<td><p>NA</p></td>
</tr>
<tr class="odd">
<td>protocol</td>
<td>String</td>
<td>Service's &quot;Ports&quot; -&gt; &quot;Name&quot;</td>
<td><p>Service Object-&gt;Ports→Name</p>
<p>This value must be http or https for an endpoint to be registered</p></td>
<td>NA</td>
</tr>
<tr class="even">
<td>properties</td>
<td>List&lt;NameValuePair&gt;</td>
<td>Coming from annotations section in serviceYAML (see example serviceYAML above)</td>
<td><p>Service Object-&gt;metadata-&gt;annotations</p>
<p><strong>Note:</strong> Annotations are supposed to be &quot;simple&quot; name/key and value string pairs. You should avoidincluding special characters like &quot;:&quot;or &quot;,&quot; inside a name or a value)</p></td>
<td><p><strong>Key:</strong>Environment <strong>Value:</strong> &lt;envContext&gt;</p>
<p><strong>Key:</strong>Kubernetes Namespace <strong>Value:</strong> &lt;Service Object-&gt;metadata-&gt;namespace&gt;</p>
<p><strong>Note:</strong> You cannot change or edit these defaults</p></td>
</tr>
<tr class="odd">
<td>clientSupportedVersions</td>
<td>String</td>
<td>Not used</td>
<td>Not used for now, leave empty</td>
<td>NA</td>
</tr>
<tr class="even">
<td>DME2Version</td>
<td>String</td>
<td>Not used</td>
<td>Not used for now, leave empty</td>
<td>NA</td>
</tr>
<tr class="odd">
<td>DME2JDBCDatabaseName</td>
<td>String</td>
<td>Not used</td>
<td>Not used for now, leave empty</td>
<td>NA</td>
</tr>
<tr class="even">
<td>DME2JDBCHealthCheckUser</td>
<td>String</td>
<td>Not used</td>
<td>Not used for now, leave empty</td>
<td>NA</td>
</tr>
<tr class="odd">
<td>DME2JDBCHealthCheckPassword</td>
<td>String</td>
<td>Not used</td>
<td>Not used for now, leave empty</td>
<td>NA</td>
</tr>
<tr class="even">
<td>DME2JDBCHealthCheckDriver</td>
<td>String</td>
<td>Not used</td>
<td>Not used for now, leave empty</td>
<td>NA</td>
</tr>
<tr class="odd">
<td>disableType</td>
<td>SEPDisableType</td>
<td>Not used</td>
<td>Not used for now, leave empty</td>
<td>NA</td>
</tr>
</tbody>
</table>

## EnvContext

The following is a list of ENV we support

-   DEV
-   UAT
-   LAB
-   PROD
-   TEST
-   PERF

EnvContext is crucial for SOA cloud registration. EnvContext is
specified in the Kubernetes namespace. Example namespaces with
environments

-   com-att-clientx-lab
-   com-att-clientx-test
-   com-att-clientx-dev

In coding, EnvContext comes from the Service
Object-&gt;metadata-&gt;namespace. IfGRMEdge is unable to parse the
value like in aeg-dfw-team, it will default to the value found in
grmedge-config configmap forPLATFORM\_RUNTIME\_GRMEDGE\_DEFAULT\_ENV.

## CPFRUN\_CLUSTER\_NAME Property

This property is crucial for GRM Edge Layering. It signifies that the
cluster is the master copy of all endpoints with this same cluster name
and that the next layer is the master copy for any other cluster
endpoint.

This property comes from the com-att-ocnp-cluster-info namespace
installed during cluster creation. If you wish to have this property
included in your own cluster and this namespace does not exist, here are
the steps required to create the details required to create this
namespace properly.

## Registering an endpoint as HTTPS or HTTP

To register an endpoint with a protocol, you need a port object in your
service definition with the name "https" or "http". http will be
registered as an http endpoint and vice versa. If you have 2 port
objects in your service definition, one can be http and the other can be
https. This will create 2 endpoints for your service (one http and
https).
