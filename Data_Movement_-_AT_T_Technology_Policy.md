# Data Movement - AT&T Technology Policy

## Executive Summary

This document is just a summary of the internal document and does not
link to any internal pages. Your AT&T representative should have access
to any materials that are appropriate.

Technology Development defines Data Movement as the filtering,
transportation, and transformation of data into, within, and out of
AT&T. Typically, the process involves moving data from a source
(publisher) to one or more target destinations (subscribers).

The focus of this policy is on movement of data—not on its collection,
storage, or analytics. This policy provides direction on how AT&T
projects are to design the movement of data into and out of their
application(s).

The goal is to leverage the efficient AT&T [Data Movement as a Platform
(DMaaP)](https://github.com/att/dmaap-framework) framework to provide
visibility and reuse of data in motion through self-service publish &
subscription creation and management.

## Scope

This Policy applies to all AT&T employees and contractors.  
This policy applies to any Data Movement where Technical staff is
responsible for the transmission, receipt, monitoring, or execution of
data movement between applications.  
The scope of Data Movement covered by this policy is:

1.  Any Data Movement creating a copy of data on one application and
    transporting the data to a target application. This includes file
    transfers, events/notifications in the form of messages, and
    database-to-database replications.
2.  Data movement between applications within the AT&T intranet and data
    movement involving external entities are in scope. Intra-application
    data movement is NOT in-scope including data movement under the same
    parent application.
3.  The data movement categories noted below are explicitly excluded.

## Rationale

The value of making data in motion visible and available via
self-service occurs for all data movement whether the movement occurs
between applications, internally or externally. The fact the data was
useful enough to move from one application to another to be reused makes
the data interesting enough to use DMaaP to make it visible and
available for additional reuse ongoing.

Data Movement categories that are specifically excluded from the scope
of this policy include:

1.  **Message-based API Transport**: Inter-application request-reply
    interfaces are addressed by the API Platform Standard.
2.  **External Customer Notification**: Text messaging and other
    notifications to individual users requiring fine-grained
    authorization is currently supported by Common Notification Services
    (CNS).
3.  **Data store synchronization within a single application**: Data
    store replication / synchronization within a single application (for
    purposes of load balancing, disaster recovery, availability) should
    use built-in database replication capabilities or standard add-on
    replication tools.
4.  **One-time data transfers**: Non-production, non-recurring
    efforts—for purposes of POCs, data science analytics, migration from
    retiring applications to target applications, or sample data can be
    handled using interactive file transfer, database replication tools
    or other means. It is allowed to use DMaaP for one-time transfer of
    data but it is not required by this policy. Multiple data transfers
    over a limited timeframe can be considered one-time only transfers –
    for example, transferring portions of the data over time or multiple
    resends of the same data.

5.  **Pure streaming** data applications, for example video or audio.

6.  **Mainframe**: File transfers to and from z/OS mainframe
    environments can use other tools to transfer data to/from
    distributed environments that may then interact with DMaaP. z/OS
    mainframe platform is not strategic.

7.  **MetaData Evaluation/Quality Data Management**: Data Monitoring,
    Data Governance and Quality Data Management tools that perform
    reconciliation, auditing, or other quality functions and require
    connecting directly to a database to function are not required to
    use DMaaP. When tools are examining data or metadata but not moving
    it to another computing platform for further processing then DMaaP
    is not required.

8.  **Analytics/Dashboards/Reporting (Business Intelligence Tools)**:
    Business Intelligence tools that are required to connect directly to
    a database in order to function are not required to use DMaaP. When
    tools are examining data or metadata but not moving it to another
    computing platform for further processing then DMaaP is not
    required.

9.  **Software Artifact Distribution**: Files used to control software
    behavior should be distributed using software distribution tools
    that include the appropriate change management controls. Examples
    include catalog data, routing rules, decision tables, and
    configuration files. Use of DMaaP for distributing software
    artifacts is allowed if it is appropriate and helps but is not
    required.

10. **Content Management Systems (CMS)**: Content Management Systems are
    designed to distribute and manage content such as unstructured data,
    binary images and executable logic. Those purpose-built distribution
    and management capabilities should be used rather than adopting
    DMaaP.

## Policy

### Directives for New and Existing Data Movement

1.  **New** data movement implementations shall utilize DMaaP to comply
    with this policy.**  
    **
2.  **Modifications to existing** data movement implementations shall
    migrate to DMaaP to comply with this policy.
    1.  Modifications to transport technology or data schema that
        require both sides of the interaction to do development work and
        testing are required to move to the DMaaP.

    2.  Changes to the content of data, reusing old data elements for
        new purposes, or adding/deleting data elements that do not
        require development by any receiver are NOT considered
        modifications to the existing implementation for the purpose of
        this policy.

3.  Existing data movement implementations being redirected to another
    endpoint (application) to support **application retirement** are not
    required to migrate to DMaaP in order to comply with this policy.

4.  Existing data movement implementations **without modifications** are
    not required to migrate to DMaaP in order to comply with this
    policy.

5.  Message-based solutions requiring higher level **over-the-top
    capabilities** shall use C-BUS rather than using DMaaP directly.
    C-BUS provides enhanced capabilities built over a lower level
    messaging platform (DMaaP). These enhanced capabilities include:

    1.  Rules-based routing and filtering capabilities dynamically
        defined by user

    2.  Notifications to email, text, IM, and other human interactions

    3.  Brokering via business rules

    4.  Application managed logic to enrich, transform, and correlate
        messages

    5.  Configurable, on-demand triggering of workflows and common task
        handlers (CTH) to an API/HTTP/HTTPS invocation

6.  **External file exchanges** must engage DMaaP which leverages DITREX
    and Sterling File Gateway for external gateway functionally. SFTP is
    the default protocol for both inbound and outbound external file
    exchanges. DITREX (for Electronic Data Interchange-EDI and data
    transformation) or Sterling File Gateway (for unaltered file
    transfer interaction) are engaged to onboard external interactions
    and bridge to/from DMaaP internally as needed.

**Assumptions:**

1.  DMaaPassumes the publisher and subscriber take responsibility to
    comply with security policies on **data encryption.  
    **
2.  The **Data Storage and Vending Policy** addresses whether data
    movement should even occur. In other words, this Data Movement
    policy assumes, as a ‘given,’ that where Data Movement exists, this
    policy shall govern such movement.

### File-based Data Movement

Data movement of batch files is supported by DMaaP. DMaap must be used
for recurring file movement. The following components, boundaries, and
guidelines apply:

1.  Publishers (Data Sources):
    1.  All recurring data feeds shall be provisioned to DMaaP.
    2.  Data shall be published to DMaaP from the authoritative
        source—either from the Source (system of record) or from a Core
        Lake (as a value-added derivative feed).
2.  Subscribers (Discovery, Core, and Product Lakes):
    1.  A Core Lake shall subscribe to all Data Router feeds marked to
        be archived.

    2.  Discovery Lakes may subscribe to Data Router feeds.

    3.  Product Lakes may subscribe to Data Router feeds.

3.  Size:
    1.  The optimum payload size is &gt;10K and &lt; 10G for performance
        reasons but there is no absolute size limit. (Note: Consult Data
        Router documentation for guidelines on splitting or combining
        source data files.)

### Message-based Data Movement

Message-based events/notifications are supported by DMaaP. DMaap must be
used for all recurring event/notification feeds. The following
components, boundaries, and guidelines apply:

1.  Inter-application versus Intra-application
    1.  DMaaP is the standard for inter-application
        events/notifications. Intra-application events/notifications
        should use other standard messaging products. For example,
        applications using a Java EE Application Server may use the
        internally provided JMS implementation for notification messages
        to other parts of the same application.
2.  Publisher considerations:
    1.  All events/notifications intended for consumption by another
        application shall be provisioned to the DMaaP.

    2.  Events/notifications shall be published to the DMaaP from the
        authoritative source—usually the system of record.

3.  Subscriber considerations:
    1.  Applications that consume events/notifications will subscribe to
        Message Router feeds.
4.  Message considerations (i.e., the message itself):  
    1.  The optimum payload size is &gt;10B and &lt; 2M for performance
        reasons but there is no absolute size limit. (Note: Consult
        DMaaP documentation for additional guidelines.)

### Database Replication

Replication of data from a source database to one or more target
databases is supported by DMaaP. Common database replication
technologies (such as GoldenGate) are supported with DMaaP adding
metadata registration/visibility and self-service publish-subscribe to
multiple subscribers. The following components, boundaries, and
guidelines apply:

1.  Inter-application versus Intra-aplication:
    1.  DMaaP is the standard for inter-application database
        replication. Intra-application database replication should use
        standard replication technologies. For example, applications
        using database replication technology for high-availability,
        disaster recovery, geographic distribution, or load-sharing of
        application-owned database instances should use replication
        technologies intended for those purposes and are not required to
        adopt DMaaP.
2.  Publisher considerations:
    1.  All database replication feeds intended for consumption by
        another application shall be provisioned to DMaaP.

    2.  Database replication feeds shall be published via DMaaP
        Replication Router from the authoritative source—usually the
        system of record.

3.  Subscriber considerations:
    1.  Applications that consume database replication feeds will
        subscribe to DMaaP Replication Router feeds.

## Rationale

This policy is intended to support standard processes, configurations,
and products—including those that make up the DMaaP framework—in order
to provide better service and availability, and to minimize the overlap
and commonalities among products that support data movement within AT&T.

## Responsibility

Solution Architects, Project Management, Requirements Engineers, IT
Development Teams, IT Test Teams, Release Management and Production
Support have the responsibility of having a working knowledge of the
policy.

Employees with supervisory responsibilities must ensure that all of
their subordinates are educated, understand, and comply with this
policy.

## Governance

Governance is managed by Solution Architects. Any exceptions will follow
the TSS Exception process.

## Exceptions

If you feel that you have a valid business need that requires you to
vary from this policy, you can request an Exception to this Policy.
Complete and submit a TSS Exception request that provides details about
your activity and why an exception is required.  
Submitting a TSS Exception request does not mean that you can vary from
the Policy, your request will be evaluated to determine if a waiver is
warranted.

## Definitions

**Application** – A MOTS Application of application type=APPL, SAPP,
TOOL, or INFR. SAPP (sub-apps) are considered a separate app for
purposes of this policy.

**File-based Data Movement** – The transfer of a data file from system
to system.

**Data Files** – A computer file that stores data to be processed by an
application or system. This does not include files containing executable
programs or configuration information.

**Message-based Data Movement** – A discrete unit of communication
intended by the source for consumption by some recipient or group of
recipients. Typically includes all Publish/Subscribe interactions and
one-way interactions with the intent to inform that something happened.

**Message-based API Transport** – Inter-process communication where the
message is specifying a request for action. Typically includes
inter-application request/reply and one-way interactions with the intent
to take action involving processing by the receiver.

**DMaaP** — (Data Movement as a Platform ) is a framework, engaged at
the business project level, for satisfying requirements to move data
from any combination of heterogeneous data sources to any combination of
heterogeneous data targets.  
During the design phase the amount and nature of data to be moved will
be discovered and defined. DMaaP ensures that Data Movement occurs
between authenticated and authorized source and target systems.

**Data Lakes:**

Data Sources - Points of origin of business data, and Systems of Record.
Includes: Network, Tech Dev Applications, and the Internet

Edge Lake—Responsibilities: Collection and storage of data from sources,
Filtering, and Streaming analytics. Includes: Video Hub Office, Network
Data Center, Tech Dev Operations Data Center, and Mobility Data Center

Core Lake—Responsibilities: Primary data store, Integrates pattern
analysis and predictive modeling, Supports majority of curated datasets.
Includes: Analytics Core, and Production Mirror Lake. The Core contains
the largest variety of data.

Exposure Lakes—Responsibilities: Separate customer datasets, Isolate
product development from production workloads, Lower costs. Composed of:

Discovery Lake—for Product development  
Product Lake—for Data products  
Customer Lake—for Customer applications
