# Health Checks

-   1 [Introduction to Kubernetes health
    checks](#HealthChecks-external-IntroductiontoKuberneteshealthchecks)
-   2 [Introduction to AJSC Container and health
    Checks.](#HealthChecks-external-IntroductiontoAJSCContainerandhealthChecks.)
-   3 [Configuring the Probes for the Micro Services with liveliness and
    readiness
    probes](#HealthChecks-external-ConfiguringtheProbesfortheMicroServiceswithlivelinessandreadinessprobes)
    -   3.1 [Determine if the probe is already
        present](#HealthChecks-external-Determineiftheprobeisalreadypresent)
    -   3.2 [Configure the timing
        parameters](#HealthChecks-external-Configurethetimingparameters)
-   4 [Updating an AJSC7/ANSC/APSC service created with an earlier
    version of the
    seed](#HealthChecks-external-UpdatinganAJSC7/ANSC/APSCservicecreatedwithanearlierversionoftheseed)
    -   4.1 [Download appropriate file that contains the probes for the
        seed.](#HealthChecks-external-Downloadappropriatefilethatcontainstheprobesfortheseed.)
    -   4.2 [For M2E seed use](#HealthChecks-external-ForM2Eseeduse)
    -   4.3 [For Jersey, restlet, nonmodeled\_soap, cxf seeds
        use](#HealthChecks-external-ForJersey,restlet,nonmodeled_soap,cxfseedsuse)
    -   4.4 [For ANSC seed use](#HealthChecks-external-ForANSCseeduse)
    -   4.5 [Update deployment.yaml using content obtained from above
        appropriate
        file](#HealthChecks-external-Updatedeployment.yamlusingcontentobtainedfromaboveappropriatefile)
    -   4.6 [Validate Syntax](#HealthChecks-external-ValidateSyntax)
-   5 [Updating AJSC6 service to instrument with health
    checks](#HealthChecks-external-UpdatingAJSC6servicetoinstrumentwithhealthchecks)
    -   5.1 [Update the Yaml
        file](#HealthChecks-external-UpdatetheYamlfile)
    -   5.2 [Check the syntax](#HealthChecks-external-Checkthesyntax)
    -   5.3 [Configure the timing
        parameters](#HealthChecks-external-Configurethetimingparameters.1)

<a id="HealthChecks-external-IntroductiontoKuberneteshealthchecks"></a>

## Introduction to Kubernetes health checks

Kubernetes provides two types of health checks for the pods

|                 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Liveness Probe  | A liveness probe checks if the container in which it is configured is still running. If the liveness probe fails, the kubelet kills the container, which will be subjected to its restart policy. Set a liveness check by configuring the**template.spec.containers.livenessprobe**stanza of a pod configuration.                                                                                                                                                                                                |
| Readiness Probe | A readiness probe determines if a container is ready to service requests. If the readiness probe fails a container, the endpoints controller ensures the container has its IP address removed from the endpoints of all services. A readiness probe can be used to signal to the endpoints controller that even though a container is running, it should not receive any traffic from a proxy. Set a readiness check by configuring the**template.spec.containers.readinessprobe**stanza of a pod configuration. |

If the process in your container is able to crash on its own whenever it
encounters an issue or becomes unhealthy, you do not necessarily need a
liveness probe - the kubelet will automatically perform the correct
action in accordance with the RestartPolicy when the process crashes.

If you’d like your container to be killed and restarted if a probe
fails, then specify a LivenessProbe and a RestartPolicy
of**Always**or**OnFailure**.

If you’d like to start sending traffic to a pod only when a probe
succeeds, specify a ReadinessProbe. In this case, the ReadinessProbe may
be the same as the LivenessProbe, but the existence of the
ReadinessProbe in the spec means that the pod will start without
receiving any traffic and only start receiving traffic once the probe
starts succeeding.

If a container wants the ability to take itself down for maintenance,
you can specify a ReadinessProbe that checks an endpoint specific to
readiness which is different than the LivenessProbe.

A[Probe](https://godoc.org/k8s.io/kubernetes/pkg/api/v1#Probe)is a
diagnostic performed periodically by the kubelet on a container.
Specifically the diagnostic is one of
three[Handlers](https://godoc.org/k8s.io/kubernetes/pkg/api/v1#Handler):

-   `ExecAction`: executes a specified command inside the container
    expecting on success that the command exits with status code 0.
-   `TCPSocketAction`: performs a tcp check against the container’s IP
    address on a specified port expecting on success that the port is
    open.
-   `HTTPGetAction`: performs an HTTP Get against the container’s IP
    address on a specified port and path expecting on success that the
    response has a status code greater than or equal to 200 and less
    than 400.

Each probe will have one of three results:

-   `Success`: indicates that the container passed the diagnostic.
-   `Failure`: indicates that the container failed the diagnostic.
-   `Unknown`: indicates that the diagnostic failed so no action should
    be taken.

![](attachments/806428459/806428454.png)

<a id="HealthChecks-external-IntroductiontoAJSCContainerandhealthChecks."></a>

## <span class="underline">**Introduction to AJSC Container and health Checks.**</span>

Spring boot Actuator can beusedin AJSC tocheck thehealth of the
containerand canbe enhanced withminimal code changes . Spring Boot
Actuator includes a number of additional features to help you monitor
and manage your application when it’s pushed to production. You can
choose to manage and monitor your application using HTTP endpoints, with
JMX or even by remote shell (SSH or Telnet). Auditing, health and
metrics gathering can be automatically applied to your application. The
[user
guide](http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#production-ready)covers
the features in more detail.

Here’s some of the most common endpoints Spring Boot provides out of the
box:

-   */health*– Shows application health information (a
    simple*‘status’*when accessed over an unauthenticated connection or
    full message details when authenticated). It is sensitive by
    default.
-   */info –*Displays arbitrary application info. Not sensitive by
    default.
-   */metrics –*Shows ‘metrics’ information for the current application.
    It is also sensitive by default.
-   */trace –*Displays trace information (by default the last few HTTP
    requests).

You can find the full list of existing endpoints over[on the official
docs](http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#production-ready-endpoints).

We could use these spring boot endpoints with k8 readiness or liveness
probes with the http handler.

Here are some sample yaml files definitions for various types of health
handlers

Readiness Probe with exec handler

<table>
<thead>
<tr class="header">
<th><p>apiVersion: v1</p>
<p>kind: ReplicationController</p>
<p>metadata:</p>
<p>name: ajsc-exec-rc</p>
<p>spec:</p>
<p>replicas: 1</p>
<p>selector:</p>
<p>app: ajsc-exec-rc</p>
<p>template:</p>
<p>metadata:</p>
<p>labels:</p>
<p>app: ajsc-exec-rc</p>
<p>spec:</p>
<p>containers:</p>
<p>- name: ajsc-exec-rc</p>
<p>image: &lt;IMAGE_REGISTRY&gt;:5100/k8secinsecure:1.1</p>
<p>imagePullPolicy: Always</p>
<p>ports:</p>
<p>- containerPort: 8080</p>
<p>readinessProbe:</p>
<p>exec:</p>
<p>command:</p>
<p>- cat</p>
<p>- /tmp/health</p>
<p>initialDelaySeconds: 15</p>
<p>timeoutSeconds: 5</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

Liveness probe with socket handler

<table>
<thead>
<tr class="header">
<th><p>apiVersion: v1</p>
<p>kind: ReplicationController</p>
<p>metadata:</p>
<p>name: ajsc-socket-rc</p>
<p>spec:</p>
<p>replicas: 1</p>
<p>selector:</p>
<p>app: ajsc-socket-rc</p>
<p>template:</p>
<p>metadata:</p>
<p>labels:</p>
<p>app: ajsc-socket-rc</p>
<p>spec:</p>
<p>containers:</p>
<p>- name: ajsc-socket-rc</p>
<p>image: &lt;IMAGE_REGISTRY&gt;:5100/k8secinsecure:1.1</p>
<p>imagePullPolicy: IfNotPresent</p>
<p>ports:</p>
<p>- containerPort: 8080</p>
<p>livenessProbe:</p>
<p>tcpSocket:</p>
<p>port: 8081</p>
<p>initialDelaySeconds: 15</p>
<p>timeoutSeconds: 5</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

Liveness probe with httpget handler

<table>
<thead>
<tr class="header">
<th><p>apiVersion: v1</p>
<p>kind: ReplicationController</p>
<p>metadata:</p>
<p>name: ajsc-httpget-rc</p>
<p>spec:</p>
<p>replicas: 1</p>
<p>selector:</p>
<p>app: ajsc-httpget-rc</p>
<p>template:</p>
<p>metadata:</p>
<p>labels:</p>
<p>app: ajsc-httpget-rc</p>
<p>spec:</p>
<p>containers:</p>
<p>- name: ajsc-httpget-rc</p>
<p>image: &lt;IMAGE_REGISTRY&gt;:5100/k8secinsecure:1.1</p>
<p>imagePullPolicy: IfNotPresent</p>
<p>ports:</p>
<p>- containerPort: 8080</p>
<p>livenessProbe:</p>
<p>httpGet:</p>
<p>path: /web/info</p>
<p>port: 8080</p>
<p>httpHeaders:</p>
<p>- name: X-Custom-Header</p>
<p>value: Awesome</p>
<p>initialDelaySeconds: 15</p>
<p>timeoutSeconds: 5</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

<a id="HealthChecks-external-ConfiguringtheProbesfortheMicroServiceswithlivelinessandreadinessprobes"></a>

## Configuring the Probes for the Micro Services with liveliness and readiness probes

1.  ### Determine if the probe is already present

    Determine if the service created is already instrumented with the
    liveliness and readiness probes by examining the the deployment.yaml
    file under the directory \\templates\\k8s

and searching for the terms "livenessProbe" and "readinessProbe"for the
The AJSC, ANSC and APSC micro services.

If the probes are already present, please take note of the following
configurable parameters.

-   k8s\_readiness\_initialDelaySeconds : Specifies the time to wait
    before start probing the pod for the readiness.
-   k8s\_liveness\_initialDelaySeconds : Specifies the time to wait
    before start probing the pod for the liveliness.
-   k8s\_liveness\_readiness\_timeoutSeconds : Specifies the number of
    seconds to wait for the readiness or liveliness probe to respond.
-   k8s\_liveness\_readiness\_periodSeconds : Specifies the the
    recurrence time period in seconds for the probes. This would be the
    periodicity of the probes being exercised.  
      

<a id="HealthChecks-external-Configurethetimingparameters"></a>

### Configure the timing parameters

These parameters would need to be configured in the configrole and the
playbook of the service as below as per the timing requirements of the
micro service.

1.  The default timer values are provided in the file
    \\configrole\\defaults\\main.yaml  
    However if updating an older service , please add the following :  

    \# timing for liveness and readiness

    k8s\_readiness\_initialDelaySeconds: "300"

    k8s\_liveness\_initialDelaySeconds: "900"

    k8s\_liveness\_readiness\_timeoutSeconds: "30"

    k8s\_liveness\_readiness\_periodSeconds: "60"

      
      

2.  If needed, these timers can be customized In the file
    \\playbook\\inventory\\dev\\group\_vars\\all  
    or other file corresponding to the inventory in the playbook.  
    The following entries need to be added to configure the required
    timing parameters for the probes.

\# timing for liveness and readiness

k8s\_liveness\_initialDelaySeconds: "900"

k8s\_readiness\_initialDelaySeconds: "300"

k8s\_liveness\_readiness\_timeoutSeconds: "30"

k8s\_liveness\_readiness\_periodSeconds: "60"

**Please note that the parameters k8s\_liveness\_initialDelaySeconds and
k8s\_readiness\_initialDelaySeconds need to be tuned as per the service
startup time.**

**So if the service takes longer than 900 seconds to comeup
k8s\_liveness\_initialDelaySeconds needs to larger than 900.  
**

<a id="HealthChecks-external-UpdatinganAJSC7/ANSC/APSCservicecreatedwithanearlierversionoftheseed"></a>

## Updating an AJSC7/ANSC/APSC service created with an earlier version of the seed

For the AJSC 7 Micro services created with an earlier release version of
the seeds the following changes have to be done to make use of the
liveliness and readiness probes:

The services created from APSC Python seed had always been provisioned
with the probes. So there will not be a need to manually update the
service for the probes.

<a id="HealthChecks-external-Downloadappropriatefilethatcontainstheprobesfortheseed."></a>

### Download appropriate file that contains the probes for the seed.

<a id="HealthChecks-external-ForM2Eseeduse"></a>

### For M2E seed use

``` java
        livenessProbe:
          httpGet:
            path: /Services/mvc/health
            port: http
            scheme: HTTP
            httpHeaders:
              - name: X-Custom-Header
                value: Alive
          initialDelaySeconds: {{k8s_liveness_initialDelaySeconds}}
          timeoutSeconds: {{k8s_liveness_readiness_timeoutSeconds}}
          periodSeconds: {{k8s_liveness_readiness_periodSeconds}}
        readinessProbe:
          httpGet:
            path: /Services/mvc/health
            port: http
            scheme: HTTP
            httpHeaders:
              - name: X-Custom-Header
                value: Ready
          initialDelaySeconds: {{k8s_readiness_initialDelaySeconds}}
          timeoutSeconds: {{k8s_liveness_readiness_timeoutSeconds}}
          periodSeconds: {{k8s_liveness_readiness_periodSeconds}}          
```

<a id="HealthChecks-external-ForJersey,restlet,nonmodeled_soap,cxfseedsuse"></a>

### For Jersey, restlet, nonmodeled\_soap, cxf seeds use

``` java
        livenessProbe:
          httpGet:
            path: /mvc/health
            port: http
            httpHeaders:
              - name: X-Custom-Header
                value: Alive
          initialDelaySeconds: {{k8s_liveness_initialDelaySeconds}}
          timeoutSeconds: {{k8s_liveness_readiness_timeoutSeconds}}
          periodSeconds: {{k8s_liveness_readiness_periodSeconds}}
        readinessProbe:
          httpGet:
            path: /mvc/health
            port: http
            httpHeaders:
              - name: X-Custom-Header
                value: Ready
          initialDelaySeconds: {{k8s_readiness_initialDelaySeconds}}
          timeoutSeconds: {{k8s_liveness_readiness_timeoutSeconds}}
          periodSeconds: {{k8s_liveness_readiness_periodSeconds}}      
```

<a id="HealthChecks-external-ForANSCseeduse"></a>

### For ANSC seed use

``` java
        livenessProbe:
            httpGet:
              path: /rest/{{ANS_app_name}}/v1/metrics
              port: http
              scheme: HTTP
              httpHeaders:
                - name: X-Custom-Header
                  value: Alive
            initialDelaySeconds: {{k8s_liveness_readiness_initialDelaySeconds}}
            timeoutSeconds: {{k8s_liveness_readiness_timeoutSeconds}}
            periodSeconds: {{k8s_liveness_readiness_periodSeconds}}
          readinessProbe:
            httpGet:
              path: /rest/{{ANS_app_name}}/v1/metrics
              port: http
              scheme: HTTP
              httpHeaders:
                - name: X-Custom-Header
                  value: Ready
            initialDelaySeconds: {{k8s_liveness_readiness_initialDelaySeconds}}
            timeoutSeconds: {{k8s_liveness_readiness_timeoutSeconds}}
            periodSeconds: {{k8s_liveness_readiness_periodSeconds}} 
```

1.  ### Update deployment.yaml using content obtained from above appropriate file

    Update theThe file deployment.yaml under the configrole
    project,\\templates\\k8s as below :  
    Before the line  
    restartPolicy: Always  
    at the end of the file, insert the sections for livenessProbe and
    readinessProbe copied from this file :

2.  ### Validate Syntax

    Ensure that there are no errors by verifying the syntax of the
    updated deployment.yaml.  
      

configure the timing parameters for the probes as describes in the
section Configuring the Probe Timing Parameters above.

<a id="HealthChecks-external-UpdatingAJSC6servicetoinstrumentwithhealthchecks"></a>

## Updating AJSC6 service to instrument with health checks

1.  ### Update the Yaml file

    Update theThe file deployment.yaml under the configrole
    project,\\templates\\k8s as below :  
    Before the line  
    restartPolicy: Always  
    at the end of the file, insert the sections for livenessProbe and
    readinessProbe copied from this file :

    ``` java
            livenessProbe:
              httpGet:
                path: /health
                port: http
                scheme: HTTP
                httpHeaders:
                  - name: X-Custom-Header
                    value: Alive
              initialDelaySeconds: {{k8s_liveness_initialDelaySeconds}}
              timeoutSeconds: {{k8s_liveness_readiness_timeoutSeconds}}
              periodSeconds: {{k8s_liveness_readiness_periodSeconds}}
            readinessProbe:
              httpGet:
                path: /health
                port: http
                scheme: HTTP
                httpHeaders:
                  - name: X-Custom-Header
                    value: Ready
              initialDelaySeconds: {{k8s_readiness_initialDelaySeconds}}
              timeoutSeconds: {{k8s_liveness_readiness_timeoutSeconds}}
              periodSeconds: {{k8s_liveness_readiness_periodSeconds}}      
    ```

2.  ### Check the syntax

    Ensure that there are no errors by verifying the syntax of the
    updated deployment.yaml.

3.  ### Configure the timing parameters

    These parameters would need to be configured in the configrole and
    the playbook of the service as below as per the timing requirements
    of the micro service.

    1.  The default timer values are provided in the file
        \\configrole\\defaults\\main.yaml  
          
    2.  If needed, these timers can be customized In the file
        \\playbook\\inventory\\dev\\group\_vars\\all  
        or other file corresponding to the inventory in the playbook.  
        The following entries need to be added to configure the required
        timing parameters for the probes.

    \# timing for liveness and readiness

    k8s\_liveness\_initialDelaySeconds: "900"

    k8s\_readiness\_initialDelaySeconds: "300"

    k8s\_liveness\_readiness\_timeoutSeconds: "30"

    k8s\_liveness\_readiness\_periodSeconds: "60"

      
    configure the timing parameters for the probes as describes in the
    section Configuring the Probe Timing Parameters above.

## Attachments:

![](images/icons/bullet_blue.gif)
[health.png](attachments/806428459/806428454.png) (image/png)  
