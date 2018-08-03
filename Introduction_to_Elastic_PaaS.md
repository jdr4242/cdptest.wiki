# Introduction to Elastic PaaS

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>Table of Contents</strong></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><div class="toc-macro rbtoc1532702035329">
<ul>
<li><a href="#IntroductiontoElasticPaaS-Purpose">Purpose</a>
<ul>
<li><a href="#IntroductiontoElasticPaaS-Description">Description</a></li>
<li><a href="#IntroductiontoElasticPaaS-TechnicalBenefits">Technical Benefits</a></li>
</ul></li>
<li><a href="#IntroductiontoElasticPaaS-SuccessfulUse">Successful Use</a>
<ul>
<li><a href="#IntroductiontoElasticPaaS-SkillsNeeded">Skills Needed</a></li>
</ul></li>
<li><a href="#IntroductiontoElasticPaaS-Developer">Developer</a></li>
</ul>
<a href="#IntroductiontoElasticPaaS-Components">Components</a>
<ul>
<li><a href="#IntroductiontoElasticPaaS-Logstash-Collector/Shipper">Logstash- Collector/Shipper</a></li>
<li><a href="#IntroductiontoElasticPaaS-Elasticsearch-Store/Index">Elasticsearch- Store/Index</a></li>
<li><a href="#IntroductiontoElasticPaaS-Kibana-Search/Display">Kibana- Search/Display</a></li>
<li><a href="#IntroductiontoElasticPaaS-Beats-Collect,ParseandShip">Beats- Collect, Parse and Ship</a></li>
</ul>
<a href="#IntroductiontoElasticPaaS-GlossaryOfTerms">Glossary Of Terms</a>
</div></td>
</tr>
</tbody>
</table>

<a id="IntroductiontoElasticPaaS-Purpose"></a>

# Purpose

<a id="IntroductiontoElasticPaaS-Description"></a>

### Description

Application, system and network logs hold vast amounts of valuable
information for maintaining application, system and device health,
evaluating performance, troubleshooting issues, recording processing
events, providing processing validation, application up time and many
more important aspects of application and serveroperation. The Elastic
PaaS provides a means of capturing, recording and rendering this
information in a meaningful way thereby providing Business Intelligence
and Actionable Insights. The Elastic PaaS is a combination of off the
shelf open source programs specifically selected and combined to provide
a distributed, high speed end to end logging, search and analytics
solution. Our AT&T customers should be able to deploy, configure, modify
and maintain the Elastic PaaS with a minimal amount of knowledge of its
architecture. We wish to provide a plug and play solution.

The Elastic PaaS provides automated installation of the following
components: Elasticsearch,Logstash, Kibana and Beats.

**Logstash or Beats** can be used by users to collect, parse, filter,
enrich and shiplog filesor data toElasticsearch.

**ElasticSearch** is asearch and analytics engine and is also a JSON
based datastore. It is usedforthe storage of data (aka indexing) and
searching and queryingof data for analytics and BI.

**Kibana**is used as a web presentation layer, and it works with
Elasticsearch seamlessly. It provides the functionalities for
visualization and dashboards, running queries, sorting data,

<a id="IntroductiontoElasticPaaS-TechnicalBenefits"></a>

### Technical Benefits

The Elastic PaaS is a self service suite that provides the application
teams an easy way to gather log files or data files from different
servers in different environments to distributed data storage locations.
It provides a web application to enable the clients to quickly view the
data collected, search and analyze the data with easy to set filters,
create visualizations and dashboardsand glean actionable insights and
business intelligence from the data.

-   Ready to install with minimal configuration setup.
-   Custom configurations
-   Automatically started processes with the correct configuration
    entries.
-   Log file management added.
-   Easily maintained processes.
-   Security compliant authentication and authorization (via AAF users,
    roles and permissions)

<a id="IntroductiontoElasticPaaS-SuccessfulUse"></a>

# Successful Use

<a id="IntroductiontoElasticPaaS-SkillsNeeded"></a>

### Skills Needed

-   Understand the JVM settings and Java process management.
-   Skills about the Linux operating system.

<a id="IntroductiontoElasticPaaS-Developer"></a>

## Developer

The components of the Elastic PaaS, are open source programs requiring
no, or very little, additional coding to operate.

The typical flow for the Elastic PaaS would be:

Application/System log or Network Data =&gt; logstash or beats =&gt;
elasticsearch &lt;= =&gt; kibana

Controlling the behavior of this flow comes from manipulating the
supplied configuration file of each component. Only logstash requires
the creation of .conf files before it can be used for its intended
purpose. Elasticsearch and Kibana are all pre-configured with reasonable
attributes to operate without any further configuration. They may all be
re-configured to modify or enhance their behavior.

<a id="IntroductiontoElasticPaaS-Components"></a>

# Components

There are four main components to the Elastic PaaS. Theyare:

-   Collect and Ship (Beats)
-   Collect, Parse, Filter, Enrich, Ship (Logstash)
-   Store/Index,Search/Query, Analyze(Elasticsearch)
-   Search/Query, Visualize/Display, Dashboard(Kibana)  
      

**Collector/Shipper:** Collect local log information and ship to a
Store/Index component. This component pulls a continuous stream of
information from an applications ASCII log file. The customer defines
which log file(s) to monitor, which string or phrase will trigger the
capture of log information and to which node to send the gathered
information.

**Store/Index:** The storage component receives the log information from
the transport component, indices the information for rapid search and
retrieval and stores it.

**Search/Display:** This is a highly scalable interface forgathered,
transported and stored log informationthat allows you to efficiently
search, graph, analyze and otherwise make sense of your raw log
information.

**Collect, Parse and Ship:** The Beats are light-weight, open source data
shippers that you install as agents on your servers to send different
types of operational data to Elasticsearch.

Each of the components are performed by a unique program dedicated to
that function. Currently these component/programs are:

<a id="IntroductiontoElasticPaaS-Logstash-Collector/Shipper"></a>

## **Logstash**- Collector/Shipper

-   Logstash is a open source freeware software package written in Ruby
    and licensed under Apache 2.0. It is a tool for managing events and
    logs. You can use it to collect logs, parse them, enrich them and
    store them for later use or ship the log information to be stored on
    another node. Logstash comes with a web interface for searching and
    drilling into logs. This interface is sufficient for development and
    test of parsing rules.
-   For more information see [Logstash
    Component](https://www.elastic.co/products/logstash)

<a id="IntroductiontoElasticPaaS-Elasticsearch-Store/Index"></a>

## **Elasticsearch**- Store/Index

-   Elasticsearch is a java based distributed, RESTful, free/open source
    search server based on Apache Lucene. It indexes and stores parsed
    log information recieved from data sources such as Logstash and
    provides data based on query requests sent by clients such as Kibana
    .
-   For more information see [Elasticsearch
    Component](https://www.elastic.co/products/elasticsearch)

<a id="IntroductiontoElasticPaaS-Kibana-Search/Display"></a>

## **Kibana**- Search/Display

-   A highly scalable interface for Logstash and Elasticsearch that
    allows efficient searching, graphing, analyzing and otherwise make
    sense of a mountain of logs. It is designed to seamlessly interface
    with Logstash and Elasticsearch.
-   For more information see [Kibana
    Component](https://www.elastic.co/products/kibana)

<a id="IntroductiontoElasticPaaS-Beats-Collect,ParseandShip"></a>

## **Beats**- Collect, Parse and Ship

-   The Beats are open source data shippers that you install as agents
    on your servers to send different types of operational data to
    Elasticsearch.
-   Lightweight requiring less system resources than Logstash
-   Beats can send data directly to Elasticsearch or send it to
    Elasticsearch via Logstash, which you can use to enrich or archive
    the data.
-   Packetbeat, Topbeat, Metricbeat, and Filebeat are a few examples of
    Beats. Packetbeat is a network packet analyzer that ships
    information about the transactions exchanged between your
    application servers. Metricbeat is a server monitoring agent that
    periodically collects metrics from the operating systems and
    services running on your servers and Filebeat ships log files from
    your servers.
-   For more information see [Beats
    Component](https://www.elastic.co/products/beats)

<a id="IntroductiontoElasticPaaS-GlossaryOfTerms"></a>

# Glossary Of Terms

| Term          | Description                                                                                                                                                                                                                                                                                                               |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Elastic Stack | Elasticsearch, Logstash, Kibana and Beats, four open source projects that when combined, are known as the Elastic Stack. By combining these popular projects, Elastic Inc. has created an end-to-end stack that delivers actionable insights in realtime from almost any type of structured and unstructured data source. |
| ELK           | Elasticsearch Logstash Kibana                                                                                                                                                                                                                                                                                             |
