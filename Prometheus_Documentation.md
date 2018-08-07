# Prometheus Documentation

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
<div class="toc-macro rbtoc1532702036523">
<ul>
<li><a href="#PrometheusDocumentation-external-Overview">Overview</a></li>
<li><a href="#PrometheusDocumentation-external-Architecture">Architecture</a></li>
<li></li>
<li><a href="#PrometheusDocumentation-external-DataModel">Data Model</a>
<ul>
<li><a href="#PrometheusDocumentation-external-Metricnamesandlabels">Metric names and labels</a></li>
<li><a href="#PrometheusDocumentation-external-Notation">Notation</a></li>
</ul></li>
<li><a href="#PrometheusDocumentation-external-MetricTypes">Metric Types</a>
<ul>
<li><a href="#PrometheusDocumentation-external-Counter">Counter</a></li>
<li><a href="#PrometheusDocumentation-external-Gauge">Gauge</a></li>
<li><a href="#PrometheusDocumentation-external-Histogram">Histogram</a></li>
<li><a href="#PrometheusDocumentation-external-Summary">Summary</a></li>
</ul></li>
<li><a href="#PrometheusDocumentation-external-JobsandInstances">Jobs and Instances</a>
<ul>
<li><a href="#PrometheusDocumentation-external-Automaticallygeneratedlabelsandtimeseries">Automatically generated labels and time series</a></li>
</ul></li>
<li><a href="#PrometheusDocumentation-external-Querying">Querying</a>
<ul>
<li><a href="#PrometheusDocumentation-external-Expressionlanguagedatatypes">Expression language data types</a></li>
<li><a href="#PrometheusDocumentation-external-Simpletimeseriesselection">Simple time series selection</a></li>
<li><a href="#PrometheusDocumentation-external-Usingfunctions,operators,etc.">Using functions, operators, etc.</a></li>
</ul></li>
<li><a href="#PrometheusDocumentation-external-Visualization">Visualization</a></li>
<li><a href="#PrometheusDocumentation-external-Configuration">Configuration</a>
<ul>
<li><a href="#PrometheusDocumentation-external-Configurationfile">Configuration file</a></li>
</ul></li>
<li><a href="#PrometheusDocumentation-external-Storage">Storage</a>
<ul>
<li><a href="#PrometheusDocumentation-external-Operationalaspects">Operational aspects</a></li>
<li><a href="#PrometheusDocumentation-external-On-disklayout">On-disk layout</a></li>
<li><a href="#PrometheusDocumentation-external-Remotestorageintegrations">Remote storage integrations</a></li>
<li><a href="#PrometheusDocumentation-external-Overview.1">Overview</a></li>
<li><a href="#PrometheusDocumentation-external-Settingsforverylongretentiontime">Settings for very long retention time</a></li>
<li><a href="#PrometheusDocumentation-external-Crashrecovery">Crash recovery</a></li>
<li><a href="#PrometheusDocumentation-external-Helpfulmetrics">Helpful metrics</a></li>
</ul></li>
<li><a href="#PrometheusDocumentation-external-Federation">Federation</a>
<ul>
<li><a href="#PrometheusDocumentation-external-Usecases">Use cases</a>
<ul>
<li><a href="#PrometheusDocumentation-external-Hierarchicalfederation">Hierarchical federation</a></li>
<li><a href="#PrometheusDocumentation-external-Cross-servicefederation">Cross-service federation</a></li>
</ul></li>
<li><a href="#PrometheusDocumentation-external-Configuringfederation">Configuring federation</a></li>
</ul></li>
<li><a href="#PrometheusDocumentation-external-Alerting">Alerting</a>
<ul>
<li><a href="#PrometheusDocumentation-external-Overview.2">Overview</a></li>
<li><a href="#PrometheusDocumentation-external-AlertManager">AlertManager</a></li>
</ul></li>
<li><a href="#PrometheusDocumentation-external-AlertingRules">Alerting Rules</a>
<ul>
<li><a href="#PrometheusDocumentation-external-Definingalertingrules">Defining alerting rules</a>
<ul>
<li><a href="#PrometheusDocumentation-external-Templating">Templating</a></li>
</ul></li>
</ul></li>
<li><a href="#PrometheusDocumentation-external-RecordingRules">Recording Rules</a></li>
<li><a href="#PrometheusDocumentation-external-UsefulLinks">Useful Links</a></li>
<li><a href="#PrometheusDocumentation-external-VideosandTalks">Videos and Talks</a></li>
</ul>
</div>
</div></td>
</tr>
</tbody>
</table>

<a id="PrometheusDocumentation-external-Overview"></a>

# Overview

Prometheus is an open-source systems monitoring and alerting toolkit
originally built at SoundCloud. It is now a standalone open source
project and maintained independently of any company.

To emphasize this and clarify the project's governance structure,
Prometheus joined the Cloud Native Computing Foundation in 2016 as the
second hosted project after Kubernetes.

Prometheus's main features are:

-   a multi-dimensional data model (time series identified by metric
    name and key/value pairs)
-   a flexible query language to leverage this dimensionality
-   no reliance on distributed storage; single server nodes are
    autonomous
-   time series collection happens via a pull model over HTTP
-   targets are discovered via service discovery or static configuration
-   multiple modes of graphing and dashboarding support

Everything That will be on this document is pulled straight from the
[prometheus](https://prometheus.io) main site(as of 05/03/18 prom
version 2.2.1). I have just pulled out the information that is
instrumental in understanding prometheus

and also added videos and links to help expand your knowledge base.

<a id="PrometheusDocumentation-external-Architecture"></a>

# Architecture

![](attachments/806428358/806428341.png)

<a id="PrometheusDocumentation-external-"></a>

<a id="PrometheusDocumentation-external-DataModel"></a>

# Data Model

Prometheus fundamentally stores all data as [*time
series*](http://en.wikipedia.org/wiki/Time_series): streams of
timestamped values belonging to the same metric and the same set of
labeled dimensions

<a id="PrometheusDocumentation-external-Metricnamesandlabels"></a>

## Metric names and labels

Every time series is uniquely identified by its *metric name* and a set
of *key-value pairs*, also known as *labels*.

The *metric name* specifies the general feature of a system that is
measured (e.g. `http_requests_total` - the total number of HTTP requests
received).

It may contain ASCII letters and digits, as well as underscores and
colons. It must match the regex `[a-zA-Z_:][a-zA-Z0-9_:]*`.

Labels enable Prometheus's dimensional data model: any given combination
of labels for the same metric name identifies a particular dimensional
instantiation of

that metric (for example: all HTTP requests that used the method `POST`
to the `/api/tracks` handler). The query language allows filtering and
aggregation based on

these dimensions. Changing any label value, including adding or removing
a label, will create a new time series. Label names may contain ASCII
letters, numbers,

as well as underscores. They must match the regex
`[a-zA-Z_][a-zA-Z0-9_]*`. Label names beginning with `__` are reserved
for internal use.

<a id="PrometheusDocumentation-external-Notation"></a>

## Notation

Given a metric name and a set of labels, time series are frequently
identified using this notation:

``` java
<metric name>{<label name>=<label value>, ...}
```

For example, a time series with the metric name
`api_http_requests_total` and the labels `method="POST"` and
`handler="/messages"` could be written like this:

``` java
api_http_requests_total{method="POST", handler="/messages"}
```

<a id="PrometheusDocumentation-external-MetricTypes"></a>

# Metric Types

These our the 4 core metrics types. It is important to understand the
difference so that you know how to quey them.

<a id="PrometheusDocumentation-external-Counter"></a>

## Counter

A *counter* is a cumulative metric that represents a single numerical
value that only ever goes up. A counter is typically used to count
requests served, tasks completed, errors occurred, etc.

Counters should not be used to expose current counts of items whose
number can also go down, e.g. the number of currently running
goroutines. Use gauges for this use case.

<a id="PrometheusDocumentation-external-Gauge"></a>

## Gauge

A *gauge* is a metric that represents a single numerical value that can
arbitrarily go up and down.

Gauges are typically used for measured values like temperatures or
current memory usage, but also "counts" that can go up and down, like
the number of running goroutines.

<a id="PrometheusDocumentation-external-Histogram"></a>

## Histogram

A *histogram* samples observations (usually things like request
durations or response sizes) and counts them in configurable buckets. It
also provides a sum of all observed values.

A histogram with a base metric name of `<basename>` exposes multiple
time series during a scrape:

-   cumulative counters for the observation buckets, exposed as
    `<basename>_bucket{le="<upper inclusive bound>"}`
-   the **total sum** of all observed values, exposed as
    `<basename>_sum`
-   the **count** of events that have been observed, exposed as
    `<basename>_count` (identical to `<basename>_bucket{le="+Inf"}`
    above)

Use the `histogram_quantile()` function to calculate quantiles from
histograms or even aggregations of histograms. A histogram is also
suitable to calculate an Apdex score.

When operating on buckets, remember that the histogram is cumulative.
See histograms and summaries for details of histogram usage and
differences to summaries.

<a id="PrometheusDocumentation-external-Summary"></a>

## Summary

Similar to a *histogram*, a *summary* samples observations (usually
things like request durations and response sizes). While it also
provides a total count of observations and a sum of all

observed values, it calculates configurable quantiles over a sliding
time window. A summary with a base metric name of `<basename>` exposes
multiple time series during a scrape:

-   streaming **φ-quantiles** (0 ≤ φ ≤ 1) of observed events, exposed as
    `<basename>{quantile="<φ>"}`
-   the **total sum** of all observed values, exposed as
    `<basename>_sum`
-   the **count** of events that have been observed, exposed as
    `<basename>_count`

<a id="PrometheusDocumentation-external-JobsandInstances"></a>

# Jobs and Instances

In Prometheus terms, any individually scraped target is called an
*instance*, usually corresponding to a single process. A collection of
instances of the same type (replicated for scalability or reliability)
is called a *job*.

For example, an API server job with four replicated instances:

-   job: `api-server`
    -   instance 1: `1.2.3.4:5670`
    -   instance 2: `1.2.3.4:5671`
    -   instance 3: `5.6.7.8:5670`
    -   instance 4: `5.6.7.8:5671`

<a id="PrometheusDocumentation-external-Automaticallygeneratedlabelsandtimeseries"></a>

## Automatically generated labels and time series

When Prometheus scrapes a target, it attaches some labels automatically
to the scraped time series which serve to identify the scraped target:

-   `job`: The configured job name that the target belongs to.
-   `instance`: The `<host>:<port>` part of the target's URL that was
    scraped.

If either of these labels are already present in the scraped data, the
behavior depends on the `honor_labels` configuration option. See the
scrape configuration documentation for more information.

For each instance scrape, Prometheus stores a sample in the following
time series:

-   `up{job="<job-name>", instance="<instance-id>"}`: `1` if the
    instance is healthy, i.e. reachable, or `0` if the scrape failed.
-   `scrape_duration_seconds{job="<job-name>", instance="<instance-id>"}`:
    duration of the scrape.
-   `scrape_samples_post_metric_relabeling{job="<job-name>", instance="<instance-id>"}`:
    the number of samples remaining after metric relabeling was applied.
-   `scrape_samples_scraped{job="<job-name>", instance="<instance-id>"}`:
    the number of samples the target exposed.

The `up` time series is useful for instance availability monitoring.

<a id="PrometheusDocumentation-external-Querying"></a>

# Querying

Prometheus provides a functional expression language that lets the user
select and aggregate time series data in real time. The result of

an expression can either be shown as a graph, viewed as tabular data in
Prometheus's expression browser, or consumed by external systems via the
HTTP API.

<a id="PrometheusDocumentation-external-Expressionlanguagedatatypes"></a>

## Expression language data types

In Prometheus's expression language, an expression or sub-expression can
evaluate to one of four types:

-   **Instant vector** - a set of time series containing a single sample
    for each time series, all sharing the same timestamp
-   **Range vector** - a set of time series containing a range of data
    points over time for each time series
-   **Scalar** - a simple numeric floating point value
-   **String** - a simple string value; currently unused

Depending on the use-case (e.g. when graphing vs. displaying the output
of an expression), only some of these types are legal as the result from
a user-specified expression.

For example, an expression that returns an instant vector is the only
type that can be directly graphed.

<a id="PrometheusDocumentation-external-Simpletimeseriesselection"></a>

## Simple time series selection

Return all time series with the metric `http_requests_total`

``` java
http_requests_total
```

Return all time series with the metric `http_requests_total` and the
given `job` and `handler` labels:

``` java
http_requests_total{job="apiserver", handler="/api/comments"}
```

Return a whole range of time (in this case 5 minutes) for the same
vector, making it a range vector:

``` java
http_requests_total{job="apiserver", handler="/api/comments"}[5m]
```

Using regular expressions, you could select time series only for jobs
whose name match a certain pattern, in this case, all jobs that end with
`server`. Note that this does a substring match, not a full string
match:

``` java
http_requests_total{job=~"server$"}
```

To select all HTTP status codes except 4xx ones, you could run:

``` java
To select all HTTP status codes except 4xx ones, you could run:
```

<a id="PrometheusDocumentation-external-Usingfunctions,operators,etc."></a>

## Using functions, operators, etc.

Here are the links to all
[functions](https://prometheus.io/docs/querying/functions/)and
[operators](https://prometheus.io/docs/querying/operators/)

Return the per-second rate for all time series with the
`http_requests_total` metric name, as measured over the last 5 minutes:

``` java
rate(http_requests_total[5m])
```

Assuming that the `http_requests_total` time series all have the labels
`job` (fanout by job name) and `instance` (fanout by instance of the
job),

we might want to sum over the rate of all instances, so we get fewer
output time series, but still preserve the `job` dimension:

``` java
sum(rate(http_requests_total[5m])) by (job)
```

If we have two different metrics with the same dimensional labels, we
can apply binary operators to them and elements on both sides with the
same label set will get matched

and propagated to the output. For example, this expression returns the
unused memory in MiB for every instance (on a fictional cluster
scheduler exposing these metrics about the instances it runs):

``` java
(instance_memory_limit_bytes - instance_memory_usage_bytes) / 1024 / 1024
```

If the same fictional cluster scheduler exposed CPU usage metrics like
the following for every instance:

``` java
instance_cpu_time_ns{app="lion", proc="web", rev="34d0f99", env="prod", job="cluster-manager"}
instance_cpu_time_ns{app="elephant", proc="worker", rev="34d0f99", env="prod", job="cluster-manager"}
instance_cpu_time_ns{app="turtle", proc="api", rev="4d3a513", env="prod", job="cluster-manager"}
instance_cpu_time_ns{app="fox", proc="widget", rev="4d3a513", env="prod", job="cluster-manager"}
...
```

...we could get the top 3 CPU users grouped by application (`app`) and
process type (`proc`) like this:

``` java
topk(3, sum(rate(instance_cpu_time_ns[5m])) by (app, proc))
```

Assuming this metric contains one time series per running instance, you
could count the number of running instances per application like this:

``` java
count(instance_cpu_time_ns) by (app)
```

<a id="PrometheusDocumentation-external-Visualization"></a>

# Visualization

We use Grafana and you can refer to this page for more information on
Grafana.

<a id="PrometheusDocumentation-external-Configuration"></a>

# Configuration

Prometheus is configured via command-line flags and a configuration
file. While the command-line flags configure immutable system parameters

(such as storage locations, amount of data to keep on disk and in
memory, etc.), the configuration file defines everything related to
scraping jobs and their instances, as well as which rule files to load.

Prometheus can reload its configuration at runtime. If the new
configuration is not well-formed, the changes will not be applied. A
configuration reload is triggered by sending a `SIGHUP` to the

Prometheus process or sending a HTTP POST request to the `/-/reload`
endpoint. This will also reload any configured rule files.

<a id="PrometheusDocumentation-external-Configurationfile"></a>

## Configuration file

To specify which configuration file to load, use the `-config.file`
flag.

The global configuration specifies parameters that are valid in all
other configuration contexts. They also serve as defaults for other
configuration sections.

Here is a generic example config.yml

**Generic Config**  Expand source

``` java
# my global config
global:
  #how often do we scrape targets
  scrape_interval:     15s
  #how often do we evaluate rules
  evaluation_interval: 30s
  # scrape_timeout is set to the global default (10s).

  #These labels or added to any time series scraped from this prometheus
  external_labels:
    monitor: codelab
    foo:     bar

#List of rule files to load
rule_files:
- "first.rules"
- "my/*.rules"

<a id="PrometheusDocumentation-external-Storage"></a>

##For remote Storage
remote_write:
  - url: http://remote1/push
    write_relabel_configs:
    - source_labels: [__name__]
      regex:         expensive.*
      action:        drop
  - url: http://remote2/push


scrape_configs:
- job_name: prometheus

  honor_labels: true
  # scrape_interval is defined by the configured global (15s).
  # scrape_timeout is defined by the global default (10s).

  # metrics_path defaults to '/metrics'
  # scheme defaults to 'http'.

  #Targets include localhost:9090 and localhost:9191
  static_configs:
  - targets: ['localhost:9090', 'localhost:9191']
    #this adds specific labels to these targets
    labels:
      my:   label
      your: label

  #Relable configs are done before scrape so be careful with these because these decide what is scraped
  relabel_configs:
  - source_labels: [job, __meta_dns_name]
    regex:         (.*)some-[regex]
    target_label:  job
    replacement:   foo-${1}
    # action defaults to 'replace'
  - source_labels: [abc]
    target_label:  cde
  - replacement:   static
    target_label:  abc
  - regex:
    replacement:   static
    target_label:  abc

#This is another scrape job
- job_name: service-x
  #If target requires basic auth
  basic_auth:
    username: admin_name
    password: "multiline\nmysecret\ntest"
  #These override globals 
  scrape_interval: 50s
  scrape_timeout:  5s
  
  #puts limit on sample size
  sample_limit: 1000
  
  #path to scrape. Default is /metrics
  metrics_path: /my_path
  scheme: https

  #Relable configs are done before scrape so be careful with these because these decide what is scraped
  relabel_configs:
  - source_labels: [job]
    regex:         (.*)some-[regex]
    action:        drop
  - source_labels: [__address__]
    modulus:       8
    target_label:  __tmp_hash
    action:        hashmod
  - source_labels: [__tmp_hash]
    regex:         1
    action:        keep
  - action:        labelmap
    regex:         1
  - action:        labeldrop
    regex:         d
  - action:        labelkeep
    regex:         k
  
  #These are done before ingestion and here you can decide what label and metrics you want to rename or drop
  metric_relabel_configs:
  - source_labels: [__name__]
    regex:         expensive_metric.*
    action:        drop
```

Here is a configuration you would use inside of kubernetes

**Kubernetes Config**  Expand source

``` java
# A scrape configuration for running Prometheus on a Kubernetes cluster.
# This uses separate scrape configs for cluster components (i.e. API server, node)
# and services to allow each to use different authentication configs.
#
# Kubernetes labels will be added as Prometheus labels on metrics via the
# `labelmap` relabeling action.
#
# If you are using Kubernetes 1.7.2 or earlier, please take note of the comments
# for the kubernetes-cadvisor job; you will need to edit or remove this job.

# Scrape config for API servers.
#
# Kubernetes exposes API servers as endpoints to the default/kubernetes
# service so this uses `endpoints` role and uses relabelling to only keep
# the endpoints associated with the default/kubernetes service using the
# default named port `https`. This works for single API server deployments as
# well as HA API server deployments.
scrape_configs:
- job_name: 'kubernetes-apiservers'

  kubernetes_sd_configs:
  - role: endpoints

  # Default to scraping over https. If required, just disable this or change to
  # `http`.
  scheme: https

  # This TLS & bearer token file config is used to connect to the actual scrape
  # endpoints for cluster components. This is separate to discovery auth
  # configuration because discovery & scraping are two separate concerns in
  # Prometheus. The discovery auth config is automatic if Prometheus runs inside
  # the cluster. Otherwise, more config options have to be provided within the
  # <kubernetes_sd_config>.
  tls_config:
    ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    # If your node certificates are self-signed or use a different CA to the
    # master CA, then disable certificate verification below. Note that
    # certificate verification is an integral part of a secure infrastructure
    # so this should only be disabled in a controlled environment. You can
    # disable certificate verification by uncommenting the line below.
    #
    # insecure_skip_verify: true
  bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token

  # Keep only the default/kubernetes service endpoints for the https port. This
  # will add targets for each API server which Kubernetes adds an endpoint to
  # the default/kubernetes service.
  relabel_configs:
  - source_labels: [__meta_kubernetes_namespace, __meta_kubernetes_service_name, __meta_kubernetes_endpoint_port_name]
    action: keep
    regex: default;kubernetes;https

# Scrape config for nodes (kubelet).
#
# Rather than connecting directly to the node, the scrape is proxied though the
# Kubernetes apiserver.  This means it will work if Prometheus is running out of
# cluster, or can't connect to nodes for some other reason (e.g. because of
# firewalling).
- job_name: 'kubernetes-nodes'

  # Default to scraping over https. If required, just disable this or change to
  # `http`.
  scheme: https

  # This TLS & bearer token file config is used to connect to the actual scrape
  # endpoints for cluster components. This is separate to discovery auth
  # configuration because discovery & scraping are two separate concerns in
  # Prometheus. The discovery auth config is automatic if Prometheus runs inside
  # the cluster. Otherwise, more config options have to be provided within the
  # <kubernetes_sd_config>.
  tls_config:
    ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
  bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token

  kubernetes_sd_configs:
  - role: node

  relabel_configs:
  - action: labelmap
    regex: __meta_kubernetes_node_label_(.+)
  - target_label: __address__
    replacement: kubernetes.default.svc:443
  - source_labels: [__meta_kubernetes_node_name]
    regex: (.+)
    target_label: __metrics_path__
    replacement: /api/v1/nodes/${1}/proxy/metrics

# Scrape config for Kubelet cAdvisor.
#
# This is required for Kubernetes 1.7.3 and later, where cAdvisor metrics
# (those whose names begin with 'container_') have been removed from the
# Kubelet metrics endpoint.  This job scrapes the cAdvisor endpoint to
# retrieve those metrics.
#
# In Kubernetes 1.7.0-1.7.2, these metrics are only exposed on the cAdvisor
# HTTP endpoint; use "replacement: /api/v1/nodes/${1}:4194/proxy/metrics"
# in that case (and ensure cAdvisor's HTTP server hasn't been disabled with
# the --cadvisor-port=0 Kubelet flag).
#
# This job is not necessary and should be removed in Kubernetes 1.6 and
# earlier versions, or it will cause the metrics to be scraped twice.
- job_name: 'kubernetes-cadvisor'

  # Default to scraping over https. If required, just disable this or change to
  # `http`.
  scheme: https

  # This TLS & bearer token file config is used to connect to the actual scrape
  # endpoints for cluster components. This is separate to discovery auth
  # configuration because discovery & scraping are two separate concerns in
  # Prometheus. The discovery auth config is automatic if Prometheus runs inside
  # the cluster. Otherwise, more config options have to be provided within the
  # <kubernetes_sd_config>.
  tls_config:
    ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
  bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token

  kubernetes_sd_configs:
  - role: node

  relabel_configs:
  - action: labelmap
    regex: __meta_kubernetes_node_label_(.+)
  - target_label: __address__
    replacement: kubernetes.default.svc:443
  - source_labels: [__meta_kubernetes_node_name]
    regex: (.+)
    target_label: __metrics_path__
    replacement: /api/v1/nodes/${1}/proxy/metrics/cadvisor

# Scrape config for service endpoints.
#
# The relabeling allows the actual service scrape endpoint to be configured
# via the following annotations:
#
# * `prometheus.io/scrape`: Only scrape services that have a value of `true`
# * `prometheus.io/scheme`: If the metrics endpoint is secured then you will need
# to set this to `https` & most likely set the `tls_config` of the scrape config.
# * `prometheus.io/path`: If the metrics path is not `/metrics` override this.
# * `prometheus.io/port`: If the metrics are exposed on a different port to the
# service then set this appropriately.
- job_name: 'kubernetes-service-endpoints'

  kubernetes_sd_configs:
  - role: endpoints

  relabel_configs:
  - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scrape]
    action: keep
    regex: true
  - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scheme]
    action: replace
    target_label: __scheme__
    regex: (https?)
  - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_path]
    action: replace
    target_label: __metrics_path__
    regex: (.+)
  - source_labels: [__address__, __meta_kubernetes_service_annotation_prometheus_io_port]
    action: replace
    target_label: __address__
    regex: ([^:]+)(?::\d+)?;(\d+)
    replacement: $1:$2
  - action: labelmap
    regex: __meta_kubernetes_service_label_(.+)
  - source_labels: [__meta_kubernetes_namespace]
    action: replace
    target_label: kubernetes_namespace
  - source_labels: [__meta_kubernetes_service_name]
    action: replace
    target_label: kubernetes_name

# Example scrape config for probing services via the Blackbox Exporter.
#
# The relabeling allows the actual service scrape endpoint to be configured
# via the following annotations:
#
# * `prometheus.io/probe`: Only probe services that have a value of `true`
- job_name: 'kubernetes-services'

  metrics_path: /probe
  params:
    module: [http_2xx]

  kubernetes_sd_configs:
  - role: service

  relabel_configs:
  - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_probe]
    action: keep
    regex: true
  - source_labels: [__address__]
    target_label: __param_target
  - target_label: __address__
    replacement: blackbox-exporter.example.com:9115
  - source_labels: [__param_target]
    target_label: instance
  - action: labelmap
    regex: __meta_kubernetes_service_label_(.+)
  - source_labels: [__meta_kubernetes_namespace]
    target_label: kubernetes_namespace
  - source_labels: [__meta_kubernetes_service_name]
    target_label: kubernetes_name

# Example scrape config for probing ingresses via the Blackbox Exporter.
#
# The relabeling allows the actual ingress scrape endpoint to be configured
# via the following annotations:
#
# * `prometheus.io/probe`: Only probe services that have a value of `true`
- job_name: 'kubernetes-ingresses'

  metrics_path: /probe
  params:
    module: [http_2xx]

  kubernetes_sd_configs:
    - role: ingress

  relabel_configs:
    - source_labels: [__meta_kubernetes_ingress_annotation_prometheus_io_probe]
      action: keep
      regex: true
    - source_labels: [__meta_kubernetes_ingress_scheme,__address__,__meta_kubernetes_ingress_path]
      regex: (.+);(.+);(.+)
      replacement: ${1}://${2}${3}
      target_label: __param_target
    - target_label: __address__
      replacement: blackbox-exporter.example.com:9115
    - source_labels: [__param_target]
      target_label: instance
    - action: labelmap
      regex: __meta_kubernetes_ingress_label_(.+)
    - source_labels: [__meta_kubernetes_namespace]
      target_label: kubernetes_namespace
    - source_labels: [__meta_kubernetes_ingress_name]
      target_label: kubernetes_name

# Example scrape config for pods
#
# The relabeling allows the actual pod scrape endpoint to be configured via the
# following annotations:
#
# * `prometheus.io/scrape`: Only scrape pods that have a value of `true`
# * `prometheus.io/path`: If the metrics path is not `/metrics` override this.
# * `prometheus.io/port`: Scrape the pod on the indicated port instead of the
# pod's declared ports (default is a port-free target if none are declared).
- job_name: 'kubernetes-pods'

  kubernetes_sd_configs:
  - role: pod

  relabel_configs:
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
    action: keep
    regex: true
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
    action: replace
    target_label: __metrics_path__
    regex: (.+)
  - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
    action: replace
    regex: ([^:]+)(?::\d+)?;(\d+)
    replacement: $1:$2
    target_label: __address__
  - action: labelmap
    regex: __meta_kubernetes_pod_label_(.+)
  - source_labels: [__meta_kubernetes_namespace]
    action: replace
    target_label: kubernetes_namespace
  - source_labels: [__meta_kubernetes_pod_name]
    action: replace
    target_label: kubernetes_pod_name
```

# Storage

Prometheus has a sophisticated local storage subsystem. For indexes, it
uses LevelDB. For the bulk sample data, it has its own custom storage
layer, which organizes

sample data in chunks of constant size (1024 bytes payload). These
chunks are then stored on disk in one file per time series.

<a id="PrometheusDocumentation-external-Operationalaspects"></a>

## Operational aspects

Prometheus has several flags that allow configuring the local storage.
The most important ones are:

-   `--storage.tsdb.path`: This determines where Prometheus writes its
    database. Defaults to `data/`.
-   `--storage.tsdb.retention`: This determines when to remove old data.
    Defaults to `15d`.

On average, Prometheus uses only around 1-2 bytes per sample. Thus, to
plan the capacity of a Prometheus server, you can use the rough formula:

``` java
needed_disk_space = retention_time_seconds * ingested_samples_per_second * bytes_per_sample
```

To tune the rate of ingested samples per second, you can either reduce
the number of time series you scrape (fewer targets or fewer series per
target), or you can increase the scrape interval. However, reducing the
number of series is likely more effective, due to compression of samples
within a series.

If your local storage becomes corrupted for whatever reason, your best
bet is to shut down Prometheus and remove the entire storage directory.
However, you can also try removing individual block directories to
resolve the problem. This means losing a time window of around two hours
worth of data per block directory. Again, Prometheus's local storage is
not meant as durable long-term storage.

<a id="PrometheusDocumentation-external-On-disklayout"></a>

## On-disk layout

Ingested samples are grouped into blocks of two hours. Each two-hour
block consists of a directory containing one or more chunk files that
contain all time series samples for that window of time, as well as a
metadata file and index file (which indexes metric names and labels to
series in the chunk files). The block for currently incoming samples is
kept in memory and not fully persisted yet. It is secured against
crashes by a write-ahead-log (WAL) that can be replayed when the
Prometheus server restarts after a crash. When series are deleted via
the API, deletion records are stored in separate tombstone files
(instead of deleting the data immediately from the chunk files).

The directory structure of a Prometheus server's data directory will
look something like this:

``` java
./data/01BKGV7JBM69T2G1BGBGM6KB12
./data/01BKGV7JBM69T2G1BGBGM6KB12/meta.json
./data/01BKGV7JBM69T2G1BGBGM6KB12/wal
./data/01BKGV7JBM69T2G1BGBGM6KB12/wal/000002
./data/01BKGV7JBM69T2G1BGBGM6KB12/wal/000001
./data/01BKGTZQ1SYQJTR4PB43C8PD98
./data/01BKGTZQ1SYQJTR4PB43C8PD98/meta.json
./data/01BKGTZQ1SYQJTR4PB43C8PD98/index
./data/01BKGTZQ1SYQJTR4PB43C8PD98/chunks
./data/01BKGTZQ1SYQJTR4PB43C8PD98/chunks/000001
./data/01BKGTZQ1SYQJTR4PB43C8PD98/tombstones
./data/01BKGTZQ1HHWHV8FBJXW1Y3W0K
./data/01BKGTZQ1HHWHV8FBJXW1Y3W0K/meta.json
./data/01BKGTZQ1HHWHV8FBJXW1Y3W0K/wal
./data/01BKGTZQ1HHWHV8FBJXW1Y3W0K/wal/000001
./data/01BKGV7JC0RY8A6MACW02A2PJD
./data/01BKGV7JC0RY8A6MACW02A2PJD/meta.json
./data/01BKGV7JC0RY8A6MACW02A2PJD/index
./data/01BKGV7JC0RY8A6MACW02A2PJD/chunks
./data/01BKGV7JC0RY8A6MACW02A2PJD/chunks/000001
./data/01BKGV7JC0RY8A6MACW02A2PJD/tombstones
```

<a id="PrometheusDocumentation-external-Remotestorageintegrations"></a>

## Remote storage integrations

As outlined above, Prometheus's local storage is limited in its
scalability and durability. Instead of trying to solve long-term storage
in Prometheus itself, Prometheus has a set of interfaces that allow
integrating with remote long-term storage systems.

<a id="PrometheusDocumentation-external-Overview.1"></a>

## Overview

Prometheus integrates with remote storage systems in two ways:

-   Prometheus can write samples that it ingests to a remote URL in a
    standardized format.
-   Prometheus can read (back) sample data from a remote URL in a
    standardized format.

![](attachments/806428358/806428343.png)

The read and write protocols both use a snappy-compressed protocol
buffer encoding over HTTP. The protocols are not considered as stable
APIs yet and may change to use gRPC over HTTP/2 in the future, when all
hops between Prometheus and the long-term storage can safely be assumed
to support HTTP/2.

For details on configuring remote storage integrations in Prometheus,
see the [remote
write](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#remote_write)
and [remote
read](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#remote_read)
sections of the Prometheus configuration documentation.

For details on the request and response messages, see the [remote
storage protocol buffer
definitions](https://github.com/prometheus/prometheus/blob/master/prompb/remote.proto).

Note that on the read path, Prometheus only fetches raw series data for
a set of label selectors and time ranges from the remote end. All PromQL
evaluation on the raw data still happens in Prometheus itself. This
means that remote read queries have some scalability limit, since all
necessary data needs to be loaded into the querying Prometheus server
first and then processed there. However, supporting fully distributed
evaluation of PromQL was deemed infeasible for the time being.

<a id="PrometheusDocumentation-external-Settingsforverylongretentiontime"></a>

## Settings for very long retention time

If you have set a very long retention time via the
`storage.local.retention` flag (more than a month), you might want to
increase the flag value `storage.local.series-file-shrink-ratio`.

Whenever Prometheus needs to cut off some chunks from the beginning of a
series file, it will simply rewrite the whole file. (Some file systems
support “head truncation”, which Prometheus currently

does not use for several reasons.) To not rewrite a very large series
file to get rid of very few chunks, the rewrite only happens if at least
10% of the chunks in the series file are removed. This value can be

changed via the mentioned `storage.local.series-file-shrink-ratio` flag.
If you have a lot of disk space but want to minimize rewrites (at the
cost of wasted disk space), increase the flag value to higher

values, e.g. 0.3 for 30% of required chunk removal.

<a id="PrometheusDocumentation-external-Crashrecovery"></a>

## Crash recovery

Prometheus saves chunks to disk as soon as possible after they are
complete. Incomplete chunks are saved to disk during regular
checkpoints. You can configure the checkpoint interval with the flag
`storage.local.checkpoint-interval`.

Prometheus creates checkpoints more frequently than that if too many
time series are in a “dirty” state, i.e. their current incomplete head
chunk is not the one that is contained in the most recent checkpoint.
This limit is

configurable via the `storage.local.checkpoint-dirty-series-limit` flag.
More active time series to cycle through lead in general to more chunks
waiting for persistence, which in turns leads to larger checkpoints and

ultimately more time needed for checkpointing. There is a clear
trade-off between limiting the loss of data in case of a crash and the
ability to scale to high number of active time series. To not spend the
majority of

the disk throughput for checkpointing, you have to increase the
checkpoint interval.Prometheus itself limits the time spent in
checkpointing to 50% by waiting after each checkpoint's completion for
at least as long as the previous checkpoint took.

Nevertheless, should your server crash, you might still lose data, and
your storage might be left in an inconsistent state. Therefore,
Prometheus performs a crash recovery after an unclean shutdown, similar
to an

`fsck` run for a file system. Details about the crash recovery are
logged, so you can use it for forensics if required. Data that cannot be
recovered is moved to a directory called `orphaned` (located under
`storage.local.path`).

Remember to delete that data if you do not need it anymore. The crash
recovery usually takes less than a minute. Should it take much longer,
consult the log to find out what is going on. With increasing number of
time series in the

storage (archived or not), the re-indexing tends to dominate the
recovery time and can take tens of minutes in extreme cases.

<a id="PrometheusDocumentation-external-Helpfulmetrics"></a>

## Helpful metrics

Out of the metrics that Prometheus exposes about itself, the following
are particularly useful to tweak flags and find out about the required
resources. They also help to create alerts to find out in time if a
Prometheus server has problems or is out of capacity.

-   `prometheus_local_storage_memory_series`: The current number of
    series held in memory.
-   `prometheus_local_storage_open_head_chunks`: The number of open head
    chunks.
-   `prometheus_local_storage_chunks_to_persist`: The number of memory
    chunks that still need to be persisted to disk.
-   `prometheus_local_storage_memory_chunks`: The current number of
    chunks held in memory. If you substract the previous two, you get
    the number of persisted chunks (which are evictable if not currently
    in use by a query).
-   `prometheus_local_storage_series_chunks_persisted`: A histogram of
    the number of chunks persisted per batch.
-   `prometheus_local_storage_persistence_urgency_score`: The urgency
    score as discussed
    [above](https://prometheus.io/docs/operating/storage/#persistence-urgency-and-rushed-mode).
-   `prometheus_local_storage_rushed_mode` is 1 if Prometheus is in
    “rushed mode”, 0 otherwise. Can be used to calculate the percentage
    of time Prometheus is in rushed mode.
-   `prometheus_local_storage_checkpoint_last_duration_seconds`: How
    long the last checkpoint took.
-   `prometheus_local_storage_checkpoint_last_size_bytes`: Size of the
    last checkpoint in bytes.
-   `prometheus_local_storage_checkpointing` is 1 while Prometheus is
    checkpointing, 0 otherwise. Can be used to calculate the percentage
    of time Prometheus is checkpointing.
-   `prometheus_local_storage_inconsistencies_total`: Counter for
    storage inconsistencies found. If this is greater than 0, restart
    the server for recovery.
-   `prometheus_local_storage_persist_errors_total`: Counter for persist
    errors.
-   `prometheus_local_storage_memory_dirty_series`: Current number of
    dirty series.
-   `process_resident_memory_bytes`: Broadly speaking the physical
    memory occupied by the Prometheus process.
-   `go_memstats_alloc_bytes`: Go heap size (allocated objects in use
    plus allocated objects not in use anymore but not yet
    garbage-collected).

<a id="PrometheusDocumentation-external-Federation"></a>

# Federation

<a id="PrometheusDocumentation-external-Usecases"></a>

## Use cases

There are different use cases for federation. Commonly, it is used to
either achieve scalable Prometheus monitoring setups or to pull related
metrics from one service's Prometheus into another.

<a id="PrometheusDocumentation-external-Hierarchicalfederation"></a>

### Hierarchical federation

Hierarchical federation allows Prometheus to scale to environments with
tens of data centers and millions of nodes. In this use case, the
federation topology resembles a tree, with higher-level

Prometheus servers collecting aggregated time series data from a larger
number of subordinated servers. For example, a setup might consist of
many per-datacenter Prometheus servers that collect

data in high detail (instance-level drill-down), and a set of global
Prometheus servers which collect and store only aggregated data
(job-level drill-down) from those local servers. This provides an
aggregate global view and detailed local views.

<a id="PrometheusDocumentation-external-Cross-servicefederation"></a>

### Cross-service federation

In cross-service federation, a Prometheus server of one service is
configured to scrape selected data from another service's Prometheus
server to enable alerting and queries against both datasets within a
single server.

For example, a cluster scheduler running multiple services might expose
resource usage information (like memory and CPU usage) about service
instances running on the cluster. On the other hand,

a service running on that cluster will only expose application-specific
service metrics. Often, these two sets of metrics are scraped by
separate Prometheus servers. Using federation, the Prometheus server

containing service-level metrics may pull in the cluster resource usage
metrics about its specific service from the cluster Prometheus, so that
both sets of metrics can be used within that server.

<a id="PrometheusDocumentation-external-Configuringfederation"></a>

## Configuring federation

On any given Prometheus server, the `/federate` endpoint allows
retrieving the current value for a selected set of time series in that
server. At least one `match[]` URL parameter must be specified to select

the series to expose. Each `match[]` argument needs to specify an
[instant vector
selector](https://prometheus.io/docs/querying/basics/#instant-vector-selectors)
like `up` or `{job="api-server"}`. If multiple `match[]` parameters are
provided, the union of all matched series is selected.

To federate metrics from one server to another, configure your
destination Prometheus server to scrape from the `/federate` endpoint of
a source server, while also enabling the `honor_labels` scrape option

(to not overwrite any labels exposed by the source server) and passing
in the desired `match[]` parameters. For example, the following
`scrape_config` federates any series with the label `job="prometheus"`
or a metric

name starting with `job:` from the Prometheus servers at
`source-prometheus-{1,2,3}:9090` into the scraping Prometheus:

**Federation Config**

``` java
- job_name: 'federate'
  scrape_interval: 15s

  honor_labels: true
  metrics_path: '/federate'

  params:
    'match[]':
      - '{job="prometheus"}'
      - '{__name__=~"job:.*"}'

  static_configs:
    - targets:
      - 'source-prometheus-1:9090'
      - 'source-prometheus-2:9090'
      - 'source-prometheus-3:9090'
```

<a id="PrometheusDocumentation-external-Alerting"></a>

# Alerting

<a id="PrometheusDocumentation-external-Overview.2"></a>

## Overview

Alerting with Prometheus is separated into two parts. Alerting rules in
Prometheus servers send alerts to an Alertmanager. The
[Alertmanager](https://prometheus.io/docs/alerting/alertmanager) then
manages those alerts, including silencing, inhibition,

aggregation and sending out notifications via methods such as email,
PagerDuty and HipChat.

The main steps to setting up alerting and notifications are:

-   Setup and
    [configure](https://prometheus.io/docs/alerting/configuration) the
    Alertmanager
-   Configure Prometheus to talk to the Alertmanager with the
    `-alertmanager.url` flag
-   Create [alerting rules](https://prometheus.io/docs/alerting/rules)
    in Prometheus

<a id="PrometheusDocumentation-external-AlertManager"></a>

## AlertManager

See[Alert Manager
Documentation](Alert_Manager_Documentation)for details

<a id="PrometheusDocumentation-external-AlertingRules"></a>

# Alerting Rules

Alerting rules allow you to define alert conditions based on Prometheus
expression language expressions and to send notifications about firing
alerts to an external service. Whenever the alert

expression results in one or more vector elements at a given point in
time, the alert counts as active for these elements' label sets.

<a id="PrometheusDocumentation-external-Definingalertingrules"></a>

### Defining alerting rules

Alerting rules are defined in the following syntax:

``` java
ALERT <alert name>
  IF <expression>
  [ FOR <duration> ]
  [ LABELS <label set> ]
  [ ANNOTATIONS <label set> ]
```

The optional `FOR` clause causes Prometheus to wait for a certain
duration between first encountering a new expression output vector
element (like an instance with a high HTTP error rate) and counting

an alert as firing for this element. Elements that are active, but not
firing yet, are in pending state. The `LABELS` clause allows specifying
a set of additional labels to be attached to the alert. Any existing

conflicting labels will be overwritten. The label values can be
templated. The `ANNOTATIONS` clause specifies another set of labels that
are not identifying for an alert instance. They are used to store longer

additional information such as alert descriptions or runbook links. The
annotation values can be templated.

<a id="PrometheusDocumentation-external-Templating"></a>

#### Templating

Label and annotation values can be templated using console templates.
The `$labels` variable holds the label key/value pairs of an alert
instance and `$value` holds the evaluated value of an alert instance.

``` java
# To insert a firing element's label values:
{{ $labels.<labelname> }}
# To insert the numeric expression value of the firing element:
{{ $value }}
```

Examples:

``` java
# Alert for any instance that is unreachable for >5 minutes.
ALERT InstanceDown
  IF up == 0
  FOR 5m
  LABELS { severity = "page" }
  ANNOTATIONS {
    summary = "Instance {{ $labels.instance }} down",
    description = "{{ $labels.instance }} of job {{ $labels.job }} has been down for more than 5 minutes.",
  }

# Alert for any instance that have a median request latency >1s.
ALERT APIHighRequestLatency
  IF api_http_request_latencies_second{quantile="0.5"} > 1
  FOR 1m
  ANNOTATIONS {
    summary = "High request latency on {{ $labels.instance }}",
    description = "{{ $labels.instance }} has a median request latency above 1s (current value: {{ $value }}s)",
  }
```

<a id="PrometheusDocumentation-external-RecordingRules"></a>

# Recording Rules

Recording rules allow you to precompute frequently needed or
computationally expensive expressions and save their result as a new set
of time series. Querying the precomputed result will then often be much
faster than

executing the original expression every time it is needed. This is
especially useful for dashboards, which need to query the same
expression repeatedly every time they refresh.

To add a new recording rule, add a line of the following syntax to your
rule file:

``` java
<new time series name>[{<label overrides>}] = <expression to record>
```

Some Examples:

``` java
# Saving the per-job HTTP in-progress request count as a new set of time series:
job:http_inprogress_requests:sum = sum(http_inprogress_requests) by (job)

# Drop or rewrite labels in the result time series:
new_time_series{label_to_change="new_value",label_to_drop=""} = old_time_series
```

Recording rules are evaluated at the interval specified by the
`evaluation_interval` field in the Prometheus configuration. During each
evaluation cycle, the right-hand-side expression of the rule statement
is evaluated at

the current instant in time and the resulting sample vector is stored as
a new set of time series with the current timestamp and a new metric
name (and perhaps an overridden set of labels).

<a id="PrometheusDocumentation-external-UsefulLinks"></a>

# Useful Links

-   Prometheus Docs
    -[https://prometheus.io](https://prometheus.io/docs/introduction/getting_started/)
-   Prometheus Blog - <https://www.robustperception.io/blog/>
-   Life of a Label - <https://www.robustperception.io/life-of-a-label/>
-   Dropping Metrics at Scrape Time -
    <https://www.robustperception.io/dropping-metrics-at-scrape-time-with-prometheus/>
-   Prometheus and Alertmanager Architecture -
    <https://www.robustperception.io/prometheus-and-alertmanager-architecture/>
-   Federation, what is it good for -
    <https://www.robustperception.io/federation-what-is-it-good-for/>
-   Scaling and Federating Prometheus -
    <https://www.robustperception.io/scaling-and-federating-prometheus/>
-   RAM Prometheus Needs for ingestion -
    <https://www.robustperception.io/how-much-ram-does-my-prometheus-need-for-ingestion/>
-   relabel\_configs vs metrics\_relable\_configs -
    <https://www.robustperception.io/relabel_configs-vs-metric_relabel_configs/>

<a id="PrometheusDocumentation-external-VideosandTalks"></a>

# Videos and Talks

-   DockerCon Talk (2017)  
-   Prometheus Intro (2016)  
-   Prometheus 5 min demo (2016)  
-   The Prometheus Time Series Database  

-   Why Prometheus is The Way it is  
-   Configuring Prometheus for High Performance  

-   Best Practices and Beastly Pitfalls  

## Attachments:

![](images/icons/bullet_blue.gif) [image2017-9-29
12:32:30.png](attachments/806428358/806428341.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2018-5-3
12:28:46.png](attachments/806428358/806428343.png) (image/png)  
