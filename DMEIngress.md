# DMEIngress

-   [Introduction](#DMEIngress-external-Introduction)
-   [Input URL](#DMEIngress-external-InputURL)
-   [Additional Information](#DMEIngress-external-AdditionalInformation)
-   [Finding Your DMEIngress
    URI](#DMEIngress-external-FindingYourDMEIngressURI)
-   [Direct URI Support](#DMEIngress-external-DirectURISupport)
-   [301 Redirect](#DMEIngress-external-301Redirect)

<a id="DMEIngress-external-Introduction"></a>

## Introduction

DMEIngress is a standalone microservice designed to work only in the
kubernetes environment, that helps expose services to the outside world,
so that clients can call services without the need to use DME2
libraries. It will serve as intermediary level 7 ssl termination proxy
for client applications that do not participate in our infrastructure,
but seeking to access SOA Cloud or DME2 enabled services.DMEIngress can
be started on a host with a static port assigned on with the
service/deployment definitions, and it can delegate HTTP requests to
DME2 service providers on behalf of the client request.

Any services enabled and published on the same platform can be accessed
by DMEIngress. DMEIngress provides the same functionality as DME2, with
the same logic of failover, loadbalancing, dynamic discovery, and many
more.

Please refer to the child page on installing DMEIngress. DMEIngress is
not installed automatically on each cluster.

<a id="DMEIngress-external-InputURL"></a>

## Input URL

When calling a service through DMEIngress, you provide the DME2 URI as
the context path the proxy. The proxy will then take this URI and
perform the lookup to call an actual instance of the service on your
behalf. The ingress proxy will pass on any headers, query paramaters,
and any subContext information to the downstream DME2 service. For
example,

``` java
https://<proxyHost>:<proxyPort>/service=com.att.myservice/version=1.2.3/envContext=UAT/routeOffer=abc/subContext=/some/other/app/path?query-parm1=value1&query-parm2=value2 
or
https://<proxyHost>:<proxyPort>/service=com.att.myservice/version=1.2.3/envContext=UAT/partner=me/subContext=/some/other/app/path?query-parm1=value1&query-parm2=value2
```

Note that DMEIngress should only be started on https. It is crucial that
a valid signed cert is used.

Provided that DMEIngress is installed on the cluster, to make sure it's
fault tolerant, you can use any of the **available** master nodes of the
cluster. In case of connection failure from DME Ingress, client should
retry other master node ips.

After installation, DMEIngress usually starts at port 30998 with https
protocol as a pod in the com-att-ocnp-mgmt namespace.

DMEIngress will only be using TLSv1.2 to communicate on https.

<a id="DMEIngress-external-AdditionalInformation"></a>

## Additional Information

These query paramaters can be added to your request to provide some
specific information to the proxy. These specific query parms will NOT
be passed on to the service:

<table>
<thead>
<tr class="header">
<th><div>
<p>Parameter</p>
</div></th>
<th><div>
<p>Description</p>
</div></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>dme2.endpointreadtimeout</p></td>
<td><p>Read timeout to be used to access each endpoint</p></td>
</tr>
<tr class="even">
<td>dme2.exchangeroundtriptimeout</td>
<td>The total time used to serve each request. If DMEIngress cannot obtain a response within this timeout, it will return failure</td>
</tr>
<tr class="odd">
<td><p>dme2.convId</p></td>
<td><p>Optional conversationId that can be used to trace transactions for a request</p></td>
</tr>
<tr class="even">
<td>dme2.username</td>
<td>Username for calls to access BASIC auth enabled endpoint</td>
</tr>
<tr class="odd">
<td>dme2.password</td>
<td>Password for calls to access BASIC auth enabled endpoint</td>
</tr>
<tr class="even">
<td>version</td>
<td>Version of the desired service (Usually not used since version is usually passed in contextpath)</td>
</tr>
<tr class="odd">
<td>partner</td>
<td>Avalid client partner name that will allow partner affinity routing as configured by service provider routing config (Usually not used sincepartner is usually passed in contextpath)</td>
</tr>
<tr class="even">
<td>routeoffer</td>
<td>Routeoffer of the desired service (Usually not used since routeoffer is usually passed in contextpath)</td>
</tr>
<tr class="odd">
<td>subContext</td>
<td>subContext to be appended for request along with context set with published endpoint (Usually not used since subcontext is usually passed in contextpath)</td>
</tr>
</tbody>
</table>

<a id="DMEIngress-external-FindingYourDMEIngressURI"></a>

## Finding Your DMEIngress URI

    https://<proxyHost>:<proxyPort>/service=com.att.myservice/version=1.2.3/envContext=UAT/routeOffer=abc/subContext=/some/other/app/path?query-parm1=value1&query-parm2=value2 

The above URI is what you use to send requests to DMEIngress.

ProxyHost is usually the master node of the cluster DMEIngress is in. We
recommend using the master node as the proxyHost. In reality, any node
in that cluster can be the proxyHost.

ProxyPort is 30998 unless otherwise told. DMEIngress has a reserved port
of 30998 on most clusters.

Service/Version/envContext/routeOffer can be found when you're service
is properly registered. Here are a few ways to find the values -

![](images/icons/grey_arrow_down.png)Find them in
GRM GUI

In GRM GUI, right click on that service endpoint, and select details -
You'll see the servicename, version, routeoffer on the details.
envContext will be the env you selected when you log into GRM GUI.

![](images/icons/grey_arrow_down.png)Find them
through GRM-Edge on the cluster

On the cluster the service is in, execute

    curl -k https://localhost:31998/GRMLWPService/v1/serviceEndPoint/getFromCache?serviceName=<serviceName>

You should be given a json return of endpoints registered as the
&lt;serviceName&gt; you provided.

For example -

``` java
{
    "serviceEndPointList": [{
            "name": "com.att.ocnp.mgmt.dmeingress-ui-test",
            "version": {
                "major": 1,
                "minor": 0,
                "patch": "0"
            },
            "hostAddress": "<ip_address>",
            "listenPort": "30990",
            "latitude": "1.0",
            "longitude": "1.0",
            "registrationTime": "2017-11-02T18:43:59.465+0000",
            "expirationTime": "9999-10-09T18:43:59.467+0000",
            "contextPath": "/",
            "routeOffer": "DEFAULT",
            "statusInfo": {
                "status": "RUNNING"
            },
            "eventStatusInfo": {
                "status": "RUNNING"
            },
            "validatorStatusInfo": {
                "status": "RUNNING"
            },
            "operationalInfo": {
                "createdBy": "edge",
                "updatedBy": "edge",
                "createdTimestamp": "2017-11-02T18:43:59.465+0000",
                "updatedTimestamp": "2017-11-02T18:43:59.465+0000"
            },
            "protocol": "http",
            "properties": [{
                    "name": "Environment",
                    "value": "LAB"
                }, {
                    "name": "cpfrun_cluster_name",
                    "value": "CI-PDK1--GRM2714"
                }, {
                    "name": "Kubernetes Namespace",
                    "value": "com-att-ocnp-mgmt"
                }
            ],
            "disableType": []
        }
    ]
}
```

In this case,"name" corresponds to the serviceName. You should combine
the versions into one. In this example, version you should put in
DMEIngress URI is 1.0.0.

"routeOffer" is DEFAULT in this example. envContext will be the
Environment property inside "properties". In this case, it is LAB.

subContext in the DMEIngress URI refers to the context path you used to
call the service. For example, if you call the service directly at
"http://someHost.att.com:12345/web/service/getID", then
"/web/service/getID" is the subContext you should put in DMEIngress URI.

Similiar to subContext, "query-parm" in the DMEIngress URI example in
this wiki refers to the regular query parameters you would put as if
you're calling the service directly.

<a id="DMEIngress-external-DirectURISupport"></a>

## Direct URI Support

DMEIngress can also talk directly to a service if the host, port,
contextpath, and other details are already known for that service. This
is however, not a suggested approach to use DMEIngress.

For example, if we already know the service is listening on
somehost.att.com and port 12345, and we need to use contextpath
/web/service/get and query params user=abc@csp.att.com, then we can use
this DMEIngress URI:

``` java
https://<proxyHost>:<proxyPort>/service=somehost.att.com/port=12345/web/service/get?user=abc@csp.att.com
```

This negates the benefit of dynamic discovery of DMEIngress, so it is
not sugggested. However, it can be useful when testing connections
through DMEIngress to the specfic service. This method only works if the
endpoint is http, not any other protocols.

<a id="DMEIngress-external-301Redirect"></a>

## 301 Redirect

Starting with DMEIngress version 2.0.5, DMEIngress can send back 301
redirect instead of sending the request for you. This can be useful for
certain UI applications.

Warning: Using this feature means the browser URI bar will show the
direct URI, not the DMEIngress URI anymore after redirect.

To enable this feature, DMEIngress version 2.0.5+ must be installed on
the cluster. Clients should add /ingressUIRedirect=true to the
DMEIngress URI contextpath, or ?ingressUIRedirect=true to the end of the
DMEIngress URI, so the example on the top of the page becomes

``` java
https://<proxyHost>:<proxyPort>/service=com.att.myservice/version=1.2.3/envContext=UAT/routeOffer=abc/ingressUIRedirect=true/subContext=/some/other/app/path?query-parm1=value1&query-parm2=value2 
or
https://<proxyHost>:<proxyPort>/service=com.att.myservice/version=1.2.3/envContext=UAT/partner=me/subContext=/some/other/app/path?query-parm1=value1&query-parm2=value2&ingressUIRedirect=true
```
