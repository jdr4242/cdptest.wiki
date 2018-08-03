# Alert Manager Documentation

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th>Contents</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><div class="content-wrapper">
<div class="toc-macro rbtoc1532702027743">
<ul>
<li><a href="#AlertManagerDocumentation-external-AlertManager">AlertManager</a>
<ul>
<li><a href="#AlertManagerDocumentation-external-Grouping">Grouping</a></li>
<li><a href="#AlertManagerDocumentation-external-Inhibition">Inhibition</a></li>
<li><a href="#AlertManagerDocumentation-external-Silences">Silences</a></li>
<li><a href="#AlertManagerDocumentation-external-Clientbehavior">Client behavior</a></li>
</ul></li>
<li><a href="#AlertManagerDocumentation-external-AnnotatedConfiguration">Annotated Configuration</a></li>
</ul>
</div>
</div></td>
</tr>
</tbody>
</table>

<a id="AlertManagerDocumentation-external-AlertManager"></a>

## AlertManager

The[Alertmanager](https://github.com/prometheus/alertmanager)handles
alerts sent by client applications such as the Prometheus server. It
takes care of deduplicating, grouping, and routing them to the correct
receiver integration such as email, PagerDuty, or OpsGenie. It also
takes care of silencing and inhibition of alerts.

<a id="AlertManagerDocumentation-external-Grouping"></a>

### Grouping

Grouping categorizes alerts of similar nature into a single
notification. This is especially useful during larger outages when many
systems fail at once and hundreds to thousands of alerts may be firing
simultaneously.

****

**Example:**Dozens or hundreds of instances of a service are running in
your cluster when a network partition occurs. Half of your service
instances can no longer reach the database. Alerting rules in Prometheus
were configured to

send an alert for each service instance if it cannot communicate with
the database. As a result hundreds of alerts are sent to Alertmanager.

As a user, one only wants to get a single page while still being able to
see exactly which service instances were affected. Thus one can
configure Alertmanager to group alerts by their cluster and alertname so
it sends a single compact notification.

Grouping of alerts, timing for the grouped notifications, and the
receivers of those notifications are configured by a routing tree in the
configuration file.

<a id="AlertManagerDocumentation-external-Inhibition"></a>

### Inhibition

Inhibition is a concept of suppressing notifications for certain alerts
if certain other alerts are already firing.

****

**Example:**An alert is firing that informs that an entire cluster is
not reachable. Alertmanager can be configured to mute all other alerts
concerning this cluster if that particular alert is firing. This
prevents notifications for

hundreds or thousands of firing alerts that are unrelated to the actual
issue. Inhibitions are configured through the Alertmanager's
configuration file.

<a id="AlertManagerDocumentation-external-Silences"></a>

### Silences

Silences are a straightforward way to simply mute alerts for a given
time. A silence is configured based on matchers, just like the routing
tree. Incoming alerts are checked whether they match all the equality or
regular

expression matchers of an active silence. If they do, no notifications
will be sent out for that alert.Silences are configured in the web
interface of the Alertmanager.

<a id="AlertManagerDocumentation-external-Clientbehavior"></a>

### Client behavior

The Alertmanager has special requirements for behavior of its client.
Those are only relevant for advanced use cases where Prometheus is not
used to send alerts.

<a id="AlertManagerDocumentation-external-AnnotatedConfiguration"></a>

## Annotated Configuration

<table>
<thead>
<tr class="header">
<th>Code</th>
<th>Notes By Line</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><div class="content-wrapper">
<div class="code panel pdl" style="border-width: 1px;">
<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">
<strong>alert manager configuration</strong>
</div>
<div class="codeContent panelContent pdl">
<div class="sourceCode" id="cb1" data-syntaxhighlighter-params="brush: java; gutter: true; theme: Confluence" data-theme="Confluence" style="brush: java; gutter: true; theme: Confluence"><pre class="sourceCode java"><code class="sourceCode java"><a class="sourceLine" id="cb1-1" data-line-number="1">global:</a>
<a class="sourceLine" id="cb1-2" data-line-number="2">  smtp_smarthost: &#39;&lt;smtp_fqdn&gt;:<span class="dv">25</span>&#39;</a>
<a class="sourceLine" id="cb1-3" data-line-number="3">  smtp_from: &#39;Kubernetes Alerts &lt;cdp-infradev<span class="at">@list</span>.<span class="fu">att</span>.<span class="fu">com</span>&gt;&#39;</a>
<a class="sourceLine" id="cb1-4" data-line-number="4">  smtp_auth_username: &#39;alertmanager&#39;</a>
<a class="sourceLine" id="cb1-5" data-line-number="5">  smtp_auth_password: &#39;password&#39;</a>
<a class="sourceLine" id="cb1-6" data-line-number="6">  smtp_require_tls: <span class="kw">false</span></a>
<a class="sourceLine" id="cb1-7" data-line-number="7">  </a>
<a class="sourceLine" id="cb1-8" data-line-number="8">route:</a>
<a class="sourceLine" id="cb1-9" data-line-number="9">  receiver: &#39;cdp-infradev&#39;</a>
<a class="sourceLine" id="cb1-10" data-line-number="10">  group_by: [&#39;alertname&#39;, &#39;service&#39;, &#39;severity&#39; ,&#39;cluster&#39;, &#39;namespace&#39;, &#39;platform&#39;, &#39;environment&#39;]</a>
<a class="sourceLine" id="cb1-11" data-line-number="11">  group_wait: 30s</a>
<a class="sourceLine" id="cb1-12" data-line-number="12">  group_interval: 5m</a>
<a class="sourceLine" id="cb1-13" data-line-number="13">  repeat_interval: 12h</a>
<a class="sourceLine" id="cb1-14" data-line-number="14"></a>
<a class="sourceLine" id="cb1-15" data-line-number="15">  routes:</a>
<a class="sourceLine" id="cb1-16" data-line-number="16">  - match_re:</a>
<a class="sourceLine" id="cb1-17" data-line-number="17">      cluster: ci-.*</a>
<a class="sourceLine" id="cb1-18" data-line-number="18">    receiver: &#39;CI&#39;    </a>
<a class="sourceLine" id="cb1-19" data-line-number="19">  </a>
<a class="sourceLine" id="cb1-20" data-line-number="20">  - match:</a>
<a class="sourceLine" id="cb1-21" data-line-number="21">       service: node</a>
<a class="sourceLine" id="cb1-22" data-line-number="22">    receiver: &#39;cdp-infradev&#39; </a>
<a class="sourceLine" id="cb1-23" data-line-number="23">    routes:</a>
<a class="sourceLine" id="cb1-24" data-line-number="24">    - match:</a>
<a class="sourceLine" id="cb1-25" data-line-number="25">        platform: nonprod</a>
<a class="sourceLine" id="cb1-26" data-line-number="26">      receiver: &#39;cdp-nonprod-act&#39;</a>
<a class="sourceLine" id="cb1-27" data-line-number="27">    - match:</a>
<a class="sourceLine" id="cb1-28" data-line-number="28">        platform: prod</a>
<a class="sourceLine" id="cb1-29" data-line-number="29">      receiver: &#39;cdp-prod-act&#39;</a>
<a class="sourceLine" id="cb1-30" data-line-number="30"></a>
<a class="sourceLine" id="cb1-31" data-line-number="31">  - match_re:</a>
<a class="sourceLine" id="cb1-32" data-line-number="32">      namespace: com-att<span class="dv">-27531</span>-dev.*</a>
<a class="sourceLine" id="cb1-33" data-line-number="33">    receiver: &#39;com-att<span class="dv">-27531</span>-dev&#39;</a>
<a class="sourceLine" id="cb1-34" data-line-number="34"></a>
<a class="sourceLine" id="cb1-35" data-line-number="35">inhibit_rules:</a>
<a class="sourceLine" id="cb1-36" data-line-number="36">- source_match:</a>
<a class="sourceLine" id="cb1-37" data-line-number="37">    alertname: &#39;OCNPKubeStateMetricsUnreachable&#39;</a>
<a class="sourceLine" id="cb1-38" data-line-number="38">  target_match_re:</a>
<a class="sourceLine" id="cb1-39" data-line-number="39">    alertname: &#39;.*Down&#39;</a>
<a class="sourceLine" id="cb1-40" data-line-number="40">  equal: [&#39;cluster&#39;]   </a>
<a class="sourceLine" id="cb1-41" data-line-number="41">  </a>
<a class="sourceLine" id="cb1-42" data-line-number="42">- source_match:</a>
<a class="sourceLine" id="cb1-43" data-line-number="43">    alertname: &#39;OCNPKubeStateMetricsScaledDown&#39;</a>
<a class="sourceLine" id="cb1-44" data-line-number="44">  target_match_re:</a>
<a class="sourceLine" id="cb1-45" data-line-number="45">    alertname: &#39;.*Down&#39;</a>
<a class="sourceLine" id="cb1-46" data-line-number="46">  equal: [&#39;cluster&#39;]  </a>
<a class="sourceLine" id="cb1-47" data-line-number="47">  </a>
<a class="sourceLine" id="cb1-48" data-line-number="48">- source_match:</a>
<a class="sourceLine" id="cb1-49" data-line-number="49">    severity: &#39;critical&#39;</a>
<a class="sourceLine" id="cb1-50" data-line-number="50">  target_match:</a>
<a class="sourceLine" id="cb1-51" data-line-number="51">    severity: &#39;minor&#39;</a>
<a class="sourceLine" id="cb1-52" data-line-number="52">  equal: [&#39;cluster&#39;] </a>
<a class="sourceLine" id="cb1-53" data-line-number="53"></a>
<a class="sourceLine" id="cb1-54" data-line-number="54">receivers:</a>
<a class="sourceLine" id="cb1-55" data-line-number="55">- name: &#39;cdp-infradev&#39;</a>
<a class="sourceLine" id="cb1-56" data-line-number="56">  email_configs:</a>
<a class="sourceLine" id="cb1-57" data-line-number="57">  - to: &#39;cdp-infradev<span class="at">@list</span>.<span class="fu">att</span>.<span class="fu">com</span>&#39;</a>
<a class="sourceLine" id="cb1-58" data-line-number="58">    headers: { &#39;Subject&#39;: &#39;Monitor-Infradev-Alert: {{ .<span class="fu">GroupLabels</span>.<span class="fu">alertname</span> }}&#39; }</a></code></pre></div>
</div>
</div>
</div></td>
<td><div class="table-wrap">
<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Lines</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>1</td>
<td><p>The global section defines properties that are true for all of alert manager. In this case primarily email config</p></td>
</tr>
<tr class="even">
<td><p>2-6</p></td>
<td>Configuration details for sending emails.</td>
</tr>
<tr class="odd">
<td>8</td>
<td>The route section defines all of our matching rules and determine what receiver an alert should be <strong>route</strong>d to</td>
</tr>
<tr class="even">
<td>9-13</td>
<td>This is the default routing role. If no route in <code>routes</code> is matched, this is what the alert gets sent to</td>
</tr>
<tr class="odd">
<td>9</td>
<td>The name of the receiver to send to</td>
</tr>
<tr class="even">
<td>10</td>
<td>The alerts to group by. Alerts are grouped if all of the values for the listed keys are equal.</td>
</tr>
<tr class="odd">
<td>11</td>
<td>The amount of time to wait to see if any more alerts come in matching the group</td>
</tr>
<tr class="even">
<td>12</td>
<td><p>The amount of time to wait before sending new alerts if an alert has already been sent for that group</p></td>
</tr>
<tr class="odd">
<td>13</td>
<td>The amount of time to wait between fireing alerts before sending another alert.</td>
</tr>
<tr class="even">
<td>15</td>
<td>The list of all alerting routes to attempt to match</td>
</tr>
<tr class="odd">
<td>16</td>
<td><p>Performs a regular expression match on the following tags to see if this route should be taken. If a route is taken, no other routes are processed unless explicitly told to continue.</p></td>
</tr>
<tr class="even">
<td>17</td>
<td>This rule matches when the cluster label contains the pattern <code>ci-.*</code></td>
</tr>
<tr class="odd">
<td>18</td>
<td>The reciever to send this rule to</td>
</tr>
<tr class="even">
<td>20</td>
<td><p>Matches the string exactly (==)</p></td>
</tr>
<tr class="odd">
<td>21</td>
<td>The key value par to check</td>
</tr>
<tr class="even">
<td>23-29</td>
<td><p>Possible sub routes to take. These are evaluated only if the match on line 20 is true. If none of these are true, the reciever on line 22 is used.<br />
For this, we are changing the receiver based on the platform</p></td>
</tr>
<tr class="odd">
<td>31</td>
<td>Regular expression match based on namespace. This rule states:<br />
&quot;Any rule that has not yet been processed and has this namespace label should be sent to the default receiver for that namespace&quot;</td>
</tr>
<tr class="even">
<td>35</td>
<td>A list of inhibition rules, detailing when alerts should be inhibited. They will still show up in the dashboard but no receiver will be contacted</td>
</tr>
<tr class="odd">
<td>35-39</td>
<td>If <code>OCNPKubeStateMetricsScaledDown</code> is firing, do not send alerts with the same cluster and where the alertname regex contains <code>.*Down</code></td>
</tr>
<tr class="even">
<td>48-52</td>
<td>If there are alerts firing with a severity of <code>critical</code> don't send any alerts in the same cluster where the severity is <code>minor</code></td>
</tr>
<tr class="odd">
<td>54</td>
<td>A list of receivers to route to</td>
</tr>
<tr class="even">
<td>55</td>
<td>The name of the receiver that was referenced in routes</td>
</tr>
<tr class="odd">
<td>56</td>
<td>The configuration type for that reciever. Any additional configuration details for that receiver are listed below</td>
</tr>
<tr class="even">
<td>57</td>
<td>The a string representing the list of recipients to send the alert to</td>
</tr>
<tr class="odd">
<td>58</td>
<td>Any additional headers. In this case we are just setting the subject<br />
Alert manager has some templating for values wrapped by <code>{{ }}</code>. This will insert the alert name in the subject</td>
</tr>
</tbody>
</table>
</div></td>
</tr>
<tr class="even">
<td></td>
<td></td>
</tr>
</tbody>
</table>

  
  

``` java
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-alertmanager
  namespace: com-att-ocnp-mgmt
data:
  alertmanager.yml: |-
    global:
      smtp_smarthost: 'smtp.it.att.com:25'
      smtp_from: 'Kubernetes Alerts <cdp-infradev@list.att.com>'
      smtp_auth_username: 'alertmanager'
      smtp_auth_password: 'password'
      smtp_require_tls: false
    route:
      receiver: 'cdp-infradev'
      group_by: ['alertname', 'service', 'severity' ,'cluster', 'namespace', 'platform', 'environment']
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 12h
      routes:
      - match_re:
          cluster: ci-.*
        receiver: 'CI'
      - match:
           service: node
        receiver: 'cdp-infradev'
        routes:
        # sub route for prod, nonprod
        - match:
            platform: nonprod
          receiver: 'cdp-nonprod-act'
        - match:
            platform: prod
          receiver: 'cdp-prod-act'
      - match:
           namespace: com-att-ocnp-mgmt
        receiver: 'cdp-infradev'
        routes:
        - match_re:
            alertname: .*Down
          receiver: 'cdp-infradev'
          routes:
          - match:
              platform: nonprod
            receiver: 'cdp-nonprod-act'
          - match:
              platform: prod
            receiver: 'cdp-prod-act'
...
        - match_re:
          namespace: com-att-27531-dev.*
        receiver: 'com-att-27531-dev'
        # Inhibition rules allow to mute a set of alerts given that another alert is firing.
    # We use this to mute any components going down notifications if kubestate metrics is down.
    # For specific scenario of kube-state-metrics can't be reached
    inhibit_rules:
    - source_match:
        alertname: 'OCNPKubeStateMetricsUnreachable'
      target_match_re:
        alertname: '.*Down'
      # Apply inhibition to alerts in this cluster
      equal: ['cluster']             # We use this to mute any components going down notifications if kubestate metrics is down.
    # For specific scenario of when kube-state-metrics has been scaled down
    # This will inhibit itself since it was scaled done by cluster admin
    - source_match:
        alertname: 'OCNPKubeStateMetricsScaledDown'
      target_match_re:
        alertname: '.*Down'
      # Apply inhibition to alerts in this cluster
      equal: ['cluster']            # We use this to mute any minor-level notifications if we already have critical alerts
    - source_match:
        severity: 'critical'
      target_match:
        severity: 'minor'
      # Apply inhibition if the cluster is the same.
      equal: ['cluster']
         receivers:
         - name: 'cdp-infradev'
      email_configs:
      - to: 'cdp-infradev@list.att.com'
        headers: { 'Subject': 'Monitor-Infradev-Alert: {{ .GroupLabels.alertname }} @ {{ .GroupLabels.platform }}-{{ .GroupLabels.environment }}/{{ .GroupLabels.cluster }} on {{ .GroupLabels.namespace }}:{{ .GroupLabels.service }}' }
    - name: 'cdp-infratest'
      email_configs:
      - to: 'cdp-infratest@list.att.com'
        headers: { 'Subject': 'Monitor-Infratest-Alert: {{ .GroupLabels.alertname }} @ {{ .GroupLabels.platform }}-{{ .GroupLabels.environment }}/{{ .GroupLabels.cluster }} on {{ .GroupLabels.namespace }}:{{ .GroupLabels.service }}' }
    - name: 'cdp-nonprod'
      email_configs:
      - to: 'cdp-nonprod@list.att.com'
        headers: { 'Subject': 'Monitor-Nonprod-Alert: {{ .GroupLabels.alertname }} @ {{ .GroupLabels.platform }}-{{ .GroupLabels.environment }}/{{ .GroupLabels.cluster }} on {{ .GroupLabels.namespace }}:{{ .GroupLabels.service }}' }
```
