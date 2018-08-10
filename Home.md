# Vendor Guidelines for Microservices

<a id="VendorGuidelinesforMicroservices-_Toc512851370"></a>

# Document Attributes and Revision History

| **Attribute**             | **Value**              |
|---------------------------|------------------------|
| Owner                     | John Barrett           |
| Owner Contact Information | john.barrett.2@att.com |

<a id="VendorGuidelinesforMicroservices-_Toc512851371"></a>

## Revision History

| **Author**           | **Date**   | **Version \#** | **Revision Description**                                     |
|----------------------|------------|----------------|--------------------------------------------------------------|
| John Barrett         | 3/30/2017  | .9             | DRAFT                                                        |
| Maitrayee Chatterjee | 4/24/2017  | .91            | Added requirements for Prometheus                            |
| Audrey Fry           | 5/12/2017  | .92            | Proofread                                                    |
| John Barrett         | 12/11/2017 | .93            | Update format and contents to match Internal Guidelines      |
| John Barrett         | 12/12/2017 | .94            | Replace internal links with external links and/or appendices |
| Dewayne Hafenstein   | 1/19/2018  | .95            | Minor edits                                                  |
| Bryon Donohue        | 1/23/2018  | .96            | Review with edits                                            |
| Brad Smith (ws2321)  | 5/23/2018  | .97            | Legal review                                                 |
| John Barrett         | 6/13/2018  | 1.0            | Completed                                                    |

  
  
**<span class="underline">Table of Contents</span>**  
[Document Attributes and Revision
History](#VendorGuidelinesforMicroservices-_Toc512851370)  
[Revision History](#VendorGuidelinesforMicroservices-_Toc512851371)  
[Introduction](#VendorGuidelinesforMicroservices-_Toc512851372)  
[1. Single capability
focused](#VendorGuidelinesforMicroservices-_Toc512851373)  
[2. Independence](#VendorGuidelinesforMicroservices-_Toc512851374)  
[3. Encapsulation](#VendorGuidelinesforMicroservices-_Toc512851375)  
[4. Automation](#VendorGuidelinesforMicroservices-_Toc512851376)  
[5. Consumer First](#VendorGuidelinesforMicroservices-_Toc512851377)  
[6. Highly
Observable](#VendorGuidelinesforMicroservices-_Toc512851378)  
[7. Highly Resilient](#VendorGuidelinesforMicroservices-_Toc512851379)  
[8. Infrastructure
Agnostic](#VendorGuidelinesforMicroservices-_Toc512851380)  
[9. Lightweight Communications
Protocols](#VendorGuidelinesforMicroservices-_Toc512851381)  
[10. Discoverable](#VendorGuidelinesforMicroservices-_Toc512851382)  
[Other Information and
References](#VendorGuidelinesforMicroservices-_Toc512851383)  
[Definitions](#VendorGuidelinesforMicroservices-_Toc512851384)  
[References](#VendorGuidelinesforMicroservices-_Toc512851385)  
[Appendix A – microService Design
Patterns](#VendorGuidelinesforMicroservices-_Toc512851386)  
[Appendix B – AT&T microService Maturity
Model](#VendorGuidelinesforMicroservices-_Toc512851387)  
[Appendix C – microService (mS) FQDN Job Aid for mS name and TAM
Classifications](#VendorGuidelinesforMicroservices-_Toc512851388)

<a id="VendorGuidelinesforMicroservices-_Toc512851372"></a>

# Introduction

  
microServices is a software architectural style, in which applications
are composed from loosely coupled API services with automated and
independent lifecycles. AT&T has published 10 principles for what
constitutes a microService. Vendors must follow these principles and the
specific guidelines associated with them as specified in this document.

This document is intended to be used in conjunction with and will be
specifically incorporated in a contract or Statement of Work to provide
a specific service or product to AT&T. Vendors developing microServices
for AT&T must follow all guidelines in this document. Without access to
AT&T's internal network some of the links in this document will not
work.

There are many requirements that are not specific to microServices but
pertain to best practice software development in general. These are not
listed in this document. Most of the requirements listed in this
document are applicable to any type of software but are deemed to be
especially important for microServices.

<a id="VendorGuidelinesforMicroservices-_Toc512851373"></a>

## 1. Single capability focused

The microService architectural style composes applications from
separate, independent operations that provide the functionality needed
to perform all capabilities related to a bounded context. The scope of a
microService must be a bounded-context where all operations are cohesive
within that scope. This allows parts of the application to be changed
and evolve over time without impacting other parts of the application.
Single Capability Focused speaks to the size of the functional scope of
a microService and the cohesion of the operations it supports.There is
no hard requirement on the exact size of a microService. The best
practice is to keep the service as lightweight as possible while still
fulfilling the business requirements for the single capability.

### 1.1 Implementat least oneof themicroService design patterns listed in [microService Design Patterns](#VendorGuidelinesforMicroservices-_Appendix_A_–).

### 1.2 Execute the [microService Maturity Model](#VendorGuidelinesforMicroservices-_Appendix_B_–) during design if possible and execute (orvalidate) after construction and before production implementation.

#### 1.2.1 Score Bronze at a minimum.

*Elaboration*: The AT&T microService Maturity Modelis a spreadsheet that
asks a series of questions based on the principles in this guideline,
e.g., the intended purpose of your microService, the domain it operates
within, and the major operations it will expose. It is used to score a
microService to measure how well it adheres to the guiding principles
outlined in this document and gauges the maturity level of a
microService design and intended implementation. Validation may involve
code analysis. The AT&T roadmap owner should facilitate this process.

### 1.3 Should be composed from separate, independent operations that provide the functionality needed to perform all capabilities related to a <span class="underline">[bounded context](DDD_-_Identify_the_Bounded_Contexts.md)</span>.

### 1.4 Should support all operations (e.g. CRUD++) for the entities it owns.

#### 1.4.1 Should not create a separate microService for each operation.

### 1.5 Should be capable of being maintained by an Agile team of 5 to 9 members.

*Elaboration*: microServices are Agile. Therefore, services should be
easily maintainable by small Agile teams. The Agile guidelines advise
team sizes between 5 to 9 members.

### 1.6 Should not create highly coupled microServices.

*Elaboration*: A highly coupled microService occurs when a change to a
dependent service requires changes to the microService. The only
dependency a microService should have to another microService is its
API. Because each service is operationally encapsulated, it frees
development teams to change implementation details without worrying
about inadvertent side effects that affect other services because of
shared infrastructure. If each element in your architecture is
decoupled, having fine-grained elements allows you to make small,
evolutionary changes. Traditional service-oriented architectures are
typically designed to maximally leverage shared resources. The side
effect of a shared resources design is a lot of physical coupling, where
each service shares a monolithic database, an object-relational mapping
layer, and lots of shared implementation elements. However, traditional
service-oriented architectures make isolated change hard: when
everything is highly coupled at the implementation level to share
resources effectively, that coupling hinders isolated change. (Ford,
2015) Many of the guidelines in this document are intended to prevent
tight coupling. 
<br></br>
*Example*: If two microServices share the same database table and one
requires a change to the table, this may require both microServices to
be changed. 
<br></br>
*Example*: If a microService depends on a specific hardware infrastructure
to run then it cannot be decoupled from that infrastructure which limits
where it can run.

### 1.7 Should not create chatty microServices.

*Elaboration*: Many monolithic applications communicate in-process with
direct method invocation. When migrating to a microService architecture
remote invocation over the network is required. Care must be taken to
avoid chatty solutions that do not perform well.

### 1.8 Should not duplicate capabilities from other microServices.

*Elaboration*: Each microService should provide a unique service. It is
important that each microService be registered in the AT&T [microService
Catalog](MicroService_Catalog). The Catalog must be [checked
for duplication of
services](Discovering_the_microService_Contexts). See
[Automation](#VendorGuidelinesforMicroservices-Automation-Catalog). 
<br></br>
*Elaboration*: The catalog is a design time registry for gathering and
disseminating information about each microService. Information includes
owner contacts, description, implementation dates, domain model, API
details, etc. The AT&T roadmap owner of the microService should assist
with this requirement.

### 1.9 Should not be so small that the overhead of constructing, maintaining, and operating the service outweighs its utility.

<a id="VendorGuidelinesforMicroservices-_Toc512851374"></a>

## 2. Independence

This principle applies to all aspects of microService delivery.
microServices must be independently developed, tested, deployed,
configured, upgraded, scaled, monitored, and administered. In
particular, independently deployable is a fundamental capability.
microServices must be standalone executable processes. They cannot be
deployed within "Application Servers" alongside other services.

### 2.1 Be independently developed, tested, deployed, configured, upgraded, scaled, monitored, and administered. Independently deployable is a fundamental capability.

### 2.2 Be a standalone executable process.

*Elaboration*: Most container implementations are meant to run a single
process. A process manager is not installed by default. While it is
possible to install a process manager it tends to make the container
harder to manage. If a microService needs to run more than a single
standalone process (not including threads) then it probably needs to be
more than one microService.

### 2.3 Allow changes to be made and the microService to evolve over time without impacting other microServices.

*Elaboration*: This does not necessarily apply to major API changes which
may not be backward compatible. See the Versioning guideline in
[Independence](#VendorGuidelinesforMicroservices-_Must_use_versioning)
and Upgrades in
[Automation](#VendorGuidelinesforMicroservices-_Must_be_able).

<a id="VendorGuidelinesforMicroservices-_Must_use_versioning"></a>

### 2.4 Use versioning to ensure existing clients of a microService are not forced to flash-cut with interface changes.

#### 2.4.1 Use versioning in all APIs.

*Elaboration*: API URL format should be:

"http\[s\]://serverBaseURL{/routing}\*{/APIName}/{version}{/resourcePath}"  
where version must be the major version of the API in the format vN
where N is a positive integer.

#### 2.4.2 Use versioning in code base. See [CDP ECO Branching/Tagging/Versioning Best Practices](CDP_ECO_Branching_Tagging_Versioning_Best_Practices).

*Elaboration*: At the start of a release development cycle (i.e. per
sprint, every other sprint, etc.), set the application pom version (or
appropriate version file if not Maven) to the appropriate version. The
format should be: 
X.Y.Z-SNAPSHOT (X Major, Y Minor, Z Patch) 
Ensure the major or minor version has been incremented since the last
production deployment (unless already working from an existing release
branch). Increment major version if major/significant enhancements are
planned (e.g. incompatible API changes.) Increment minor version if
planned enhancements are not significant (e.g. backwards compatible
changes). Increment patch version if performing bug fixes (i.e.
backwards compatible bug fixes). Refer to [Semantic
Versioning](https://semver.org/)for additional versioning direction.

<a id="VendorGuidelinesforMicroservices-_Must_follow_all"></a>

### 2.5 Follow all AT&T Supplier Information Security Requirements (SISR) for applications.

*Elaboration*: AT&T Supplier Information Security Requirements establish
the minimum requirements for securing computing and networking
infrastructure and for classifying and protecting information at AT&T.
Please see an AT&T microServices Architect for more information.

<a id="VendorGuidelinesforMicroservices-_Must_use_fully"></a>

### 2.6 Use [fully qualified domain names (FQDN)](https://en.wikipedia.org/wiki/Fully_qualified_domain_name) that conform to a fully qualified java class name for microServices names.

#### 2.6.1 Use unique microServices names.

*Elaboration*: Must be unique without regard to upper and lower case.  
<br></br>
*Example*: com.att.marketing and com.att.Marketing are not unique.

#### 2.6.2 Use letters and numbers only.

*Example*: The dash character cannot be used since Kubernetes turns dots
into dashes.

#### 2.6.3 Use com.att as the prefix for all microservice names except as specified in the example below

#### 2.6.4 Should use abbreviations for namespaces when possible.

*Example*: Use com.att.cust.ret.MyService instead of
company.americantelephoneandtelegraph.customermanagement.retention.MyService.

#### 2.6.5 Should use the AT&T [Taxonomy framework](#VendorGuidelinesforMicroservices-_TAM_Functional_Hierarchy) in namespaces where appropriate. See this [Job Aid](#VendorGuidelinesforMicroservices-_Appendix_C_-_1).

#### 2.6.6 Should not use needlessly verbose names

#### 2.6.7 Should not use digits &lt;0-9&gt; as the first character in any name or namespace

#### 2.6.8 Should not reflect an organization in AT&T

*Elaboration*: Use all lowercase letters and numbers that are dot "."
separated for namespace parts followed by a dot separated camel case
name. 
<br></br>
*Elaboration*: In some cases, multiple organizations / teams may create
microservices in the same domain according to the One ATT Framework
taxonomy, which causes a domain conflict. In this case, there are 3
options:

-   The development teams causing the domain conflict should be
            reorganized into the same organizational structure.
-   The operations teams causing the domain conflict should be
            reorganized into the same organizational structure.
-   The One ATT Framework model is not sufficient and an
            additional "domain-discriminator" must be added to truly
            represent the distinct bounded context of the microservice.
            The discriminator should be a logical name representing the
            reason for the subdomain (e.g. business unit, product line,
            functional business qualifier).

*Example*: *Microservice
**FQDN:==com.att.&lt;ns&gt;.<sub>1-n</sub>&lt;Name&gt;***

*1. The naming guidelines assumes "**com.att**" as a literal beginning
of internal microServices names. Other literals are possible but require
an exception.*

*a. com.&lt;vendor&gt;… // For vendor MSs*

*b. org.&lt;org&gt;… // For some open source services*

*c. com.&lt;subsidiary&gt; // E.g. com.dtv*

*2.* *&lt;ns&gt;* ***:== &lt;a-z&gt;1-n&lt;a-z 0-9&gt;0-n*** *// Lower
case letters & numbers, abbreviations are often best*

*3.* *&lt;Name&gt;* ***:==&lt;A-Z&gt;1-n&lt;a-z A-Z 0-9&gt;n*** *//
Upper camel case name. e.g. AccountProfile, TNPortSvc*

### 2.7 Use [Namespace Naming Guidelines](Naming_Guidelines)

*Elaboration*: Namespace is a grouping of roles, users and permissions.
Namespace is a way to allow multi-tenancy and control access to manage
"who" can do "what" and "where".

#### 2.7.1 Use `com.att.<AppID>[.<ScrumTeamName>|<SubAppID>]` for Team Namespace.

*Elaboration*: ScrumTeamName and SubAppID are optional.  
<br></br>
*Example*: com.att.csi.cpsvc or com.att.instar

#### 2.7.2 Use `<TeamNamespace>-<env>[-<subEnv>]` for Kubernetes Namespace.

*Elaboration*: All periods are replaced with dashes in Kubernetes
namespaces. 
<br></br>
*Example*: com-att-csi-prod or com-att-csi-qa or com-att-csi-dev-Q1

#### 2.7.3 Use `lower_case(team namespace + "/" + serviceName).<verNumber>` for Docker Namespace.

*Example*: com.att.csi/e911address:1.0.0

#### 2.7.4 Use [microService FQDN](#VendorGuidelinesforMicroservices-_Must_use_fully) for [GRM](https://github.com/att/GRM-Edge/wiki) endpoint

*Elaboration*: GRM (Global Resource Manager) is used for tracking,
registering, and managing services. It provides multi-tenant aware
access to perform read-only and administrative functions for services
hosted in compute nodes within the cloud. 
<br></br>
*Example*: com.att.provisionconf.sene.E911Address  
<br></br>
*Elaboration*: Acceptable alternatives to com.att are specified in the
example above.

### 2.8 Should use the [One ATT Framework](#VendorGuidelinesforMicroservices-_TAM_Functional_Hierarchy) taxonomy framework to categorize microservices.

*Elaboration*: The One ATT Framework is based on the [TM Forum's The
Application Framework
(TAM)](https://www.tmforum.org/application-framework/).

### 2.9 Should be stateless.

*Elaboration*: The use of state should be avoided to facilitate the
movement of traffic from one instance of the microService to another.

### 2.10 Should not deploy a microService within "Application Servers" alongside other services.

*Elaboration*: This specifically applies to containerized software. While
there may be a need to run an application server in a container there
should not be more than one application running in a container. Many of
the services provided by application servers are provided by the
container tools, for example, kubernetes and docker. 
<br></br>
*Example*: There should never be a need to hot deploy java code into a
running java process in production.

<a id="VendorGuidelinesforMicroservices-_Toc512851375"></a>

## 3. Encapsulation

Encapsulation enables technology evolution and innovation by ensuring
that individual microServices can evolve their implementations and be
implemented using new technology without impacting their consumers or
other microServices. microServices must hide implementation details.
This insulates microService consumers from changes either within or
downstream from the services they consume. As part of encapsulation,
microServices must keep persistent data private to the service and
accessible only via its API. In other words, microServices must not
integrate at the data layer. This means microServices must not share the
same database or database schema with other services.

### 3.1 Have a well-defined interface contract sufficient to create service level agreement.

### 3.2 Hide implementation details.

*Elaboration*: This insulates microService consumers from changes either
within or downstream from the services they consume. Changes to the
implementation of a microService should not affect consumers. 
<br></br>
*Example*: A microService that allows changes to persistent data by
consumers outside of the defined interface agreement may require updates
to the interface agreement and thus the consumers or may cause an outage
when the consumer can no longer access the data.

<a id="VendorGuidelinesforMicroservices-_Must_provide_an"></a>

### 3.3 Provide an API interface.

#### 3.3.1 Should be RESTful as a first choice.

#### 3.3.2 May be SOAP/WSDL.

*Elaboration*: It is recommended that those APIs be converted to RESTful
Web Services when business conditions permit. 
<br></br>
*Elaboration*: Some specialized network solutions may require [Session
Initiation
Protocol](https://en.wikipedia.org/wiki/Session_Initiation_Protocol)
(SIP), [Real-time Transport
Protocol](https://en.wikipedia.org/wiki/Real-time_Transport_Protocol)
(RTP/RCTP), or [real-time charging
protocols](https://en.wikipedia.org/wiki/Real-time_charging) (i.e.
[Diameter](https://en.wikipedia.org/wiki/Diameter_(protocol))). 
<br></br>
*Elaboration*: AT&T has technical standards for designing APIs, including
RESTful and SOAP, that must be followed.

#### 3.3.3 Should have text payloads less than 500KB.

#### &ensp;&ensp;3.3.3.1 Should paginate, or treat as an attachment, payloads greater than 500KB.

#### 3.3.4 Have procedures in place for deprecating API endpoints.

#### 3.3.5 Follow AT&Ts [Northbound API standards](Northbound_APIs_-_AT_T_Technology_Policy) and be reviewed bythe Northbound Governance team if exposed outside of AT&T or used by a non-AT&T entity.

*Elaboration*: Northbound APIs (NB APIs) expose functions to developers
who are external to AT&T for use in their applications. Northbound APIs
must comply with applicable legal, regulatory, security and policy
requirements. The review will typically be initiated by the AT&T roadmap
owner of the microService.

#### 3.3.6 Be in[API360](API360) prior to deployment.

*Elaboration*: API360 enables API Platform stakeholders with accurate and
real-time API insights by relying on a simple concept of discovering API
metadata information from development, deployment, test, and operation
repositories and correlating that information with metrics from test
execution and operations. 
<br></br>
*Elaboration*: Read-only access to the source code repository for a
mechanized account must be added and notification sent to the API360
team before the microService is deployed in AT&T. The AT&T roadmap owner
of the microService can provide more details.

### 3.4 Have its own data and logic, either via or its own database or its own schema.

#### 3.4.1 Use an AT&T standard virtualized, scalable [database software](Determine_Data_Storage_Needs), if a database is required, that can meet the performance/latency requirements of the service – MySQL, MariaDB, Cassandra, Oracle.

#### 3.4.2 Publish the anticipated data replication delay for near-real-time updates.

#### 3.4.3 Should not be the System of Record (SoR) for a data element that is the SOR for another microService.

*Elaboration*: SoR microServices are those that directly read and write
the data from and to a database. This encapsulates the basic data domain
operation for a logical entity that is reflected in physical database
design. The CRUD operations are obvious to these microServices. One
basic and most fundamental principle of a microService is to have its
data private to that service only meaning no other services will be
sharing that data. 
Because microservice's encapsulate their persistent data and do not
share direct access to their persistent storage facilities, data caching
to satisfy performance requirements is common in a microservice
architecture. It is important that microservices that cache data obtain
the cached data from the System of Record microservice instead of a
microservice that also caches the SoR data. This ensures that cached
data is the correct and most current data. See [microService Design
Patterns](#VendorGuidelinesforMicroservices-_Appendix_A_–) for
acceptable cache design patterns.

<a id="VendorGuidelinesforMicroservices-_Must_provide_up"></a>

#### &ensp;&ensp;3.4.3.1 Provide up to a full image of the SoR data to other contexts (e.g., analytics, microServices that cache the data) using methods specified by the [Data Movement Policy](Data_Movement_-_AT_T_Technology_Policy) as required by projects.

*Elaboration*: The Data Movement Policy is an AT&T standard that directs
file-based and message-based data movement to use the [Data Movement as
a Platform (DMaaP)](https://github.com/att/dmaap-framework). DMaaP
Message Router is areliable, high-volume pub/sub messaging service with
a RESTful HTTP API that is delivered as a web service using
[AJSC](https://github.com/att/AJSC) framework. An AT&T microServices
architect can provide more information about the Data Movement Policy.

#### &ensp;&ensp;3.4.3.2 Provide incremental changes of the SoR data to other contexts (e.g., analytics, microServices that cache the data) using methods specified by the Data Movement Policy as required by projects.

*Elaboration*: See [microService Design Cache Pattern
5b](#VendorGuidelinesforMicroservices-_Cache_Population).

#### &ensp;&ensp;3.4.3.3 Support immutable key values for each of their SoR data entities.

#### &ensp;&ensp;3.4.3.4 Obtain cached data from the data's SoR and not from a microService that also caches the data.

*Elaboration*: This ensures that cached data is the correct and most
current data.

#### &ensp;&ensp;3.4.3.5 May use [XA transactions](https://en.wikipedia.org/wiki/X/Open_XA) as part of the implementation.

*Example*: A microService operation may alter multiple databases or a
database and a JMS queue in the context of an XA transaction.

#### &ensp;&ensp;3.4.3.6 Should not participate in XA transactions with consumers.

*Elaboration*: XA transactions support [ACID
guarantees](https://en.wikipedia.org/wiki/ACID), and therefore require
resource locking. Resource locking is blocking in nature. This property
greatly reduces the throughput, response times, and scalability of
participating services and their clients. 
<br></br>
*Elaboration*: XA transactions require high availability of resources,
which cannot be guaranteed in many distributed microServices
environments. 
<br></br>
*Elaboration*: microServices that expose XA transactions to their
consumers break encapsulation because they are exposing the fact that
they are implemented using an XA resource. If the microService were to
change its implementation to not use an XA resource (e.g., Oracle to
Cassandra) then the interaction with the microServices' consumers would
break.

#### &ensp;&ensp;3.4.3.7 Should not change cached data without ensuring that the associated SoR is also updated.

<a id="VendorGuidelinesforMicroservices-_Must_keep_persistent"></a>

### 3.5 Keep persistent data private to the service and accessible only via its API.

*Elaboration*: Persistent data is stored on a backing store that lives
beyond the life of an operating system process. See the section on [Flat
Storage Types and Provisioning](Determine_Data_Storage_Needs) for a
description of persistent storage. Also see these
[FAQs](FAQ_--_Persistent_Volumes).

#### 3.5.1 Comply with the AT&T <span class="underline">[Data Inventory Policy](Data_Inventory_-_AT_T_Technology_Policy)</span>.

*Elaboration*: The Data Inventory Policy is an AT&T standard that collects
data entity and attribute information from across the enterprise into
one place, provides visibility into technical meta-data from all
data-stores and standardizes strategic tools for general use in support
of data investigation. Data discovery occurs through a process called
'Data Profiling' where inventory, analysis, and classification of
production data assets is collected and stored into a database. This
requirement is normally met by the AT&T roadmap owner of the
microService.

<a id="VendorGuidelinesforMicroservices-_Must_comply_with"></a>

#### 3.5.2 Comply with the AT&T [Metadata Enrichment Policy](Metadata_Enrichment_-_AT_T_Technology_Policy).

*Elaboration*: The Metadata Enrichment Policy (MEP) is an AT&T standard
that identifies tasks that must be completed to ensure the metadata of
applications impacted by funded projects are documented. The AT&T
roadmap owner of the microService can assist the Business Data Stewards
or MOTS Application Owners to complete the Data Supply Chain (DSC) Data
Maturity Survey and provide other required metadata.

#### 3.5.3 Encapsulate persistent data such that no other entity may directly accessitforCRUD operations.

*Elaboration*: This excludesOperational use cases such as table repair
processes, data cleanup processes,metadata collection,etc.

#### 3.5.4 Should notdirectlyaccess persistent data stores that are not encapsulated by the microService.

*Elaboration*: This does not preclude a microService from calling other
APIs to obtain data.

#### 3.5.5 Should restrict use of [Kubernetes volumes](Persistence_Volume_for_container_in_Kubernetes_platform) for managing data to the following types.

#### &ensp;&ensp;3.5.5.1 emptyDir

#### &ensp;&ensp;3.5.5.2 glusterfs

#### &ensp;&ensp;3.5.5.3 secret

#### &ensp;&ensp;3.5.5.4 persistentVolumeClaim

#### &ensp;&ensp;3.5.5.5 downwardAPI

#### &ensp;&ensp;3.5.5.6 projected

*Elaboration*: [CDP (Continuous Deployment
Platform)](#VendorGuidelinesforMicroservices-CDP) supports glusterfs and
heketi. Other types of volumes may be used on dedicated clusters if they
are supported by the client. 
<br></br>
*Elaboration*: [hostPath](How_to_use_HostPath_Volume) volumes
are restricted. 
<br></br>
*Elaboration*: All other volume types are discouraged unless exceptional
circumstances dictate their use.

<a id="VendorGuidelinesforMicroservices-_Must_use_the"></a>

### 3.6 Use AT&T's internal Docker Repository based on Nexus.

*Elaboration*: AT&T hosts an internal Docker registry based on Sonatype's
open source Nexus Repository Manager. AT&T adds in-house developed
custom plugins on top of the open source product such as [Application
Authentication
Framework](https://wiki.onap.org/pages/viewpage.action?pageId=3247151)
(AAF) for authentication and authorization and Clair for vulnerability
scanning. Any microService running in the AT&T network must use this
repository. 
<br></br>
*Elaboration*: AAF allows applications to organize software
authorizations. A Namespace, in AAF, is the ensemble of Roles,
Permissions, and Identities controllable within the domain assigned to a
member of the Organization's chain-of-command.

#### 3.6.1 Authenticate (e.g., docker login) when pushing images.

#### 3.6.2 Scan images for vulnerabilities.

*Elaboration*: Scanning is done automatically by Clair when images are
pushed to the AT&T Nexus repository. Images with critical
vulnerabilities cannot be pushed.

#### 3.6.3 Should not add Images to the AT&T repository directly from an external source.

### 3.7 Have procedures in place for disabling and removing the microService.

*Elaboration*: This can be part of the orchestration service (e.g.,
kubernetes).

### 3.8 Encapsulate non-microService based application capabilities that a microService exposes such that the scope of impact is limited to one microService when the application's capabilities are changed or replaced.

### 3.9 Encapsulate non-microService based applications that do not offer HTTP or HTTPS based interfaces by one or more microServices that implement one of the non-microService integration patterns specified in section 3 of the [microService Design Patterns](#VendorGuidelinesforMicroservices-_Integration_with_non-microServices).

### 3.10 Should sign Docker images using an authorized signatory private key associated with a Digital Certificate issued by an AT&T approved Certificate Authority (currently VeriSign).

*Elaboration*: [Docker Content
Trust](https://docs.docker.com/engine/security/trust/content_trust/)
should be used to achieve this.

  

<a id="VendorGuidelinesforMicroservices-_Automation_1"></a>

<a id="VendorGuidelinesforMicroservices-_Toc512851376"></a>

## 4. Automation

Automation applies to all aspects of a microService. Automation means
embracing DevOps and continuous integration and delivery processes
(CI/CD).

### 4.1 Automate all aspects of the microService - testing, packaging, build, deployment, scaling.

*Elaboration*: Details about each aspect are found elsewhere in this
document.

### 4.2 Be deployable using Jenkins.

*Elaboration*: Jenkins is used extensively at AT&T to automate software
deployment. For example, the AT&T Eco Tool ([Eco
UI](https://github.com/att/Eco-UI/wiki) plus [Eco
Pipeline](https://github.com/att/deploymentpipeline/wiki)) uses Jenkins
in its pipeline process when creating new microServices.

<a id="VendorGuidelinesforMicroservices-CDP"></a>

### 4.3 Use kubernetes to orchestrate the microService within the framework of the [Continuous Deployment Platform](https://github.com/att/CDP-OSS-Setup) (CDP).

*Elaboration*: Continuous Deployment Platform (CDP) is a framework and
integration of many open-source tools and products to provide the
complete development, construction, packaging, deployment, and
monitoring of microServices. CDP provides a robust run-time fabric for
delivering application software by providing industry-leading Open
Source-based capabilities in an "as a Service" model for applications to
use in the software delivery process, providing patterns and practices
for common application types through a series of industry-leading Open
Source-based SDK's and providing abstraction from infrastructure to
allow portability of applications across cloud and non-cloud
environments.

<a id="VendorGuidelinesforMicroservices-_Must_be_able"></a>

### 4.4 Be able to do rolling, zero-touch upgrades and downgrades.

*Elaboration*: Upgrades should follow the standard paradigm of onboarding
and validating a new version, building a new instance with the new
version, transferring traffic to that instance and killing the old
instance. There should not be a need to provide a different
update/upgrade mechanism. 
<br></br>
*Elaboration*: CDP and kubernetes will satisfy this requirement.

#### 4.4.1 Support hitless staggered/rolling deployments between its redundant instances to allow "soak-time/burn in/slow roll" which can enable the support of low traffic loads to validate the deployment prior to supporting full traffic loads.

#### 4.4.2 Support at least two major versions of the microService to co-exist within production environments at any time so that upgrades can be applied across multiple systems in a staggered manner.

<a id="VendorGuidelinesforMicroservices-Automation-Catalog"></a>

### 4.5 Complete and maintain an entry in the AT&T [microServices Catalog](MicroService_Catalog).

*Elaboration*: The catalog is a design time registry for gathering and
disseminating information about each microService. Information includes
owner contacts, description, implementation dates, domain model, API
details, etc. It helps with full understanding of the state and scope of
the Microservices portfolio by communicating and managing the lifecycle
of the services, and by identifying and highlighting the dependencies
between services and consumers. The AT&T roadmap owner should complete
this activity and can provide more detailed information.

### 4.6 Use the AT&T Eco Tool ([Eco UI](https://github.com/att/Eco-UI/wiki) plus [Eco Pipeline](https://github.com/att/deploymentpipeline/wiki)) to build and deploy microServices.

*Elaboration*: The AT&T Eco tool provides an easy-to-use, self-service
automation process to generate a new microService based on defined
[seeds/templates](https://github.com/att/Eco-UI/wiki/1&#41;-User-Guide#seed-templates)
such as [AJSC](https://github.com/att/AJSC). The Eco tool provides the
following deliverables:

-   New Codecloud repository in the provided Codecloud project.
        <sup>1. CodeCloud is AT&T's internal git repository.</sup>
-   Generated microService code based on the selected seed/template
        (for example, AJSC) uploaded to the new repository
-   Jenkinsfile defining the initial CI/CD process uploaded to the
        new repository
-   Jenkins multibranch job in the provided Jenkins instance
-   AT&T Eco Pipeline configuration

### 4.7 Should use standard [AT&T seed templates](https://github.com/att/Eco-UI/wiki/1&#41;-User-Guide#seed-templates) from the AT&T Eco Tool ([Eco UI](https://github.com/att/Eco-UI/wiki) plus [Eco Pipeline](https://github.com/att/deploymentpipeline/wiki)).

*Elaboration*: An Eco seed is a starting point of a solution that creates
a template with production ready enterprise capabilities that can be
customized or extended depending onthe application specific business
needs. The goal is to bring the consistent proven best practices
allowing application teams to focus on plugging in the core business
logic.

### 4.8 Should not use docker swarm.

### 4.9 Should not require any manual work or human intervention to deploy other than configured approval points in the pipeline process.

*Elaboration*: The Eco tool provides the capability of configuring
[approval
points](https://github.com/att/Eco-UI/wiki/1&#41;-User-Guide#pipeline-flows)
at various stages of the deployment process, e.g., before deploying to
production.

<a id="VendorGuidelinesforMicroservices-_Toc512851377"></a>

## 5. Consumer First

Consumer First is about making it as simple and easy as possible for the
consumers of a microService to successfully use it. This includes human
consumable documentation, programmatic metadata, and mechanized tools
for service discovery and routing to the service.

### 5.1 Include human consumable documentation that contains:

-   A catalog of APIs and how to call them.
-   Description of the microService.
-   Architecture diagram.
-   Contact and on-call information.
-   Onboarding and development guides.
-   Request flow, endpoints and dependencies.
-   FAQs.

### 5.2 Provide changes to the documentation with all changes to the microService.

### 5.3 Have programmatic metadata. See [Encapsulation](#VendorGuidelinesforMicroservices-_Must_comply_with).

*Elaboration*: Metadata must describe the microService for purposes of
discovery and identification. It must be capable of being consumed by
other services, typically via an API. 
<br></br>
*Example*: WSDL/XSD,[Open API](https://openapis.org/)

### 5.4 Use mechanized tools for service discovery and routing, including the discovery of dependent services. See [Discoverable](#VendorGuidelinesforMicroservices-_Discoverable).

<a id="VendorGuidelinesforMicroservices-_Highly_Observable"></a>

<a id="VendorGuidelinesforMicroservices-_Toc512851378"></a>

## 6. Highly Observable

Provides insight and understanding of how request paths are processed
and flow across services. Since large applications consist of many
distributed services there is a need to collect, aggregate, and analyze
logs and metrics across all services. It's important to follow logging
standards that provide ways to correlate requests through the service
flow and be able to view the call chains or graphs.

### 6.1 Identify and monitor key metrics at the host, infrastructure, and microService levels. Must interface with AT&T run time platforms for [monitoring and metrics](Cluster_Monitoring_Tools).

#### 6.1.1 Interface with [Prometheus](Prometheus_Documentation).

*Elaboration*: Prometheus captures and records the microService metrics on
the Prometheus server. microServices can move, fail and restart, or be
scaled up/down and metrics are still captured and recorded. Metrics
include node-level metrics (CPU and memory utilization, system load,
etc), cluster-level metrics (pod and container), and microService
metrics (request count, JMX metrics, etc.) 
<br></br>
*Elaboration*: Java-based services can set metrics other than the default
by using this [Prometheus JVM
Client](https://github.com/prometheus/client_java). When the
microService is deployed to a kubernetes cluster it must be flagged with
the Prometheus annotation prometheus.io/scrape.ne: 'true'. That tells
Prometheus that this application has metrics for it to get. 
<br></br>
*Example*:

``` java
apiVersion: v1
kind: Service
metadata:
  annotations:
    prometheus.io/scrape: 'true'
  labels:
    name: prom-svc
  name: prom-svc
spec:
  selector:
    app: prometheus
  type: LoadBalancer 
  ports:
    - port: 80
      protocol: TCP
      targetPort: 9090
```

#### 6.1.2 Provide alerts that are actionable and defined by signal-providing thresholds.

#### &ensp;&ensp;6.1.2.1 Use [AT&T's Alert Manager](Cluster_Monitoring_Tools#ClusterMonitoringTools-external-AlertManager).

*Elaboration*: Alerts are derived from
[Prometheus](Prometheus_Documentation). Prometheus pushes
alerts to an Alert Manager which can send the alerts to email, text
messages, or IM. Default alerts are configured today. Capability for the
application team to define custom alerts is being developed. 
<br></br>
*Example*: Sample default alerts currently defined are:  
![](attachments/806425095/806425094.png)

![](attachments/806425095/806425096.png)

#### 6.1.3 Should use [Grafana](Grafana_Documentation) to monitor the metrics produced by Prometheus.

<a id="VendorGuidelinesforMicroservices-_Must_include_the"></a>

### 6.2 Include the ability to collect, aggregate, and analyze logs and metrics.

#### 6.2.1 Include the ability to correlate requests through the flow across services through logs.

#### 6.2.2 Should log to stdout and stderr.

#### 6.2.3 Should use the [Elastic PaaS](Introduction_to_Elastic_PaaS) standard logging framework

*Elaboration*: AT&T uses a standard logging framework, Elastic PaaS, that
is a combination of off the shelf open source programs specifically
selected and combined to provide a distributed, high speed end to end
logging, search and analytics solution. This framework is pre-installed
and configured in all Kubernetes clusters deployed within AT&T.
Developers do not need to code for nor deploy the services to use
them. 
<br></br>
*Elaboration*: [Logstash](https://www.elastic.co/products/logstash) or
[Beats](https://www.elastic.co/products/beats) can be used by users to
collect, parse, filter, enrich and shiplog filesor data toElasticsearch.
Logstash is an open source tool for managing events and logs. The Beats
are open source data shippers that you install as agents on your servers
to send different types of operational data to Elasticsearch. 
<br></br>
*Elaboration*:
[ElasticSearch](https://www.elastic.co/products/elasticsearch) is
asearch and analytics engine and is also a JSON based datastore.
Elasticsearch is responsible for storing all the logs passed to it by
Logstash and Beatsfor indexing and searching. It provides data based on
query requests sent by clients such as Kibana. The Kubernetes clusterhas
at least one Elasticsearch server running for both system and
uncategorized logs. 
<br></br>
*Elaboration*: [Kibana](https://www.elastic.co/products/kibana) is a tool
for visualizing and analyzing the data stored in Elasticsearch. The
Kubernetes clusterhas a Kibana dashboard available for viewing the logs
stored in the local Elasticsearch server. 
<br></br>
*Elaboration*: This is very important since microServices are ephemeral
and maybe rescheduled on any node. Logging into a server and checking
logs will soon be outdated.

### 6.3 Be scanned by AT&T for vulnerabilities and malware.

*Elaboration*: Scans occur when images are pushed to the internal AT&T
repository. See
[Encapsulation](#VendorGuidelinesforMicroservices-_Must_use_the).

### 6.4 Enable kubernetes [health check probes for liveness and/or readiness](Health_Checks).

*Elaboration*: A liveness probe checks if the container in which it is
configured is still running. If the liveness probe fails, the kubelet
kills the container, which will be subjected to its restart policy. 
<br></br>
*Elaboration*: A readiness probe determines if a container is ready to
service requests. If the readiness probe fails a container, the
endpoints controller ensures the container has its IP address removed
from the endpoints of all services. A readiness probe can be used to
signal to the endpoints controller that even though a container is
running, it should not receive any traffic from a proxy. 
<br></br>
*Example*: Do set a liveness check by configuring the
template.spec.containers.livenessprobestanza of a pod configuration. Do
set a readiness check by configuring
thetemplate.spec.containers.readinessprobestanza of a pod configuration.

#### 6.4.1 Should run health checks on a separate channel within the communication layer.

### 6.5 Document all incident and outage procedures.

### 6.6 Understand and document all [resource requirement](Managing_Resources_in_a_Shared_Cluster)s (CPU, memory, etc.).

*Elaboration*: Must follow a 3-step approach to make sure microServices do
not exceed capacity.

1. Document expected resource requirements up front.

2. Monitor usage

3. When expected capacity is exceeded work with support team to scale
down or move to a large cluster. Clean up consists of:

a. Identifying resources that are no longer needed.

b. Identify resources that are consuming a disproportionate amount of
the cluster

c. Remove resources accordingly

d. Alert developers if memory leaks are suspected

### 6.7 Apply [resource quotas](How_to_Work_Around_Shared_Cluster_Quotas) to each namespace.

*Example*:  

``` java
kubectl apply -f default-rq-lr.yml -n com-att-example
default-rq-lr.yml:
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-resources
spec:
  hard:
    pods: "100"
    requests.cpu: "2"
    requests.memory: 4Gi
    limits.cpu: "4"
    limits.memory: 8Gi
—
apiVersion: v1
kind: ResourceQuota
metadata:
  name: storage-resources
spec:
  hard:
    requests.storage: 100Gi
    persistentvolumeclaims: "10"
—
apiVersion: v1
kind: ResourceQuota
metadata:
  name: network-resources
spec:
  hard:
    services: "50"
    services.loadbalancers: "20"
    services.nodeports: "20"
—

 # Sets default limit and request for pods that do not specify them

apiVersion: v1
kind: LimitRange
metadata:
  name: limits
spec:
  limits:
  - default:
      cpu: 200m
      memory: 1Gi
    defaultRequest:
      cpu: 100m
      memory: 256Mi
    type: Container
```

### 6.8 Should define the amount of traffic one instance of the microService can handle.

### 6.9 Should not require elevated privileges, e.g., processes running as root or containers running in privileged mode.

*Elaboration*: microServices must follow AT&T security requirements which
states that software cannot run as root without a variance from
Security. See the note in the <span
class="underline">[Independence](#VendorGuidelinesforMicroservices-_Must_follow_all)</span>
section pertaining to Supplier Information Security Requirements
compliance. microServices that must run as root inside a container
should be isolated from other containers.

<a id="VendorGuidelinesforMicroservices-_Toc512851379"></a>

## 7. Highly Resilient

Building applications as a cohesive set of services requires the ability
to tolerate and gracefully handle failures of all kinds. Services must
be able to detect failures quickly and workaround them if possible.

### 7.1 Tolerate and gracefully handle failure of all kinds. Must be able to automatically detect failures and work around them using backups, alternatives, fallbacks, and caching.

-   ### Failures of dependent services.

-   ### Single platform failures including hypervisor, server, or data center.

*Elaboration*: See [Designing for High
Availability](Designing_for_High_Availability)

#### 7.1.1 Handle the restart of a single instance without requiring all instances to be restarted.

#### 7.1.2 Handle the start or restart of instances in any order with each instance establishing or re-establishing required connections or relationships without requiring instance(s) to be started/restarted in a particular order.

*Elaboration*: Some failures can be handled by the orchestration service
(kubernetes) which can detect, for example, if a service has failed and
restart it.

### 7.2 Be able to rapidly respond to the changing conditions of the underlying infrastructure.

#### 7.2.1 Be able to migrate traffic between instances.

#### 7.2.2 Be able to drain traffic from an instance.

#### 7.2.3 Be able to throttle traffic from clients when the load is too high for the microService to handle.

*Elaboration*: When a client sends more traffic to the microService than
it can handle further requests must be gracefully rejected until the
load level becomes acceptable. DME2 provides a throttling service. See
[Discoverable](#VendorGuidelinesforMicroservices-_Must_connect_consumers). 
<br></br>
*Elaboration*: Kubernetes supports operations to [drain a
node](https://kubernetes.io/docs/tasks/administer-cluster/cluster-management/)
by gracefully terminating all pods on the node.

### 7.3 Support independent horizontal scaling, by adding/removing instances, in response to demand loads rather than vertically by adding larger VMs or increasing the resources in the VM.

#### 7.3.1 Scale independently of other microServices.

#### 7.3.2 Automatically advertise newly scaled components so there is no manual intervention required.

#### 7.3.3 Scale across servers, racks, datacenters, and geographic regions.

*Elaboration*: The orchestration service (kubernetes) will handle
horizontal scaling in most cases. microServices must not duplicate the
services that kubernetes provides nor do anything to prohibit the use of
those services. 
<br></br>
*Example*: Kubernetes supports operations that will [scale a
microService](https://kubernetes.io/docs/tasks/administer-cluster/cluster-management/)
up or down. 
<br></br>
*Example*: A microService that does not implement health checks or
implements them in a way that prohibits kubernetes from using them will
restrict the scaling services that kubernetes provides.

### 7.4 Clearly specify load and traffic volumes. See [Highly Observable](#VendorGuidelinesforMicroservices-_Highly_Observable).

### 7.5 Perform automated capacity planning performed on a scheduled basis.

### 7.6 Identify and document resource bottlenecks and requirements

### 7.7 Perform comprehensive automated unit, component, contract, failover, chaos/disruptive, scalability, regression, performance, and reliability testing.

#### 7.7.1 Use the AT&T <span class="underline">[*microService Test Automation Framework*](microService_Test_Automation_Framework)</span>.

*Elaboration*: Also see [Contract Testing User
Guide](Contract_Testing_User_Guide).

#### &ensp;&ensp;7.7.1.1 Should use <span class="underline">[jUnit](https://junit.org/)</span> for testing Java based microServices.

#### 7.7.2 Perform failover testing at least twice annually with little to no manual intervention.

#### 7.7.3 Perform efficiency testing by benchmarking performance with a reference workload and associated performance metrics on a reference Network Cloud (or, when appropriate, additional benchmarking on a bare metal reference platform).

#### 7.7.4 Use [SonarQube](https://docs.sonarqube.org/display/SONAR/Documentation) for code analysis.

*Elaboration*: SonarQube is an open source quality management platform,
dedicated to continuously analyze and measure technical quality, from
project portfolio to method. The service is provided by AT&T and is run
by default for most microServices. Developers can configure SonarQube to
do extensive analysis beyond the default.

### 7.8 Implement efficient data replication mechanisms to ensure data is consistent between redundant instances of the data source.

*Elaboration*: Efficient data replication is essential for
geographic-redundancy which is essential for most microServices. Data
sources must be partitioned adequately to maintain performance under
load. Avoid performance-sapping data center-to-data center replication
delay by applying techniques such as caching and persistent transaction
paths. Eliminate replication delay impact between data centers by using
a concept of stickiness (i.e., once a client is routed to data center
"A", the client will stay with Data center "A" until the entire session
is completed). 
<br></br>
*Elaboration*: The AT&T [Data Movement
Policy](#VendorGuidelinesforMicroservices-_Must_provide_up) explains
replication. See [Persistence Volume
usage](Persistence_Volume_usage_for_static_and_dynamic_volume)
for a specific example of using replication in CDP.

### 7.9 Provide the ability to auto discover and connect to redundant data source instances. See [Discoverable](#VendorGuidelinesforMicroservices-_Discoverable).

### 7.10 Should include circuit breakers to prevent unhealthy microServices from making requests.

### 7.11 Should include circuit breakers to prevent production traffic from being sent to unhealthy hosts and microServices.

### 7.12 Should not provide resiliency for things that the platform will take care of such as endpoint discovery, failover, detection, and replacement of failed containers.

*Elaboration*: The orchestration system (kubernetes) will take care of
failover, detection, and replacement of failed containers. microServices
must use a discovery service to detect service endpoints. They must not
provide their own and require other microServices to use it.

<a id="VendorGuidelinesforMicroservices-_Toc512851380"></a>

## 8. Infrastructure Agnostic

microServices must be portable and elastic. Moving a service across
hosts, datacenters, or clouds should not be a problem. They should not
be dependent on static addresses or ports when possible. As services are
taken in and out of operation, they must be able to discover their
dependent services as well as be discoverable themselves.

### 8.1 Be portable and elastic.

*Elaboration*: Moving a microService implementation across hosts, data
centers or cloud must not be a problem. Running enterprise applications
in a single datacenter and/or cloud is a thing of the past. The ability
to move to the cloud and migrate between clouds is the new reality.
microServices must be designed to be easily moved between and across
clouds. This requires microServices to be packaged in a standard way
including the software and all dependencies into a portable format. 
<br></br>
*Example*: Linux Containers (e.g. [Docker](https://www.docker.com/)) along
with an orchestration service (e.g. Kubernetes) have become a popular
solution to enable this portability. 
<br></br>
*Elaboration*: microServices must be able to adapt to workload changes by
provisioning and de-provisioning resources in an autonomic manner, such
that at each point in time the available resources match the current
demand as closely as possible. The orchestration system will assist with
this but the microService must be designed to facilitate it. 
<br></br>
*Example*: Several of the guidelines in this document are pertinent to
elasticity. For example, the microService must publish metrics that will
allow the orchestration system (e.g., kubernetes) to determine the load
on the microService. The microService must support independent
horizontal scaling, by adding/removing instances. The microService must
add available instances to a service registry for consumer lookup.

### 8.2 Use standard AT&T run time environment, e.g., kubernetes, docker, etc. See [Automation](#VendorGuidelinesforMicroservices-_Automation_1).

#### 8.2.1 Should not require a specific platform where the microService must run.

### 8.3 Be able to interface with AT&T run time platforms for log management. See [Highly Observable](#VendorGuidelinesforMicroservices-_Must_include_the).

### 8.4 Be able to interface with AT&T run time platforms for [configuration management](Configuration_Management_Process).

-   [Kubernetes configmaps](Kubernetes_Config_Maps)
-   Chef
-   Ansible

*Elaboration*: Chef cookbooks and Ansible playbooks can be automatically
converted to Kubernetes configmaps.

### 8.5 Be able to interface with AT&T run time platforms for [security](Security_Frameworks).

-   [Application Authorization
    Framework](https://wiki.onap.org/pages/viewpage.action?pageId=3247151)
    (AAF) for authentication and authorization and certificate
    management
-   Some database microServices may need to use the database security
    scheme, e.g., mariadb and mysql.
-   [Clair](https://github.com/coreos/clair) for image vulnerability

*Elaboration*: AAF allows applications to organize software
authorizations. A namespace, in AAF, is the ensemble of Roles,
Permissions, and Identities controllable within the domain assigned to a
member of the Organization's chain-of-command. AAF provides consistent
authentication, authorization, and security to various
[ONAP](https://www.onap.org/) components. AAF organizes software
authorizations so that applications, tools, and services can match the
access needed to perform job functions. AAF is designed to cover
Fine-Grained Authorization, meaning that the Authorizations provided can
use an Application's detailed authorizations,such as whether a user may
be on a particular page, or has access to a particular Pub-Sub
topiccontrolled within the App. This is a critical function for Cloud
environments, as Services need to be able to be installed and running in
a very short time and should not be encumbered with local configurations
of Users, Permissions, and Passwords. The sister framework [CADI (Code
Access Data Identity)](https://github.com/att/AAF) allows Java
Applications to utilize Identity Authentication methods as plugins.
Certificate Manager delivers X509 certificates in support of 2-way x509
TLS. 
<br></br>
*Elaboration*: Images are scanned by Clair automatically when they are
pushed to AT&Ts internal Nexus repository.

### 8.6 Run on any network cloud (public or private) over any network.

### 8.7 Should not create dependencies on static addresses or ports. See [Discoverable](#VendorGuidelinesforMicroservices-_Must_connect_consumers).

### 8.8 Should not require kernel access to the host system or in any way compromise the host system.

### 8.9 Should not dictate storage solutions. See [Encapsulation](#VendorGuidelinesforMicroservices-_Must_keep_persistent).

*Elaboration*: microServices must encapsulate their persistent data
mechanisms such that no other entity may directly access them. Entities
that require data from microServices must obtain that data from the
microService's public APIs. The rationale for the encapsulation of
microService persistent data storage mechanisms is to enable the
microService to alter or change it persistent storage mechanisms without
impacting other entities.

<a id="VendorGuidelinesforMicroservices-_Toc512851381"></a>

## 9. Lightweight Communications Protocols

microServices must follow a dumb pipe, smart endpoint approach for
communication protocols. The core requirement is that no business logic
be implemented within the protocol or broker and all domain logic remain
within the service endpoint implementations themselves. The protocol
must be an open standard or an industry leading open source technology.
HTTP is a common choice, but lightweight event/message brokers may be
acceptable.

### 9.1 Follow a dumb pipe, smart endpoint approach. (Fowler, 2014)

### 9.2 Use encrypted channels for sensitive information.

#### 9.2.1 Use HTTPS or SOAP. See API interface in [Encapsulation](#VendorGuidelinesforMicroservices-_Must_provide_an).

#### 9.2.2 Should use one-way WSDL with SOAP solutions.

#### 9.2.3 Should bind WSDL/SOAP with [DMAAP Message Router](https://github.com/att/dmaap-framework) or HTTP.

### 9.3 Should not use [Java RMI](https://en.wikipedia.org/wiki/Java_remote_method_invocation).

*Elaboration*: RMI is not well suited for microServices architectures that
utilize lightweight communication over HTTP.
[Jolokia](https://jolokia.org/) is a JMX-HTTP bridge giving an
alternative method of accessing JMX beans.

### 9.4 Should not include business or domain logic in the communications protocol.

<a id="VendorGuidelinesforMicroservices-_Discoverable"></a>

<a id="VendorGuidelinesforMicroservices-_Toc512851382"></a>

## 10. Discoverable

Since microServices are auto deployed and infrastructure agnostic, they
are required to be dynamically discoverable. Consumers must have the
ability to query a service registry to lookup available instances and
then route accordingly. This also requires the service to register
itself with the service registry when it becomes available.

### 10.1 Be dynamically discoverable. Must add available instances to a service registry for consumer lookup.

*Elaboration*: This section covers various methods of dynamic discovery.

### 10.2 Add images to AT&Ts internal image repository. See [Encapsulation](#VendorGuidelinesforMicroservices-_Must_use_the).

### 10.3 Be aligned with a MOTS application that owns the microService.

*Elaboration*: Mechanized Operations Tracking System (MOTS) provides a
centralized repository for general application data. All applications
deployed in the AT&T network must have an associated MOTS entry. This
will typically be done by the AT&T roadmap owner of the microService.

#### 10.3.1 Obtain approval from the MOTS ID's Application Contact, Prod Ops - MR Appl Contact, and DR Liaison to associate the microService to an existing MOTS ID.

#### 10.3.2 Should not align a microService with a MOTS application that consumes the microServices API.

### 10.4 Have an associated AOTS Asset to enable trouble management, change management, impact assessments, and availability tracking at the microService level.

*Elaboration*: AOTS is the AT&T One Ticketing System for trouble and
change management of applications. All applications requiring production
AT&T support must be defined in AOTS.

<a id="VendorGuidelinesforMicroservices-_Must_connect_consumers"></a>

### 10.5 Connect consumers using [Direct Messaging Engine (DME2)](https://github.com/att/DME) client library or other DME2 enabling options, such as [DMEIngress](DMEIngress), [DME Sidecar](DME_Sidecar) and [GRMEdge](https://github.com/att/GRM-Edge/wiki) inside the AT&T network unless network configuration prevents its use.

*Elaboration*: DME2 is the second version of the Direct Messaging Engine
available under the AT&T Frameworks and Tools (AFT) umbrella. DME2 will
efficiently transport JMS (Java Message Service) data using HTTP
protocols and without intermediate brokers. Additionally, DME2 can be
used instead of vendor HTTP stacks or in proxy mode. A key benefit of
DME2 is that it allows the dynamic routing of messages based upon data,
business partner or geographic affinity. It also has capabilities
supporting dynamic registration, load balancing and failover for service
endpoints. DME2 can be implemented and utilized by clients, servers, or
both, and it can process messages asynchronously over HTTP and
websockets. 
<br></br>
*Elaboration*: This requirement does not apply to publish/subscribe,
reliable messaging APIs and stateful CS \*BPM APIs. 
<br></br>
*Elaboration*: DMEIngress is a standalone microService designed to work
only in the kubernetes environment, that helps expose services to the
outside world, so that clients can call services without the need to use
DME2 libraries. DMEIngress can be started on a host with a static port
and can delegate HTTP requests to DME2 service providers on behalf of
the client request. DMEIngress provides the same functionality as DME2,
with the same logic of failover, loadbalancing, dynamic discovery, and
many more. 
<br></br>
*Elaboration*: DME SideCar is a lightweight container that can be added to
any Kubernetes pod and run alongside any containers in the pod. It is
built around an nginx image that can be configured by the client to
direct traffic. It does packet forwarding and load balancing based on
nginx's default configuration, and failover function is provided based
on tcp return codes and not http return codes. It is a level 4 proxy
without ssl termination. DME SideCar is intended as a simple lightweight
packet forwarding for services that are not JAVA based or choose to not
use DME2 to contact other services. These clients create services that
need to talk to other services using DME2 but chose/decided not to. They
can instead add DME SideCar to the pod of the service, and call DME
SideCar instead, and DME SideCar can forward the requests/responses. 
<br></br>
*Elaboration*: DME2 should be used over DMEIngress and DME Sidecar
whenever possible. DMEIngress should be used for northbound exposure.
DME SideCar can be used for southbound exposure and when client code
cannot be changed to use DME2. 
<br></br>
*Elaboration*: DME2 services publish their existence in the GRM registry.
GRM (Global Resource Manager) is used for tracking, registering, and
managing services. DME2 services can locate other DME2 services via
GRM. 
<br></br>
*Elaboration*: GRMEdge is a Kubernetes pod and service that listens to the
cluster's Kubernetes API server and creates a ServiceEndPoint cache from
it and posts and returns endpoints to and from GRM. Applications can
query GRMEdge for service endpoints by sending a HTTPS requests to the
application. DME2 internally relies on GRMEdge endpoint data and is used
when applications use DME2 to call other services. 
<br></br>
*Elaboration*: A DME2 endpoint in a Kubernetes cluster involves several
services.

-   Pods: Kubernetes pods are assigned an IP address when the pods
        come up but that IP address is not accessible outside the pod.
        The same IP address is used for every container in the pod.
-   Services: Kubernetes services act as a network proxy to all the
        pods and load balances incoming requests. The service IP address
        is not available outside the kubernetes cluster.
-   NodePort: A nodeport is assigned on creation of a kubernetes
        service. It is the same on all nodes within the configured
        range. Any minion node plus nodeport can be used to access the
        pods from outside the cluster. It also acts as a network proxy
        to all pods and load balances incoming requests.

DME2 can talk to nodeports or pods directly if communicating within the
cluster. DME2 can talk to a nodeport across clusters. DME2 can talk to a
nodeport from outside the cluster.  
*Example*: You can use DME2 Ingress as a gateway to external clients
accessing services within the cluster. 
![](attachments/806425095/806425097.png) 

<a id="VendorGuidelinesforMicroservices-_Toc512851383"></a>

# Other Information and References

<a id="VendorGuidelinesforMicroservices-_Toc512851384"></a>

## Definitions

**Domain**: a specified sphere, or collection, of activity or knowledge.
A business domain is the collection of all activities that are performed
within some boundary of the business.  
**Domain-Driven Design:** Analyzes the business activities from the
point of view of the domain, establishes a common "language" and
vocabulary, based on the domain, establishes a common understanding so
that the SMEs, Analysts, and Developers can all have a common
understanding, constructs a simplified model of the domain for use in
analysis and development, manages different perspectives of the
domain.  
**microService:** A software architectural style, in which applications
are composed from loosely coupled API services with automated and
independent lifecycles.  
**Agile**: An approach to development using iterative processes and
empirical feedback.  
**Container:** A framework that provides an execution environment for an
application component and isolates the component from other
components.  
**Docker:** An open-source container management system that provides the
ability to package and run an application in a container.  
**Kubernetes (k8s):** An open-source system for automating deployment,
scaling and management of containerized applications across a cluster of
hosts while integrating with a range of container management tools
including Docker.  
**API:** An interface to some software component that defines the
operations that can be requested, the properties or parameters that must
be supplied, and the results that can be obtained for each operation.  
**Representational State Transfer (REST):** A software architecture
style for distributed hypermedia systems like the World Wide Web.  
**RESTful API:** A type of API that defines domain data without the need
for additional messaging layers or session tracking.  
**RESTful Web Services:** Web Services that generally conform to the
REST architecture style in that they:

-   Are resource based; resources are described by a hierarchical URI
    structure
-   Have a uniform interface consisting of the HTTP verbs
-   Use the HTTP transport
-   Are stateless

  
**Continuous Deployment Platform (CDP)**: A robust run-time fabric for
delivering application software by providing industry-leading Open
Source-based capabilities in an "as a Service" model for applications to
use in the software delivery process, providing patterns and practices
for common application types through a series of industry-leading Open
Source-based SDK's and providing abstraction from infrastructure to
allow portability of applications across cloud and non-cloud
environments.  
**CRUD**: The four basic functions of persistent storage - create, read,
update, and delete.  
**semantic versioning**: A set of rules and requirements that dictate
how version numbers are assigned and incremented that convey meaning
about the underlying code and what has been modified from one version to
the next.  
**AT&T Security Policy and Requirements (ASPR)**: A set of integrated
information security documents for securing all AT&T owned and managed
systems, applications, information and networks. ASPR establishes the
minimum requirements for securing computing and networking
infrastructure and for classifying and protecting information at AT&T.  
**SOAP**: A protocol specification for exchanging structured information
in the implementation of web services in computer networks using XML for
its message format and application layer protocols such as HTTP or SMTP
for message negotiation and transmission.  
**AT&T microServices Catalog:** microService Catalog is a design time
registry for storing, cataloging, indexing, managing and governing
microServices and APIs. The Catalog helps you fully understand the state
and scope of your microServices portfolio by communicating and managing
the lifecycle of your services, and by identifying and highlighting the
dependencies between services and consumers.  
**AT&T microService Maturity Model**: A tool used to score an
implementation of a microservice to measure how well it adheres to the
guiding principles of microServices.  
**Northbound API (aka external APIs)**: An API that exposes functions to
other applications in the Untrusted Domain (external applications.)  
**API360**: Enables API Platform stakeholders with accurate and
real-time API insights by relying on a simple concept of discovering API
metadata information from development, deployment, test, and operation
repositories and correlating that information with metrics from test
execution and operations.  
**DMaaP Message Router**: A reliable, high-volume pub/sub messaging
service with a RESTful HTTP API that is delivered as a web service using
AJSC framework.  
**Application Authorization Framework (AAF)**: Allows applications to
organize software authorizations. A Namespace, in AAF, is the ensemble
of Roles, Permissions and Identities controllable within the domain
assigned to a member of the Organization's chain-of-command.  
**Mechid**: An application account used specifically for communication
between processes on two or more internal systems (internal mechid) or
between an internal AT&T system and the system of an external company
(external mechid).  
**Docker Repository**: An open source repository manager based on
Sonatype's Nexus with in-house developed custom plugins added to support
different packaging formats like docker images, python, rubygems, npms,
rpms. Integrated with AAF (Authentication and Authorization Framework)
to allow multi-tenant support and restrict access. Integrated with Clair
to scan the docker images for any vulnerabilities and malwares.  
**AJSC**: A Java Service Container designed to support the rapid
development of APIs, creating Docker images and deployment in the
Kubernetes cluster environment. The AJSC service provides key features
that can speed up solution delivery and the re-usability of exposed
business logic through Spring Bean Creation, RESTful services, JAX-RS,
Restlet as well as other business logic implementations.  
**ECO**: An easy-to-use, self-service automation process to generate a
new microService based on defined seeds/templates such as AJSC6.  
**CodeCloud**: AT&T's git repository based on Bitbucket Server (formerly
known as Atlassian Stash).  
**Prometheus**: An open-source systems monitoring and alerting
toolkit.  
**Elastic PaaS:** A standard logging framework that is a combination of
off the shelf open source programs specifically selected and combined to
provide a distributed, high speed end to end logging, search and
analytics solution. This framework is pre-installed and configured in
all Kubernetes clusters deployed within AT&T. It consists of logstash,
Beats, Elasticsearch and Kibana.  
**logstash**: An open source tool for managing events and logs.  
**Beats**: Open source data shippers that are installed as agents to
send different types of operational data to Elasticsearch.  
**Elasticsearch**: Responsible for storing all of the logs passed to it
by Fluentd for indexing and searching.  
**Kibana**: A tool for visualizing and analyzing the data stored in
Elasticsearch.  
**Liveness Probe**: Checks if the container in which it is configured is
still running. If the liveness probe fails, the kubelet kills the
container, which will be subjected to its restart policy.  
**Readiness Probe**: Determines if a container is ready to service
requests. If the readiness probe fails a container, the endpoints
controller ensures the container has its IP address removed from the
endpoints of all services. A readiness probe can be used to signal to
the endpoints controller that even though a container is running, it
should not receive any traffic from a proxy.  
**Chef**: A configuration management tool that uses a pure-Ruby,
domain-specific language (DSL) for writing system configuration
"recipes".  
**Ansible**: An open-source automation engine that automates software
provisioning, configuration management, and application deployment.  
**Direct Messaging Engine (DME2)**: A transport for JMS (Java Message
Service) data using HTTP protocols and without intermediate brokers.
Allows the dynamic routing of messages based upon data, business partner
or geographic affinity. It also has capabilities supporting dynamic
registration, load balancing and failover for service endpoints. DME2
can be implemented and utilized by clients, servers, or both, and it can
process messages asynchronously over HTTP and websockets.  
**DME2 Sidecar**: A simple lightweight packet forwarding service for
services that are not JAVA based or choose to not use DME2. They can add
DME SideCar to the pod of the service, and call DME SideCar which can
forward the requests/responses.  
**DMEIngress**: A standalone microservice designed to work only in the
kubernetes environment, that helps expose services to the outside world,
so that clients can call services without the need to use DME2
libraries. DMEIngress can be started on a host with a static port and
can delegate HTTP requests to DME2 service providers on behalf of the
client request. DMEIngress provides the same functionality as DME2, with
the same logic of failover, loadbalancing, dynamic discovery, and many
more.  
**SonarQube**: An open source quality management platform, dedicated to
continuously analyze and measure technical quality, from project
portfolio to method.  
**GRMEdge**: A Kubernetes pod and service that listens to the cluster's
Kubernetes API server and creates a ServiceEndPoint cache from it and
posts and returns endpoints to and from GRM. Applications can query
GRMEdge for service endpoints by sending a HTTPS requests to the
application. DME2 internally relies on GRMEdge endpoint data and is used
when applications use DME2 to call other services.  
**Kubernetes configmaps:** The ConfigMap API resource holds key-value
pairs of configuration data that can be consumed in pods or used to
store configuration data for system components such as controllers.  
**AT&T Data Inventory Policy:** Identify and classify AT&T's data-stores
in a cohesive and consistent way by collecting data entity and attribute
information from across the enterprise into one place, providing
visibility into technical meta-data from all data-stores, and
standardizing strategic tools for general use in support of data
investigation. The policy achieves these goals by ensuring data
discovery occurs through a process called 'Data Profiling' where by
inventory, analysis, and classification of production data assets is
collected and stored into a database. This data about data is housed in
an application called DATA360.  
**AT&T Metadata Enrichment Policy:** Identifies tasks that must be
completed to ensure the metadata of applications impacted by funded
projects are documented.  
**AT&T Data Movement Policy:** The filtering, transportation, and
transformation of data into, within, and out of AT&T. Typically, the
process involves moving data from a source (publisher) to one or more
target destinations (subscribers).  
**AT&T Test Automation Framework:** A complete solution for testing
microServices in an automated fashion across the CI/CD pipeline.

<a id="VendorGuidelinesforMicroservices-_Toc512851385"></a>

## References

Ford, N. (2015, April 2). *4 reasons why microservices resonate*.
Retrieved from O'Reilly Software Architecture:
<https://www.oreilly.com/ideas/4-reasons-why-microservices-resonate>  
Fowler, M. a. (2014, March 25). *Microservices*. Retrieved from
MartinFowler.com:
<https://martinfowler.com/articles/microservices.html#SmartEndpointsAndDumbPipes>

<a id="VendorGuidelinesforMicroservices-_Appendix_A_–"></a>

<a id="VendorGuidelinesforMicroservices-_Toc512851386"></a>

# Appendix A – microService Design Patterns

In addition to the core principles of creating microServices, there are
several different ways to expose, interface, and associate data with
microServices. Some of these patterns deviate from a "pure" definition
of a microService but are necessary to support the evolution from
existing applications and to support certain enterprise data needs that
are not obvious when looking at a single microService.

#### *1. Presentation Patterns*

a. Local Cache/DB

1.  -   UI/UX specific local datastore
    -   Fully encapsulated
    -   Presentation layer can have owned data

  
![](attachments/806425095/806425098.png)

b. Composite UI/UX

1.  -   No Database/Cache
    -   Combines capabilities from other services
    -   Provides new UI/UX focused API

  
![](attachments/806425095/806425099.png)

c. Anti-Pattern

-   Presentation service going directly to SoR database that it does
        not own

  
![](attachments/806425095/806425100.png)

#### *2. Integration Patterns*

a. Composite No Database

-   No database
-   Combines capabilities from other services
-   Provides new value-add API

  
![](attachments/806425095/806425101.png)

b. Transformation

-   Used solely as a facade to create a specific Interface need for
        a given client(s)

  
![](attachments/806425095/806425102.png)

c. Composite with Local Cache

-   Not a SoR
-   Combines Cache and/or other services
-   Provides new value-add API

  
![](attachments/806425095/806425103.png)

d. Anti-Pattern

-   Integration service going directly to a SoR database that it
        does not own

![](attachments/806425095/806425100.png)

<a id="VendorGuidelinesforMicroservices-_Integration_with_non-microServices"></a>

#### *3. Integration with non-microServices*

a. Application Wrapper via API

-   API Enables a system capability
-   Integrates with application layer

  
![](attachments/806425095/806425104.png)

b. Application Wrapper via Cache

-   API Enables a system capability
-   Data feeds from DB to Cache

  
![](attachments/806425095/806425105.png)

c. Transitional Hybrid <sup>2.</sup>
<sup>The Transitional Patterns offer a path towards migrating existing monoliths to a mS architecture.</sup>

-   Supports a legacy migration to mS architecture
-   Iteratively enables legacy system during migration

  
![](attachments/806425095/806425106.png)

d. Transitional Hybrid <sup>2.</sup>
<sup>The Transitional Patterns offer a path towards migrating existing monoliths to a mS architecture.</sup>

-   Supports a legacy migration to mS architecture
-   Iteratively enables legacy system during migration

  
![](attachments/806425095/806425107.png)

#### *4. System of Record (SoR)*

a. Independent Databases

-   Separate Database Instances
-   Fully encapsulated schemas
-   Single owner of data

  
![](attachments/806425095/806425108.png)

b. Independent Tables

-   Shared Database Instance
-   Fully encapsulated tables
-   Single owner of data

  
![](attachments/806425095/806425109.png)

c. Anti-Pattern

-   Multiple Microservices reading/writing to the same schema

  
![](attachments/806425095/806425110.png)

<a id="VendorGuidelinesforMicroservices-_Cache_Population"></a>

#### 5. *Cache Population*

a. API Driven

-   Loading cache data directly from incoming client request e.g.
        session, etc.

  
![](attachments/806425095/806425111.png)

b. Event Driven

-   SoR mS sends entity Create, Update, Delete events
-   Caching mS receives events and updates cache

  
![](attachments/806425095/806425112.png)

c. Read Through

-   Caching mS tries to get from cache first
-   When data is not in cache it calls owning service and updates
        cache

  
![](attachments/806425095/806425113.png)

d. Anti-Pattern

-   ETL process from SoR DB to Cache

  
![](attachments/806425095/806425114.png)

#### *6. Cross-Context Dependencies*

a. microService to microService Invocation

-   Get dependent data directly form owning mS API

  
![](attachments/806425095/806425115.png)

b. Local Caches for Dependent Data

-   Create local caches for cross domain dependencies
-   Load caches following cache population patterns

  
![](attachments/806425095/806425116.png)

#### *7. Batch*

a. Batch within same Functional Service Implementation

-   Functional API as well as batch processing implemented in same
        service
-   Configuration controls which instances handle batch vs.
        functional at runtime

  
![](attachments/806425095/806425117.png)

b. Separate Batch and Functional Service Implementations

-   Separate services implement the functional API and batch
        processing logic
-   Database is encapsulated by these services in this case
-   The functional and batch services must be owned by the same
        delivery team

  
![](attachments/806425095/806425118.png)

<a id="VendorGuidelinesforMicroservices-_Appendix_B_–"></a>

<a id="VendorGuidelinesforMicroservices-_Toc512851387"></a>

# Appendix B – AT&T microService Maturity Model

<table>
<tbody>
<tr class="odd">
<td><p><strong>Microservice Name:</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><div class="content-wrapper">
<p><img src="attachments/806425095/806425467.png" height="250" /></p>
</div></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Microservice Survey Self Assessment</strong></p></td>
<td><p>No Medal</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Microservices Questions</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Principle 1: SinglePrinciple 1: Single Capability Focused Capability Focused</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q1. Is the scope of the service's business or technical capability of the correct size or focus?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service provides a single operation</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service provides operations for many unrelated domain entities</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service only provides simple operations (like CRUD) for a single domain entity</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service provides simple operations and/or other capability focused operations for a single domain entity</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service provides simple operations and/or other capability focused operations for related domain entities</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Using Domain Driven Design principles, the service's capability is unique across the enterprise, not larger than a bounded context, and is not smaller than an aggregate root</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q2. What size team was needed to create and maintain the service (including dev/test/ops)?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>1 to 4 resources</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>5 to 9 resources</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>10 to 20 resources</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>&gt; 20 resources</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Principle 2: Independence</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q3. How is the service's source code managed?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The source code coexists in the same folder structure with other services and must be filtered out</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The source code is in an independent folder but shares a repository and must be branched/tagged with other services</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The source code is in an independent repo and allows independent branching, tagging, and releasing from other services</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q4. How is the service built?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service's build process is tied together with other services and they must all be built together</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The build process can be run independently as part of a larger build process that includes other services</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The build process can be run independently from other services at anytime</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q5. How is the service tested?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The test suite requires multiple services to execute</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service can be tested independently from other services but has some external dependencies</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service can be tested independently from other services (e.g. using simulators, test data)</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q6. How is the service deployed?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service requires the entire application to be deployed</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service can be deployed but requires some other services to be deployed together</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service can be deployed without deploying other services</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q7. How is the service isolated at runtime?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service is deployed along with other services and they share an operating system level executable process e.g. Multiple bounded contexts deployed within a JEE server</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service is independently deployed in a standalone operating system level executable process (can still require dependencies like databases, platform infrastructure, etc…)</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q8. How is the service configured?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service configuration is shared and configuration changes impacts other services</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service can be independently configured but some config properties impact other services</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service can be independently configured without impacting other services</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q9. How is the service scaled horizontally?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service does not scale horizontally</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service can be scaled but requires other services to scale as well</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service can be scaled independently from other services although it may be eventually be limited by dependencies (Database, Infrastructure, etc…)</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q10. How is the service upgraded?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service must be upgraded with other services</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service can be independently upgraded but only one version can run</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service is upgraded with support for only backward compatible changes via controlled incremental introduction</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service is upgraded with support for simultaneously versions and controlled incremental introduction</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Principle 3: Encapsulation</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q11. Does the service hide its implementation details?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Consumers must be aware of implementation details</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Consumers are not aware of implementation details or impacted by non-interface impacting changes within the service</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q12. Is access to the service's persistent data private to the service?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service doesn't have persistent data</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Other services can retrieve from or update the service's data store directly and bypass the API</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Retrieves and Updates to/from the service's data store (or schema) can only be made through its API</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Principle 4: Automation</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q13. What is the CI/CD maturity score for the service?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>&lt; Bronze</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Bronze (&gt; 65%)</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Silver (&gt; 80%)</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Gold (&gt; 95%)</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Platinum (100%)</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q14. Is the service configuration process automated (once a value change and targets have been specified it is propagated automatically)?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>The configuration process is not automated</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The configuration process is partially automated with &gt; 10% human steps</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The configuration process is highly automated with &lt; 10% human steps</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The configuration process is fully automated with no human steps other than gate approvals</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q15. Is the service horizontal scaling process automated?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service scaling is not automated</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The scaling process is partially automated with &gt; 10% human steps</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The scaling process is highly automated with &lt; 10% human steps</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The scaling process is fully automated with no human steps other than gate approvals</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The scaling process is fully autonomous with no human steps other than gate approvals with policies defined from performance test results.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q16. Is the service deployment/upgrade process automated?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The deployment/upgrade process has &gt;25% human steps</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The deployment/upgrade process is partially automated with between 10%-25% human steps</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The deployment/upgrade process is highly automated with &lt; 10% human steps</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The deployment/upgrade process is fully automated with no human steps other than gate approvals</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q17. Can the service be automatically rolled back to a different version of itself?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>No, the service cannot change to a different version of itself.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Yes, rollback of service can be performed from a repository of versioned container images (may not be completely automated).</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Yes, the automated rollback of the service requires a relatively small maintenance window with minimal down time.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Yes, the automated rollback of the service is performed by hot swap mechanism requiring no perceivable downtime (blue/green)</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q18. Is the service's monitoring error detection and alerting coverage automated?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Manual error detection (i.e. email, reports, etc…)</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Automated error detection for 10%-25% of problems</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Automated error detection for 26%-50% of problems</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Automated error detection for 51%-80% of problems</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Automated error detection for &gt;80% of problems</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q19. Is the service's monitoring corrective action response automated?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Monitoring solution has no automated corrective processes</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Monitoring solution has automated corrective processes or 10%-25% of problems</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Monitoring solution has automated corrective processes for 25%-50% of problems</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Monitoring solution has automated corrective processes for 51%-80% of problems</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Monitoring solution has automated corrective processes for &gt;80% of problems</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Principle 5: Consumer First</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q20. How do consumer's onboard and learn service/API details?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>No documentation is available</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Manual onboarding with API documentation is helpful but doesn't contain samples</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Manual onboarding with API documentation that contains needed info including sample requests/responses, but is not in a registry</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Manual onboarding with API documentation that contains needed info including sample requests/responses in a registry</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Fully automated Self-service onboarding portal with API documentation in a registry with all needed info including sample requests/responses</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Fully automated Self-service onboarding portal with API documentation in a registry with all needed info including sample requests/responses as well as &quot;Try it now&quot; feature where applicable</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q21. Are the service's APIs interfaces and payloads defined by programmatic metadata such that consumers can auto generate code (e.g. WSDL/XSD, Open API)?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Programmatic metadata is not used</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service's payloads are defined by programmatic metadata</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Both the service's interfaces and payloads are defined by programmatic metadata</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q22. Can the service's APIs be used across multiple consumers?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Separate API implementations are built for different consumers</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Multiple consumers reuse the same API implementation, but some manual configuration is required</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Multiple consumers reuse the same API implementation without any manual changes other than gate approvals</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q23. Do consumers experience outages by service upgrades/updates?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>All service updates require outages</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Some service updates require outages with maintenance windows (</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Service updates require no outages and consumers are not impacted</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q24. Is the services API version included in the URI?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Not applicable, the service is not REST style.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>No, I am not incorporating any versioning into my API.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Service exposes versioning through one of the following: URI path information, http header information, or service registry where clients can request specific version or use semantic versioning to resolve a compatible version.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>In addition to exposing API versions previously mentioned, the service publishes API metadata for each exposed endpoint, including return type, return code, and description.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q25. How do you know what version of source code is running at runtime?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>No consistent versioning is applied on either source code or runtime artifact.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The runtime exposes it version via logs that match the source code versioning</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The runtime exposes it version via API that match the source code versioning</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Principle 6: Highly Observable</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q26. Does the service use a standard well defined logging format?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Key tracking fields are not logged</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Key tracking fields are logged, but not using a standard format</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Uses a well-defined standard log format with key tracking fields in all messages</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Uses a well-defined standard log format with key tracking fields in all messages and uses a key tracking field in all messages including a transaction id to correlate messages across distributed services and/or systems.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q27. Are the service's logs aggregated to a log search solution?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>No log search solution is used</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Logs are shipped to a log search solution (e.g. splunk, elk)</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Logs are shipped to a log search solution (e.g. splunk, elk) and logs can be correlated across other services using key fields</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q28. Does the service capture performance metrics?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service does not gather performance metrics.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service has the ability to gather basic performance metrics and captures them in the logs.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service is instrumented with intelligent libraries or tools to gather performance data (ex: java agent style performance tool or jmx).</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>In addition to gathering metrics through instrumentation, the performance metrics are correlated to give insight into level of performance of individual business functions.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q29. Does the service have dashboarding and alerting that operate off of gathered performance metrics?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service does not gather performance metrics.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service has a dashboard that displays basic health and alerting.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>There is an automated system that sends out alerts when certain thresholds are crossed.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service supports exporting metrics that are technology or context dependent such as JVM metrics, C-shared library metrics, etc.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>In addition to exporting technology-specific metrics, the service has the ability to provide historical and near-real time metric data for troubleshooting and root cause analysis.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q30. Are the service metrics publish or scraped by a monitoring solution e.g. Prometheus?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>No metrics solution</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Metrics are published or scraped, but not aggregated across service instances</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Metrics are published or scraped and aggregated across services instances for an application</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Principle 7: Highly Resilient</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q31. Does the service gracefully handle failures without human intervention?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>No – my service cannot detect it is having errors</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>It requires operations teams to recover successfully from a failure</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Some failures can be handled automatically, but others require human attention at times</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service will automatically resume normal operations after issues with dependent systems are resolved (the service doesn't crash due to downstream issues)</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>In addition to recovery after problems with downstream services, if the current µService is experiencing internal issues, it has the ability to detect this and take remediate action?</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q32. What is the availability profile of the service?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>0 nines, i.ie, less than 1 nine</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>1 nine</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>2 nines</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>3 nines</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>4 nines</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>5 nines or greater</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q33. When calling downstream services, does the service support a Fail Fast Error Handling Scheme?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Not applicable – no downstream dependencies</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>No, does not support</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service incorporates fail fast safe guards (ex. Circuit Breaker) to avoid repetitive erroring calls to another service.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service has the intelligence to discover if the downstream service is unhealthy or not responding before calling it, and apply a fail fast mechanism at that time.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q34. Does this service have Persistent State and require a mission critical level of availability?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Not Applicable – this service does not have persistent state.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Not applicable – this service does not require a mission critical level of persistent state.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service does have mission critical persistent state requirements, but no highly-available data replication is in place.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>To achieve redundancy for mission critical persistent state, the service incorporates simple database replication in a geo-diverse active-standby format.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>To achieve redundancy for mission critical persistent state, the service incorporates a geo-diverse active-active replicated or distributed database (sharded, etc).</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q35. Is Failover Chaos/Disruptive Testing (Unhappy Path) incorporated into the testing strategy of your service?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>No failover testing is done.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Failover testing is conducted to determine if the service's functional continuity is preserved.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Failure testing (ex. network latency, service failures, bad return codes, invalid input, etc.) is conducted as part of the automated CI/CD pipeline from development to production.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Random failures are injected into the pre-production and production environment, on a continuous basis, to determine the ability of the microservice to withstand such events.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q36. Does the service have Layer-7 check API?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service does not implement a health check.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Service implements a ping based health check.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Service implements a health check that verifies inner workings of microservice.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Service implements health check that, where feasible, also verifies downstream dependencies of microservice are up.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q37. Does the service have the capability of issuing synthetic transactions?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>No, this capability is not present.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service has the capability to issue at least one type of read-only function without adversely affecting itself.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service can issue synthetic transactions which are read-only as well as some writes if applicable.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service can issue synthetic transactions which are read/write (if applicable) against all of its exposed endpoints without adversely affecting itself.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service documents a list of synthetic transactions which are read/write (if applicable) that exercise all of its business logic.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q38. Is performance testing done on the service?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>No, it does not have this capability.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service uses a performance tool with automated test scripts.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service has a comprehensive set of performance and load scenarios which are published on a frequent basis.</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>In addition to having a comprehensive set of performance and load scenarios which are published on a frequent basis., the microservice has a set of profiling tools used to capture its internal metrics during these tests.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q39. Is scalability testing done on the service?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>No, it does not have this capability.</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The ability of the microservice to scale up and down is tested before each release (this procedure is documented).</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Scalability testing assesses service's ability to scale based on a preset baseline (CPU usage, memory footprint, throughput, response times etc.).</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The microservice scales using the scaling factor that has been derived from performance testing (this can be demonstrated).</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Principle 8: Infrastructure Agnostic</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Q40. Is the service able to run on different underlying physical or virtual infrastructure platforms?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service implementation uses platform-specific code to run, thus requiring recoding to port to different infrastructures</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service implementation requires recompilation to run on different infrastructure</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service implementation is portable, but different package formats must be built for different infrastructures (deb, rpm)</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>The service uses a proprietary portable package format and can easily be moved to different infrastructures without change (e.g. SWM, JVM)</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>The service uses an open portable package format and can easily be moved to different infrastructures without change (e.g. aligned with Open Container Initiative - OCI/Docker)</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Principle 9: Lightweight communications protocols</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q41. What communications protocol is used by the service?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Language dependent protocol i.e. RMI used</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>ESB with significant smarts in the communication mechanism itself</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>TCP/UDP language-independent open standards-based protocols</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>HTTP(s) and/or Lightweight MOM</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Principle 10: Discoverable</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Q42. Does the service use a service discovery solution with autonomous route optimization and failover for API endpoints?</strong></p></td>
<td><p><strong></strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>No service discovery solution is used</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Manual registration of services with the ability for consumers to programatically discover endpoints</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Fully automatic registration of services with the ability for consumers to programatically discover endpoints</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<a id="VendorGuidelinesforMicroservices-_Appendix_C_-_1"></a>

<a id="VendorGuidelinesforMicroservices-_Toc512851388"></a>

# Appendix C – microService (mS) FQDN Job Aid for mS name and TAM Classifications

Identify the domain/sub-domain for your microService using the One AT&T
Framework (TAM classifications).

-   The taxonomy framework used to categorize microServices is the One
    AT&T Framework. The TAM classification descriptions are presented in
    the[<span class="underline">TAM Functional
    Hierarchy</span>](#VendorGuidelinesforMicroservices-_TAM_Functional_Hierarchy).
-   Review each of the TAM classifications to determine which fully
    qualified TAM classification would be the best fit for your
    microService. A TAM classification is fully qualified when it
    includes all the classifications in the hierarchical sequence above
    a given terminal leaf node.
-   If you cannot find a TAM classification for your application,
    contact an AT&T microService Architect.
-   TAM category abbreviations should be used when building the
    microService FQDN since the TAM classification names can be long.
    See the [<span class="underline">TAM Functional
    Hierarchy</span>](#VendorGuidelinesforMicroservices-_TAM_Functional_Hierarchy)
    reference for TAM classification abbreviations.
-   Example:

![](attachments/806425095/806425119.png)

There is an optional qualifier that can be used when composing your
microService FQDN. microService FQDNs may, if necessary, be explicitly
associated with a domain-discriminator, that in combination with the
domain/sub-domain classification, uniquely defines the bounded context
for a microservice. The specification to use in such cases is:

1.  microService FQDN:==com.att.&lt;ns&gt;.1-n .&lt;
    domain-discriminator &gt;.&lt;Name&gt;
2.  Examples

-   com.att.salesmarketing.soma.prop.enterprisediscount.ProductDiscountDetails
-   com.att.salesmarketing.cafu.fuma.enterpriseopportunity.SalesOpportunity

Identify the name of your microService.

-   Use an adjective-noun that is unique to the application that owns
    the business context, e.g., EnterpriseOrder.
-   Check the [<span class="underline">microServices
    Catalog</span>](#VendorGuidelinesforMicroservices-Automation-Catalog)
    for a FQDN name collision. If your proposed microService name has
    already been used, you will need to compose another name.

<a id="VendorGuidelinesforMicroservices-_TAM_Functional_Hierarchy"></a>

### TAM Functional Hierarchy

  
eService

-   eService (eservice) (20.01)  
    -   eService Infrastructure (eservice.esin) (20.01.01)  
        -   eS Administration (eservice.esin.esad) (20.01.01.01)
        -   eS Middleware/Services (eservice.esin.esmi) (20.01.01.02)
        -   eS Metrics (eservice.esin.esme) (20.01.01.03)
        -   eS Content Delivery (eservice.esin.esco) (20.01.01.04)
        -   eS Web Content Management (eservice.esin.eswe) (20.01.01.05)
        -   eS Customer Notification (eservice.esin.esct) (20.01.01.06)
        -   eS Customer Portal (eservice.esin.escm) (20.01.01.07)
    -   eService Access Control (eservice.esae) (20.01.02)  
        -   eS Authentication (eservice.esae.esau) (20.01.02.01)
        -   eS Authorization (eservice.esae.esat) (20.01.02.02)
        -   eS Registration (eservice.esae.esre) (20.01.02.03)
    -   eService Product / Service Use (eservice.espu) (20.01.03)  
        -   eS ISP Portal (eservice.espu.esis) (20.01.03.01)
        -   eS Product Account Management (eservice.espu.espr)
            (20.01.03.02)
        -   eS Product Use (eservice.espu.espd) (20.01.03.03)
        -   eS Product Customer Care (eservice.espu.espo) (20.01.03.04)
    -   eService Customer Services (eservice.escs) (20.01.04)  
        -   eS Search (eservice.escs.esse) (20.01.04.01)
        -   eS Marketing (eservice.escs.esma) (20.01.04.02)
        -   eS Sales/Ordering (eservice.escs.essa) (20.01.04.03)
        -   eS Account Management (eservice.escs.esac) (20.01.04.04)
        -   eS Customer Care (eservice.escs.escu) (20.01.04.05)
    -   eService Gateway (eservice.esga) (20.01.05)  
        -   eS Service Request Processing (eservice.esga.essr)
            (20.01.05.01)
        -   eBonding (eservice.esga.ebon) (20.01.05.02)
    -   eService Social Web (eservice.esso) (20.01.06)
    -   eService Mobile Web (eservice.esmo) (20.01.07)

Customer & Network Care

-   Customer & Network Care (custnetcare) (20.02)  
    -   Contact Channel Management (custnetcare.coch) (20.02.01)  
        -   Customer/Internal Collaboration/Chat (custnetcare.coch.cuco)
            (20.02.01.01)
        -   Voice Channel Contact (custnetcare.coch.voch) (20.02.01.02)
        -   Off-Line Contact Channel Management (custnetcare.coch.ofco)
            (20.02.01.03)
        -   Channel Infrastructure (custnetcare.coch.chin) (20.02.01.04)
    -   Role-Based Portal (custnetcare.roba) (20.02.02)  
        -   Operations Portal (custnetcare.roba.oppo) (20.02.02.04)
        -   Center Efficiency Tools (custnetcare.roba.ceef)
            (20.02.02.07)
    -   Center Administration (custnetcare.cead) (20.02.03)  
        -   Center Productivity Management (custnetcare.cead.cepr)
            (20.02.03.01)  
            -   Center Activity Management (custnetcare.cead.cepr.ceac)
                (20.02.03.01.01)
            -   Center Time Management (custnetcare.cead.cepr.ceti)
                (20.02.03.01.02)
            -   Center Budget Management (custnetcare.cead.cepr.cebu)
                (20.02.03.01.03)
            -   Center Quality Management (custnetcare.cead.cepr.cequ)
                (20.02.03.01.04)
        -   Center Compliance & Training (custnetcare.cead.ceco)
            (20.02.03.02)
        -   Center Force & Work Queue Management (custnetcare.cead.cefo)
            (20.02.03.03)

Knowledge Management

-   Knowledge Management (knowmgmt) (20.03)  
    -   Content/Document Management (knowmgmt.coma) (20.03.01)  
        -   C/DM Authoring and Repository Management
            (knowmgmt.coma.coau) (20.03.01.01)
        -   C/DM Search & Content Representation (knowmgmt.coma.copr)
            (20.03.01.02)
        -   C/DM Presentation & Portal/Device Integration
            (knowmgmt.coma.cope) (20.03.01.03)
        -   Transactional Document Production (knowmgmt.coma.trdopo)
            (20.03.01.05)  
            -   Transactional Document Formatter
                (knowmgmt.coma.trdopo.trdofo) (20.03.01.05.01)
            -   Transactional Document Generator
                (knowmgmt.coma.trdopo.trdoge) (20.03.01.05.02)
            -   Document Delivery (knowmgmt.coma.trdopo.dode)
                (20.03.01.05.03)
            -   Document Archiving (knowmgmt.coma.trdopo.doar)
                (20.03.01.05.04)
    -   Business Intelligence (BI) (knowmgmt.buin) (20.03.02)  
        -   BI Delivery Mechanism (knowmgmt.buin.bide) (20.03.02.01)
        -   BI Reporting (knowmgmt.buin.bire) (20.03.02.02)
        -   BI Performance Management (knowmgmt.buin.bipe) (20.03.02.03)
        -   BI Supporting Applications (knowmgmt.buin.bisu)
            (20.03.02.04)
        -   BI Analytics (knowmgmt.buin.bian) (20.03.02.05)
        -   BI Data Management (knowmgmt.buin.bida) (20.03.02.06)
    -   Data Management (knowmgmt.dama) (20.03.03)  
        -   DM Data Storage & Archival (knowmgmt.dama.dmds)
            (20.03.03.01)
        -   DM Access & Transformation (knowmgmt.dama.dmat)
            (20.03.03.02)
        -   DM Data Presentation & Distribution (knowmgmt.dama.dmdp)
            (20.03.03.03)
        -   DM Data Integration & Context (knowmgmt.dama.dmdi)
            (20.03.03.04)
        -   SOA Management Tools (knowmgmt.dama.somato) (20.03.03.05)
            -   SOA Dashboard (knowmgmt.dama.somato.soda)
                (20.03.03.05.01)
                -   Client Use and Adoption
                    (knowmgmt.dama.somato.soda.clus) (20.03.03.05.01.01)
                -   Service Implementation
                    (knowmgmt.dama.somato.soda.seim) (20.03.03.05.01.02)
                -   Service Reuse and Benefits
                    (knowmgmt.dama.somato.soda.serebe)
                    (20.03.03.05.01.03)
                -   Service Use By Client
                    (knowmgmt.dama.somato.soda.seuc) (20.03.03.05.01.04)
                -   Service Interactions, Dependencies, Performance
                    (knowmgmt.dama.somato.soda.seus) (20.03.03.05.01.05)
            -   SOA Repository (knowmgmt.dama.somato.sore)
                (20.03.03.05.02)
                -   Create / Manage / Depreciate Services
                    (knowmgmt.dama.somato.sore.crma) (20.03.03.05.02.01)
                -   Service Operations and Parameters
                    (knowmgmt.dama.somato.sore.seop) (20.03.03.05.02.02)
                -   Linkages to Other Artifacts
                    (knowmgmt.dama.somato.sore.liot) (20.03.03.05.02.03)
                -   Service Plans, History, Metrics
                    (knowmgmt.dama.somato.sore.sepl) (20.03.03.05.02.04)
            -   SOA Activity Logging (knowmgmt.dama.somato.soac)
                (20.03.03.05.03)
                -   SOA Logging Standards & Requirements
                    (knowmgmt.dama.somato.soac.solo) (20.03.03.05.03.01)
                -   SOA Bulk Logging (knowmgmt.dama.somato.soac.sobu)
                    (20.03.03.05.03.02)
                -   SOA Transaction Logging
                    (knowmgmt.dama.somato.soac.sotr) (20.03.03.05.03.03)
            -   SOA Standards & Governance (knowmgmt.dama.somato.sostgo)
                (20.03.03.05.04)
                -   SOA Design COE (knowmgmt.dama.somato.sostgo.sodeco)
                    (20.03.03.05.04.01)
                -   SOA Technical COE (knowmgmt.dama.somato.sostgo.sota)
                    (20.03.03.05.04.02)
                -   SOA Standards & Best Practices
                    (knowmgmt.dama.somato.sostgo.sostbe)
                    (20.03.03.05.04.03)
    -   Intellectual Property Management (knowmgmt.inpr) (20.03.04)  
        -   IP Licensing and Sales (knowmgmt.inpr.ipli) (20.03.04.01)
        -   Patent Development (knowmgmt.inpr.pade) (20.03.04.02)
        -   IP Finance (knowmgmt.inpr.ipfi) (20.03.04.03)
        -   Patent Law (knowmgmt.inpr.pala) (20.03.04.04)
        -   Innovation (knowmgmt.inpr.inno) (20.03.04.05)
        -   Trademark Law (knowmgmt.inpr.trla) (20.03.04.06)

Sales & Marketing

-   Sales & Marketing (salesmarketing) (20.04)  
    -   Solution Management (salesmarketing.soma) (20.04.01)  
        -   Solution Design (salesmarketing.soma.sode) (20.04.01.01)
        -   Price (salesmarketing.soma.pric) (20.04.01.02)
        -   Propose (salesmarketing.soma.proo) (20.04.01.03)
        -   Price Optimization (salesmarketing.soma.prop) (20.04.01.04)
        -   Offer Management (salesmarketing.soma.ofma) (20.04.01.05)
        -   Sales Negotiation (salesmarketing.soma.sane) (20.04.01.06)
    -   Contract Management (salesmarketing.comg) (20.04.02)  
        -   Contract Generation (salesmarketing.comg.coge) (20.04.02.01)
        -   Contract Implementation (salesmarketing.comg.coim)
            (20.04.02.02)
        -   Contract Tracking & Storage (salesmarketing.comg.cotr)
            (20.04.02.03)
    -   Compensation & Results (salesmarketing.core) (20.04.03)  
        -   Sales Compensation (salesmarketing.core.saco) (20.04.03.01)
        -   Compensation Results Reporting (salesmarketing.core.cors)
            (20.04.03.02)
    -   Sales Account Management (salesmarketing.saacma) (20.04.04)  
        -   Customer/Prospect Data Acquisition
            (salesmarketing.saacma.cuda) (20.04.04.02)
        -   Sales Account Assignment (salesmarketing.saacma.saacas)
            (20.04.04.03)
        -   Sales Account Planning (salesmarketing.saacma.saacpl)
            (20.04.04.04)
    -   Campaign & Funnel Mgmt (salesmarketing.cafu) (20.04.05)  
        -   Campaign Management (salesmarketing.cafu.cama)
            (20.04.05.01)  
            -   Campaign Analytics (salesmarketing.cafu.cama.caan)
                (20.04.05.01.01)
            -   Campaign Design (salesmarketing.cafu.cama.cade)
                (20.04.05.01.02)
            -   Lead Generation & Management
                (salesmarketing.cafu.cama.lege) (20.04.05.01.03)
            -   Campaign Execution & Refinement
                (salesmarketing.cafu.cama.caex) (20.04.05.01.04)
            -   Campaign Performance Tracking
                (salesmarketing.cafu.cama.cape) (20.04.05.01.05)
        -   Funnel/Workflow Management (salesmarketing.cafu.fuma)
            (20.04.05.02)
    -   Sales Portals (salesmarketing.sapo) (20.04.06)  
        -   Indirect Sales Portals (salesmarketing.sapo.insa)
            (20.04.06.01)
        -   Internal Sales Portals (salesmarketing.sapo.insl)
            (20.04.06.02)
    -   Sales Aids (salesmarketing.saai) (20.04.07)  
        -   Sales Job Aids (salesmarketing.saai.sajo) (20.04.07.01)
        -   Sales Product Support (salesmarketing.saai.sapr)
            (20.04.07.02)
    -   Sales & Marketing Reporting (salesmarketing.sama) (20.04.08)

Order Lifecycle Management

-   Order Lifecycle Management (orderlifecyclemgmt) (20.05)  
    -   Order Creation (orderlifecyclemgmt.orcr) (20.05.01)  
        -   Customer and Product Data Collection
            (orderlifecyclemgmt.orcr.cupr) (20.05.01.02)
        -   Order Validation (orderlifecyclemgmt.orcr.orva)
            (20.05.01.03)
        -   Order Publication (orderlifecyclemgmt.orcr.orpu)
            (20.05.01.04)
    -   Service Availability (orderlifecyclemgmt.seav) (20.05.02)  
        -   Service Availability Validation
            (orderlifecyclemgmt.seav.seavva) (20.05.02.01)
        -   Service Termination Points Determination
            (orderlifecyclemgmt.seav.setepo) (20.05.02.02)
        -   Determine Access Provider (orderlifecyclemgmt.seav.deac)
            (20.05.02.03)
        -   Determine Delivery Interval (orderlifecyclemgmt.seav.dede)
            (20.05.02.04)
    -   Order Management (orderlifecyclemgmt.orma) (20.05.03)  
        -   Tasks & Workflow Determination
            (orderlifecyclemgmt.orma.tawo) (20.05.03.01)
        -   Order Tracking (orderlifecyclemgmt.orma.ortr) (20.05.03.02)
        -   Order Orchestration (orderlifecyclemgmt.orma.oror)
            (20.05.03.03)
        -   Fallout Management (orderlifecyclemgmt.orma.fama)
            (20.05.03.04)  
            -   Fallout Auto Correction
                (orderlifecyclemgmt.orma.fama.faau) (20.05.03.04.01)
            -   Fallout Manual Correction Queue Handling
                (orderlifecyclemgmt.orma.fama.famc) (20.05.03.04.02)
            -   Fallout Reporting (orderlifecyclemgmt.orma.fama.fare)
                (20.05.03.04.03)
            -   Fallout Rules Engine (orderlifecyclemgmt.orma.fama.faru)
                (20.05.03.04.04)
            -   Fallout Management Interface Bus
                (orderlifecyclemgmt.orma.fama.fami) (20.05.03.04.05)
            -   Fallout Correction Assistance
                (orderlifecyclemgmt.orma.fama.face) (20.05.03.04.06)
            -   Fallout Technician Dashboard
                (orderlifecyclemgmt.orma.fama.fate) (20.05.03.04.07)
            -   Fallout Notification (orderlifecyclemgmt.orma.fama.fano)
                (20.05.03.04.08)
            -   Fallout Orchestration
                (orderlifecyclemgmt.orma.fama.faor) (20.05.03.04.09)
        -   Work Assignment & Routing (orderlifecyclemgmt.orma.woas)
            (20.05.03.05)
        -   Work List Management (orderlifecyclemgmt.orma.woli)
            (20.05.03.06)

Provisioning & Configuration

-   Provisioning & Configuration (provisionconf) (20.06)  
    -   Provisioning Design (provisionconf.prds) (20.06.01)  
        -   Logical Design (Layer 2-4) (provisionconf.prds.lode)
            (20.06.01.01)
        -   Physical Design (Layer 1) (provisionconf.prds.phde)
            (20.06.01.02)
    -   Service & Network Activation (provisionconf.sene) (20.06.02)  
        -   Logical Activation (Layer 2-4) (provisionconf.sene.loac)
            (20.06.02.01)
        -   Physical Activation (Layer 1) (provisionconf.sene.phac)
            (20.06.02.02)
    -   Provisioning & Configuration Orchestration (provisionconf.prcn)
        (20.06.03)
    -   Dynamic Configuration (provisionconf.dyco) (20.06.04)

Plan & Build

-   Plan & Build (planbuild) (20.07)  
    -   Network & Capacity Planning (planbuild.neca) (20.07.01)  
        -   Capacity Management (planbuild.neca.camn) (20.07.01.01)
        -   L0-3 Planning (planbuild.neca.l0pl) (20.07.01.02)
        -   L4-7 Planning (planbuild.neca.l4pl) (20.07.01.03)
        -   Mobility Planning (planbuild.neca.mopl) (20.07.01.04)
        -   Access Planning (planbuild.neca.acpl) (20.07.01.05)
        -   Planning Handoff (planbuild.neca.plha) (20.07.01.06)
    -   Asset & Material Management (planbuild.asmt) (20.07.02)
    -   Engineering & Project Management (planbuild.enpr) (20.07.03)  
        -   NP&E/C&E Project Management (planbuild.enpr.nppr)
            (20.07.03.01)
        -   Space & Power Management (planbuild.enpr.sppo) (20.07.03.02)
        -   C&E Engineering (planbuild.enpr.ceen) (20.07.03.03)
        -   NP&E Engineering (planbuild.enpr.npen) (20.07.03.04)
        -   Inventory Creation (planbuild.enpr.incr) (20.07.03.05)

Usage Management

-   Usage Management (usagemgmt) (20.08)  
    -   Usage Event Processing (usagemgmt.usevpr) (20.08.01)
    -   Usage Event Error Management (usagemgmt.usev) (20.08.02)

Billing

-   Billing (billing) (20.09)  
    -   Billing Account Management (billing.biac) (20.09.01)  
        -   Billing Account Hierarchy Management (billing.biac.biah)
            (20.09.01.01)
        -   Billing Account Detail Data Management (billing.biac.biao)
            (20.09.01.02)
    -   Bill Calculation (billing.bica) (20.09.02)  
        -   Customer Bill Charge Calculation (billing.bica.cubi)
            (20.09.02.01)
        -   Discounts Calculation (billing.bica.dica) (20.09.02.02)
        -   Tax Calculation (billing.bica.taca) (20.09.02.03)
        -   Commitment Tracking (billing.bica.cotk) (20.09.02.04)
        -   Manage Bill Cycle Run (billing.bica.mabi) (20.09.02.05)
        -   Invoice Generation (billing.bica.inge) (20.09.02.06)
    -   Rating and Balance Management (billing.raba) (20.09.03)  
        -   Rating (billing.raba.rati) (20.09.03.01)
        -   Balance Management (billing.raba.bama) (20.09.03.02)
    -   Bill Format / Render (billing.bifo) (20.09.04)  
        -   Bill Format (billing.bifo.bifr) (20.09.04.01)
        -   Bill Media (billing.bifo.bime) (20.09.04.02)
    -   Billing Event Management (billing.biev) (20.09.05)  
        -   Billing Event Processing (billing.biev.biee) (20.09.05.01)
        -   Billing Event Error Management (billing.biev.biem)
            (20.09.05.02)

Customer Finance

-   Customer Finance (custfinance) (20.10)  
    -   Receivables Management (custfinance.rema) (20.10.01)  
        -   A/R Management (custfinance.rema.arma) (20.10.01.01)
        -   Journalization (custfinance.rema.jour) (20.10.01.02)
        -   Financial Reporting (custfinance.rema.fire) (20.10.01.03)
        -   Payment Management (custfinance.rema.pama) (20.10.01.04)  
            -   Payment Interface Management
                (custfinance.rema.pama.pain) (20.10.01.04.01)
            -   Payment Validation & Authorization
                (custfinance.rema.pama.pava) (20.10.01.04.02)
            -   Payment Settlement (custfinance.rema.pama.pase)
                (20.10.01.04.03)
    -   Billing Inquiry, Dispute & Adjustment Management
        (custfinance.biin) (20.10.02)  
        -   Bill Inquiry (custfinance.biin.biiq) (20.10.02.01)
        -   Dispute Management (custfinance.biin.dimn) (20.10.02.02)
        -   Adjustments (custfinance.biin.adju) (20.10.02.03)
    -   Collection Management (custfinance.comn) (20.10.03)  
        -   Collection Policy Definition and Configuration
            (custfinance.comn.copo) (20.10.03.01)
        -   Collection Policy Execution and Monitoring
            (custfinance.comn.copl) (20.10.03.02)
        -   Collection Settlement (custfinance.comn.cose) (20.10.03.03)

Dispatch & Change Management

-   Dispatch & Change Management (dispatchchangemgmt) (20.11)  
    -   Change Management (dispatchchangemgmt.chma) (20.11.01)  
        -   Change Reception (dispatchchangemgmt.chma.chre)
            (20.11.01.01)
        -   Change Lifecycle Management (dispatchchangemgmt.chma.chli)
            (20.11.01.02)
        -   Change Verification & Closure (dispatchchangemgmt.chma.chve)
            (20.11.01.03)
        -   Change Reporting (dispatchchangemgmt.chma.chrp)
            (20.11.01.04)
    -   Dispatch Management (dispatchchangemgmt.dimg) (20.11.02)  
        -   Workforce Schedule Management (dispatchchangemgmt.dimg.wosc)
            (20.11.02.01)
        -   Work Order Analysis (dispatchchangemgmt.dimg.woor)
            (20.11.02.02)
        -   Work Order Assignment & Dispatch
            (dispatchchangemgmt.dimg.wooras) (20.11.02.03)
        -   Work Order Tracking & Management
            (dispatchchangemgmt.dimg.woortr) (20.11.02.04)
        -   Workforce Management Reporting
            (dispatchchangemgmt.dimg.woma) (20.11.02.05)
        -   Workforce Configuration and Setup
            (dispatchchangemgmt.dimg.woco) (20.11.02.06)

Trouble Management

-   Trouble Management (troublemgmt) (20.12)  
    -   Problem Management (troublemgmt.prma) (20.12.01)  
        -   Customer Problem Management (troublemgmt.prma.cupm)
            (20.12.01.01)  
            -   Customer Problem Qualification & Reception
                (troublemgmt.prma.cupm.cupq) (20.12.01.01.01)
            -   Customer Problem Lifecycle Management
                (troublemgmt.prma.cupm.cupl) (20.12.01.01.02)
            -   Customer Problem Diagnostics
                (troublemgmt.prma.cupm.cupd) (20.12.01.01.03)
            -   Customer Problem Resolution (troublemgmt.prma.cupm.cups)
                (20.12.01.01.04)
            -   Customer Problem Verification & Closure
                (troublemgmt.prma.cupm.cupv) (20.12.01.01.05)
            -   Customer Problem Reporting (troublemgmt.prma.cupm.cupe)
                (20.12.01.01.06)
        -   Service Problem Management (troublemgmt.prma.seprma)
            (20.12.01.02)  
            -   Service Problem Reception
                (troublemgmt.prma.seprma.seprre) (20.12.01.02.01)
            -   Service Problem Monitoring
                (troublemgmt.prma.seprma.seprmo) (20.12.01.02.02)
            -   Service Problem Analysis
                (troublemgmt.prma.seprma.sepran) (20.12.01.02.03)
            -   Service Problem Correction & Resolution
                (troublemgmt.prma.seprma.seprco) (20.12.01.02.04)
            -   Service Problem Tracking & Management
                (troublemgmt.prma.seprma.seprtr) (20.12.01.02.05)
            -   Service Problem Reporting
                (troublemgmt.prma.seprma.seprrep) (20.12.01.02.06)
        -   Resource Problem Management (troublemgmt.prma.reprma)
            (20.12.01.03)  
            -   Resource Problem Reception
                (troublemgmt.prma.reprma.reprre) (20.12.01.03.01)
            -   Resource Problem Monitoring
                (troublemgmt.prma.reprma.reprmo) (20.12.01.03.02)
            -   Resource Problem Analysis
                (troublemgmt.prma.reprma.repran) (20.12.01.03.03)
            -   Resource Problem Correction & Resolution
                (troublemgmt.prma.reprma.reprco) (20.12.01.03.04)
            -   Resource Problem Tracking & Management
                (troublemgmt.prma.reprma.rptr) (20.12.01.03.05)
            -   Resource Problem Reporting
                (troublemgmt.prma.reprma.reprrep) (20.12.01.03.06)
    -   Incident Reporting (troublemgmt.inre) (20.12.02)

Test Management

-   Test Management (testmgmt) (20.13)  
    -   Service Test Management (testmgmt.setema) (20.13.01)  
        -   Service Test Strategy and Policy Management
            (testmgmt.setema.setest) (20.13.01.01)
        -   Service Test Lifecycle Management (testmgmt.setema.seteli)
            (20.13.01.02)
        -   Service Test Command and Control (testmgmt.setema.seteco)
            (20.13.01.03)
        -   Service Test Services (testmgmt.setema.setese) (20.13.01.04)
    -   Resource Test Management (testmgmt.retema) (20.13.02)  
        -   Resource Test Lifecycle Management (testmgmt.retema.reteli)
            (20.13.02.01)
        -   Resource Test Command and Control (testmgmt.retema.reteco)
            (20.13.02.02)
        -   Resource Test Services (testmgmt.retema.retese)
            (20.13.02.03)
        -   Resource Test Strategy and Policy Management
            (testmgmt.retema.retest) (20.13.02.04)

Service & Network Health

-   Service & Network Health (networkhealth) (20.14)  
    -   Performance & Quality Management (networkhealth.pequ)
        (20.14.02)  
        -   Service Quality Management (networkhealth.pequ.sequma)
            (20.14.02.01)  
            -   Service Quality Model Establishment
                (networkhealth.pequ.sequma.sequmo) (20.14.02.01.01)
            -   Service Quality Collection
                (networkhealth.pequ.sequma.sequco) (20.14.02.01.02)
            -   Service Quality Analysis
                (networkhealth.pequ.sequma.sequan) (20.14.02.01.03)
            -   Service Quality Reporting
                (networkhealth.pequ.sequma.sequre) (20.14.02.01.04)
        -   Service Performance Management (networkhealth.pequ.sepe)
            (20.14.02.02)  
            -   Service Performance Monitoring
                (networkhealth.pequ.sepe.sepemo) (20.14.02.02.01)
            -   Service Performance Analysis
                (networkhealth.pequ.sepe.sepean) (20.14.02.02.02)
            -   Service Performance Reporting
                (networkhealth.pequ.sepe.sepere) (20.14.02.02.03)
            -   Service Performance Planning
                (networkhealth.pequ.sepe.sepepl) (20.14.02.02.04)
        -   Resource Performance Management (networkhealth.pequ.repema)
            (20.14.02.03)  
            -   Resource Performance Monitoring
                (networkhealth.pequ.repema.repemo) (20.14.02.03.01)
            -   Resource Performance Analysis
                (networkhealth.pequ.repema.repean) (20.14.02.03.02)
            -   Resource Performance Reporting
                (networkhealth.pequ.repema.repere) (20.14.02.03.03)
            -   Resource Performance Planning
                (networkhealth.pequ.repema.repepl) (20.14.02.03.04)
    -   Fault Management (networkhealth.famn) (20.14.03)  
        -   Fault Surveillance (networkhealth.famn.fasu) (20.14.03.01)
        -   Fault Correlation & Root Cause Analysis
            (networkhealth.famn.facr) (20.14.03.02)
        -   Fault Correction & Restoration (networkhealth.famn.faco)
            (20.14.03.03)
        -   Fault Reporting & Analytics (networkhealth.famn.fara)
            (20.14.03.04)
    -   Traffic Management (networkhealth.trma) (20.14.04)

Service & Network Inventory Management

-   Service & Network Inventory Management (inventorymgmt) (20.15)  
    -   Service Inventory Management (inventorymgmt.seinma) (20.15.01)
    -   Resource Inventory Management (inventorymgmt.rein) (20.15.02)
    -   Network Number Inventory Management (inventorymgmt.nenu)
        (20.15.03)
    -   Location Inventory Management (inventorymgmt.loin) (20.15.04)
    -   Discovery Management (inventorymgmt.dima) (20.15.05)  
        -   Service Topology Discovery (inventorymgmt.dima.seto)
            (20.15.05.01)
        -   Element Discovery (inventorymgmt.dima.eldi) (20.15.05.02)
    -   Reconciliation Management (inventorymgmt.reman) (20.15.06)

Product & Service Management

-   Product & Service Management (productmgmt) (20.16)  
    -   Product & Service Creation (productmgmt.prse) (20.16.01)  
        -   Product Ideation Management (productmgmt.prse.prid)
            (20.16.01.01)
        -   Product Definition Management (productmgmt.prse.prdf)
            (20.16.01.02)
        -   Product Collateral Management (productmgmt.prse.prcl)
            (20.16.01.04)
    -   Product Lifecycle Management (productmgmt.prli) (20.16.02)  
        -   Product Configuration (productmgmt.prli.prco) (20.16.02.01
        -   Product Rollout (productmgmt.prli.prro) (20.16.02.02)
        -   Product Performance Management (productmgmt.prli.prpe)
            (20.16.02.03)
    -   Product Definition Deployment (productmgmt.prde) (20.16.03)  
        -   Product Change Notification (productmgmt.prde.prch)
            (20.16.03.01)
        -   Product Version Control (productmgmt.prde.prve)
            (20.16.03.02)
        -   Product Catalog Synchronization (productmgmt.prde.prca)
            (20.16.03.03)

Business Requirements, Process & Rules Management

-   Business Requirements, Process & Rules Management (processrulesmgmt)
    (20.17)  
    -   Cross Domain Process Orchestration (processrulesmgmt.crdo)
        (20.17.01)  
        -   Cross Domain Process Creation (processrulesmgmt.crdo.crop)
            (20.17.01.01)
        -   Cross Domain Status & Tracking (processrulesmgmt.crdo.crds)
            (20.17.01.02)
        -   Cross Domain Assignment & Routing
            (processrulesmgmt.crdo.crda) (20.17.01.03)
        -   Business Process Version Control
            (processrulesmgmt.crdo.bupr) (20.17.01.04)
    -   Business Rules Management (processrulesmgmt.burl) (20.17.02)  
        -   Business Rules Creation (processrulesmgmt.burl.buru)
            (20.17.02.01)
        -   Business Rules Storage (processrulesmgmt.burl.burs)
            (20.17.02.02)
        -   Business Rules Version Control (processrulesmgmt.burl.burv)
            (20.17.02.03)
        -   Business Rules Translation to Execution
            (processrulesmgmt.burl.burt) (20.17.02.04)
    -   Business Process Modeling (processrulesmgmt.bupe) (20.17.03)  
        -   Business Process Creation (processrulesmgmt.bupe.bupc)
            (20.17.03.01)
        -   Business Process Storage (processrulesmgmt.bupe.bups)
            (20.17.03.02)
        -   Business Process Simulation (processrulesmgmt.bupe.bupi)
            (20.17.03.03)
        -   Cross Domain Work List Presentation & Management
            (processrulesmgmt.bupe.crdm) (20.17.03.04)
        -   Business Process Handoff to Execution
            (processrulesmgmt.bupe.buph) (20.17.03.05)
    -   Business Requirements Management (processrulesmgmt.burm)
        (20.17.04)  
        -   Business Requirements Creation (processrulesmgmt.burm.bure)
            (20.17.04.01)
        -   Business Requirements Storage (processrulesmgmt.burm.buro)
            (20.17.04.02)
        -   Business Requirements Traceability
            (processrulesmgmt.burm.burr) (20.17.04.03)
        -   Business Requirements Cross-Dependency Management
            (processrulesmgmt.burm.burc) (20.17.04.04)
        -   Business Requirements Version Control
            (processrulesmgmt.burm.brvc) (20.17.04.05)

Corporate Operations

-   Corporate Operations (corpops) (20.19)  
    -   Revenue Assurance Management (corpops.reas) (20.19.01)  
        -   RA Control and Configuration (corpops.reas.raco)
            (20.19.01.01)
        -   RA Tracking & Management (corpops.reas.ratr) (20.19.01.02)
        -   RA Monitoring (corpops.reas.ramo) (20.19.01.03)
        -   RA Analysis (corpops.reas.raan) (20.19.01.04)
        -   RA Correction & Recovery Initiation (corpops.reas.racore)
            (20.19.01.05)
    -   HR Management (corpops.hrma) (20.19.02)  
        -   Payroll Management (corpops.hrma.pamn) (20.19.02.01)
        -   HR Performance Management & Feedback (corpops.hrma.hrpe)
            (20.19.02.02)
        -   Governmental & Regulatory Tracking & Reporting
            (corpops.hrma.gore) (20.19.02.03)
        -   Time Reporting & Attendance Management (corpops.hrma.tire)
            (20.19.02.04)
        -   Recruitment & Staffing (corpops.hrma.rest) (20.19.02.05)
        -   Ethics & Compliance (corpops.hrma.etco) (20.19.02.06)
        -   Employee Records Management (corpops.hrma.emre)
            (20.19.02.07)
        -   Awards & Recognition (corpops.hrma.awre) (20.19.02.08)
        -   Salary Planning (corpops.hrma.sapl) (20.19.02.09)
        -   Corporate Communications (corpops.hrma.coco) (20.19.02.10)
        -   Community Involvement (corpops.hrma.coin) (20.19.02.11)
        -   Labor Relations (corpops.hrma.lare) (20.19.02.12)
        -   Corporate Training (corpops.hrma.cotn) (20.19.02.13)
        -   Benefits Management (corpops.hrma.bema) (20.19.02.14)
    -   Financial Management (corpops.fima) (20.19.03)  
        -   Financial Core Operations (corpops.fima.fice)
            (20.19.03.01)  
            -   General Ledger (corpops.fima.fice.geld) (20.19.03.01.01)
            -   Accounts Payable (corpops.fima.fice.acpa)
                (20.19.03.01.02)
            -   Project Accounting (corpops.fima.fice.prac)
                (20.19.03.01.03)
            -   Financial Controls, Editing, & Reference Data
                (corpops.fima.fice.fico) (20.19.03.01.04)
            -   Fixed Assets (corpops.fima.fice.fias) (20.19.03.01.05)
        -   Employee Expense Reimbursement (corpops.fima.emex)
            (20.19.03.02)
        -   Capital Lease Management (corpops.fima.cale) (20.19.03.03)
        -   Financial Core Operations Reporting (corpops.fima.ficr)
            (20.19.03.04)
        -   Financial Business Unit Reporting (corpops.fima.fibu)
            (20.19.03.05)
        -   Corporate Tax (corpops.fima.cota) (20.19.03.06)
        -   Corporate Treasury (corpops.fima.cote) (20.19.03.07)
        -   Cash Reconciliation & Escheatment (corpops.fima.care)
            (20.19.03.08)
        -   General Ledger Account Reconciliation (corpops.fima.gele)
            (20.19.03.09)
        -   Auditing (corpops.fima.audi) (20.19.03.10)
        -   Regulatory Accounting (corpops.fima.reac) (20.19.03.11)
    -   Asset Management (corpops.asmn) (20.19.04)  
        -   Corporate Real Estate (corpops.asmn.cora) (20.19.04.01)
            -   Real Estate Property & Building Portfolio and Lease
                Management (corpops.asmn.cora.reespr) (20.19.04.01.01)
            -   Space Planning (corpops.asmn.cora.sppl) (20.19.04.01.02)
            -   Real Estate Asset Capital Planning
                (corpops.asmn.cora.rees) (20.19.04.01.03)
            -   Real Estate Capital Construction Management
                (corpops.asmn.cora.reesca) (20.19.04.01.04)
            -   Real Estate Facility Operations Management
                (corpops.asmn.cora.reesfa) (20.19.04.01.05)
            -   Environmental Health & Safety Monitoring and Compliance
                Management (corpops.asmn.cora.enhe) (20.19.04.01.06)
        -   Damage Claims Management (corpops.asmn.dacl) (20.19.04.02)
        -   Fleet Management (corpops.asmn.flma) (20.19.04.03)
    -   Security Management (corpops.sema) (20.19.05)  
        -   Corporate Security (corpops.sema.cosc) (20.19.05.01)
            -   Employee Identification Management
                (corpops.sema.cosc.emid) (20.19.05.01.01)
            -   Building Access Management (corpops.sema.cosc.buac)
                (20.19.05.01.02)
        -   Application Security (corpops.sema.apse) (20.19.05.02)
        -   Vulnerability Management (corpops.sema.vuma) (20.19.05.03)
        -   Anomaly Management (corpops.sema.anma) (20.19.05.04)
        -   Lawful Interception (corpops.sema.lain) (20.19.05.05)
        -   PKI and Digital Certificates (corpops.sema.pkdi)
            (20.19.05.06)
    -   Fraud Management (corpops.frma) (20.19.06)
    -   Regulatory & Compliance Management (corpops.reco) (20.19.07)
    -   Administrative Services (corpops.adse) (20.19.08)
        -   Legal (corpops.adse.lega) (20.19.08.01)
        -   Records Retention Management (corpops.adse.rere)
            (20.19.08.02)
        -   Advertising (corpops.adse.adve) (20.19.08.03)
        -   Project Management (corpops.adse.prmn) (20.19.08.04)
        -   Transportation & Travel Services (corpops.adse.trtr)
            (20.19.08.05)
    -   Supply Chain Management (corpops.suchma) (20.19.09)  
        -   Procurement (corpops.suchma.proc) (20.19.09.01)
        -   Supply Chain Planning (corpops.suchma.suchpl) (20.19.09.02)
        -   Transportation Management (corpops.suchma.trnma)
            (20.19.09.03)
        -   Logistics Management (corpops.suchma.loma) (20.19.09.04)
        -   Supply Chain Order Tracking Management
            (corpops.suchma.suchor) (20.19.09.05)

Integration Infrastructure

-   Integration Infrastructure (integrateinfra) (20.20)  
    -   Application Development Tools (integrateinfra.apde) (20.20.01)
    -   Internal Helpdesk Support (integrateinfra.inhe) (20.20.02)
    -   Middleware (integrateinfra.midd) (20.20.03)
    -   Data Center Operations (integrateinfra.dace) (20.20.04)
    -   Internal Communication & Collaboration (integrateinfra.incm)
        (20.20.05)  
        -   Internal Communication Websites (integrateinfra.incm.incn)
            (20.20.05.01)
        -   Internal Communication Email (integrateinfra.incm.incu)
            (20.20.05.02)
        -   Internal Collaboration (integrateinfra.incm.inco)
            (20.20.05.03)

Customer Management

-   Customer Management (custmgmt) (20.21)  
    -   Customer Information Management (custmgmt.cuin) (20.21.01)  
        -   Customer Hierarchy & Group Management (custmgmt.cuin.cuhi)
            (20.21.01.01)
        -   Customer Profile Management (custmgmt.cuin.cupf)
            (20.21.01.02)
        -   Customer Credit Management (custmgmt.cuin.cucr)
            (20.21.01.03)
        -   Customer Interaction Management (custmgmt.cuin.cuic)
            (20.21.01.04)
        -   Customer Subscription Management (custmgmt.cuin.cusu)
            (20.21.01.05)
    -   Customer Retention Management (custmgmt.cuim) (20.21.02)  
        -   Customer Relationship Analysis (custmgmt.cuim.cure)
            (20.21.02.01)
        -   Customer Satisfaction Validation (custmgmt.cuim.cusa)
            (20.21.02.02)
    -   Customer Loyalty Management (custmgmt.culo) (20.21.03)  
        -   Loyalty Program Management (custmgmt.culo.lopo)
            (20.21.03.01)
        -   Loyalty Prize Management (custmgmt.culo.lopr) (20.21.03.02)
        -   Loyalty Score Management (custmgmt.culo.losc) (20.21.03.03)
    -   Customer SLA Management (custmgmt.cusl) (20.21.04)  
        -   SLA Issue Reception (custmgmt.cusl.slis) (20.21.04.01)
        -   SLA Collection (custmgmt.cusl.slco) (20.21.04.02)
        -   SLA Analysis (custmgmt.cusl.slan) (20.21.04.03)
        -   SLA Violation Management (custmgmt.cusl.slvi) (20.21.04.04)
        -   SLA Reporting (custmgmt.cusl.slre) (20.21.04.05)

Network Infrastructure

-   Network Infrastructure (networkinfra) (20.22)

Supplier/Partner Management

-   Supplier/Partner Management (suppliermgmt) (20.23)  
    -   Supplier/Partner Relationship Management (suppliermgmt.suparel)
        (20.23.01)
    -   Supplier/Partner Order Management (suppliermgmt.supaor)
        (20.23.02)
    -   Supplier/Partner Assurance Management (suppliermgmt.supaas)
        (20.23.03)
    -   Supplier/Partner Workflow (suppliermgmt.supawo) (20.23.04)
    -   Partner Product Lifecycle Management (suppliermgmt.papr)
        (20.23.05)
    -   Supplier/Partner Reporting (suppliermgmt.suparep) (20.23.06)
    -   Supplier/Partner Reconciliation Management (suppliermgmt.supare)
        (20.23.07)  
        -   Supplier/Partner Reconciliation (suppliermgmt.supare.suparc)
            (20.23.07.01)
        -   Supplier/Partner Data Collection
            (suppliermgmt.supare.supada) (20.23.07.02)
        -   Supplier/Partner Settlements (suppliermgmt.supare.supase)
            (20.23.07.03)
    -   Supplier/Partner Portal (suppliermgmt.supapo) (20.23.08)

## Attachments:

![](images/icons/bullet_blue.gif)
[worddav92df04d4e126510ad816e2ad06212c1f.png](attachments/806425095/806425094.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddav5cd41f1b0848107444d72614053a9499.png](attachments/806425095/806425096.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddav224e84114226ba5c52a0b5d91a414ac5.png](attachments/806425095/806425097.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddav6ae7b8072e4dfd1c7ac55246e9195cc3.png](attachments/806425095/806425098.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddav5d94265eaf801d5d45fb1c5dd93baf8f.png](attachments/806425095/806425099.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddav9360b37266d35cbf3cdaab142fea8c82.png](attachments/806425095/806425100.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddavfb2fa5e94942a4656d1b7c0226e1c5f1.png](attachments/806425095/806425101.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddav3766a19891a0096edf955213b108c3b7.png](attachments/806425095/806425102.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddav6073fb289577b4defd27ee4b0e8a247a.png](attachments/806425095/806425103.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddavd2d7bb1a0ed3f6f60c6d6e313696ec6d.png](attachments/806425095/806425104.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddavacc0223ac6c22d808edf15676c3fd0ff.png](attachments/806425095/806425105.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddave7f442b8f4270ebd483e37278b8552b2.png](attachments/806425095/806425106.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddav16c6753a4aea5d0d1832ad066f45c725.png](attachments/806425095/806425107.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddavde18e598940cd1241e6133baf55f5776.png](attachments/806425095/806425108.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddavcd65ceeaa29fe7d2b36c0e2c8e11f99e.png](attachments/806425095/806425109.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddavc9aee6966b11b635aa2180b60dfcdc77.png](attachments/806425095/806425110.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddav49ed81e79e8035c1a94d7f02bcce8d8f.png](attachments/806425095/806425111.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddav50f40731f76f8dc91f29bd15aba088df.png](attachments/806425095/806425112.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddav988970c65742a6c28d0fdf21ea44a17c.png](attachments/806425095/806425113.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddav88394b07b35697da877370b6d853505e.png](attachments/806425095/806425114.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddavbf5b8522c0ff3dc103be80e4a2b7477f.png](attachments/806425095/806425115.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddav93d7027aaaef9a77de8fddbc3b5bd505.png](attachments/806425095/806425116.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddav26e86bacdeb82aebe885a3b12dcd7ea8.png](attachments/806425095/806425117.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddav89fdaabbb4c0338eadc18694318d3691.png](attachments/806425095/806425118.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[worddave188be0dcf095f372d55759e7d1af067.png](attachments/806425095/806425119.png)
(image/png)  
![](images/icons/bullet_blue.gif) [image2018-6-13
12:1:31.png](attachments/806425095/806425467.png) (image/png)  
