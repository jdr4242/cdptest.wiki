# MicroService Catalog

-   [1. mS Catalog](#MicroServiceCatalog-external-1.mSCatalog)
-   [2. Capabilities](#MicroServiceCatalog-external-2.Capabilities)
-   [3. Features](#MicroServiceCatalog-external-3.Features)
-   [4. Role-based
    functions](#MicroServiceCatalog-external-4.Role-basedfunctions)
    -   [Microservices
        Publisher](#MicroServiceCatalog-external-MicroservicesPublisher)
    -   [Microservices
        Consumer](#MicroServiceCatalog-external-MicroservicesConsumer)
    -   [API Publisher](#MicroServiceCatalog-external-APIPublisher)
    -   [API Consumer](#MicroServiceCatalog-external-APIConsumer)
    -   [Administrator](#MicroServiceCatalog-external-Administrator)
-   [6. Microservices & APIs
    Lifecycle](#MicroServiceCatalog-external-6.Microservices&APIsLifecycle)
-   [7. Fields](#MicroServiceCatalog-external-7.Fields)

<a id="MicroServiceCatalog-external-1.mSCatalog"></a>

# 1. mS Catalog

mS Catalog is a design time registry for storing, cataloging, indexing,
managing and governing Microservices and APIs. mS Catalog helps you
fully understand the state and scope of your Microservices portfolio by
communicating and managing the lifecycle of your services, and by
identifying and highlighting the dependencies between services and
consumers.

<a id="MicroServiceCatalog-external-2.Capabilities"></a>

# 2. Capabilities

mS Catalog allows you to:

-   Store, manage and search Microservices and APIs.
-   Navigate through Microservices and assets using taxonomies
-   Access and manage assets via a REST API, supporting the integration
    with AT&T enterprise initiative such as CDP pipeline that is part of
    AT&T Eco environment.
-   Describe relationships between assets such as dependencies, usage or
    associations and perform impact analysis
-   Assets in mS Catalog are primarily Microservices and APIs. Lifecycle
    has been attached to these assets.
-   Leverage social tools such as rating and comments to enable better
    communication between Microservices & API providers and consumers.
-   Store data or metadata such as WSDLs
-   Full-text search, metadata search, faceted search, asset search
    using search history, helper text for search queries using phrases
-   Define taxonomies and tags and apply them to assets
-   Support for Swagger imports, with facility to upload via a file or
    import using a link
-   Flexible registry for services including REST services, JSON
    services, and SOAP services
-   Govern all aspects of services including service descriptions,
    service consumption, service usage, service discovery, service
    lifecycle management and service policies
-   Microservices and API discovery
-   Dependency management and impact analysis
-   Graphical visualization (dependency graphs) of artifacts with
    associated resources and dependent artifacts enabling users to
    perform impact analysis when changes are made to an artifact
-   Comprehensive life cycle management
-   AT&T Global Logon Authentication
-   Auditing, logging and reporting
-   Full lifecycle management spanning across Proposed, Development /
    Reviewed, Testing, and Production
-   A Store UI to provide a user experience for store users to discover
    and consumer Microservices and APIs
-   A Publisher UI to provide a user experience to govern and publish
    Microservices and APIs

<a id="MicroServiceCatalog-external-3.Features"></a>

# 3. Features

-   Catalog & Repository
-   Microservices & API Governance
-   Integrated Store Front and Publisher

<a id="MicroServiceCatalog-external-4.Role-basedfunctions"></a>

# 4. Role-based functions

Functions provided by mS catalog are detailed by role.

<a id="MicroServiceCatalog-external-MicroservicesPublisher"></a>

### Microservices Publisher

Access the mS Catalog Publisher UI to publish Microservices. Here, you
can manage lifecycle state of Microservices, update Maturity score of
Microservice, associate the dependencies of APIs to Microservices, as a
publisher, search Microservices published, ad manage Microservices
assets.

mS Catalog Publisher UI can be used to create, update and delete REST
and SOAP services. Use this to create REST and SOAP service entries and
create association between microservices and APIs by going to
‘Associations’ tab. Associations can be set to “usedby” OR “Security”
categories

<a id="MicroServiceCatalog-external-MicroservicesConsumer"></a>

### Microservices Consumer

Access all the published services using consumer view in store.
Consumers can discover microservices and APIs in mS Catalog and use the
service URI to locate the service.

<a id="MicroServiceCatalog-external-APIPublisher"></a>

### API Publisher

-   Access the mS Catalog Publisher UI to publish APIs. Here, you can
    manage lifecycle state of APIs, search APIs published, ad manage API
    assets.

<a id="MicroServiceCatalog-external-APIConsumer"></a>

### API Consumer

Access mS Catalog Store to search and discover existing services.

Consumers can also discover services and their associations by querying
mS Catalog Store.

<a id="MicroServiceCatalog-external-Administrator"></a>

### Administrator

Use mS Catalog Administrator UI to manage the following:

-   Create and manage Applications extensions
-   Create and manage state machine
-   Create and manage resources

These activities are done by mS Catalog product team.

<a id="MicroServiceCatalog-external-6.Microservices&amp;APIsLifecycle"></a>

# 6. Microservices & APIs Lifecycle

Microservices and APIs shall go through the below lifecycle.

![](attachments/806426215/806426193.png)

<a id="MicroServiceCatalog-external-7.Fields"></a>

# 7. Fields

**Stage Populated**

**Field**

**Mandatory**

**Description**

Populated on initial entry

Name

Yes

A unique name of the mS. See the [mS Naming Convention
Guidelines](Naming_Guidelines). If the namespace and/or
serviceName has not yet been identified this can just be a logical name,
but it must be unique across the catalog.

Technical Description

Yes

A technical description of the mS

Domain/Subdomain

Yes

The business domain or problem space that the mS is implemented to
solution

Business Description

Yes

A business description of the mS's capabilities

LTM Owner

The ATTUID of the Lead Tower Manager

Lifecycle Stage

Yes

A state designation for where the mS is in the SDLC

***Proposed:***Potential candidate for a microservice (not a commitment)

***Reviewed:*** Currently not a viable candidate (Add reason (Cost, ROI,
complexity, vendor, etc...) to notes)

***Planning:***Microservice targeted for development in 2017

***Development:***Microservice under development

***Testing:***Microservice being Tested

***Production:***Microservice runningin Production

Originating Org ATTUID

Yes

Contact person for information on the microservice

Target Platform

Yes

The platform that the mS was built on or hosted on

Line of Business

Yes

A designation for what part of the business mS is solutioning.

***Consumer*:**Capabilities focused on OSS/BSS systems to support retail
customers

***Business*:**Capabilities focused on OSS/BSS systems to support
business customers

***Shared*:**Capabilities that can be shared across Consumer and
Business

***Corporate Systems*:**Capabilities focused on internal systems to
support HR, Staffing, Payroll, etc....

Notes

No

Any additional information to track for the mS

External Links

No

Any URL with additional related information for the mS

Populated when moved to Planning

MOTS ID

Yes

The owning MOTS ID for the mS

Application Architect

Yes

The ATTUID of the Application Architect

Solution Architect

Yes

The ATTUID of the Solution Architect

Delivery Associate Director

Yes

The ATTUID of the Delivery Associate Director

Delivery Director

Yes

The ATTUID of the Delivery Director

Planned Prod Release Date

Yes

The date the mS is targeted to go live in a production environment

Cluster Type

Yes

The type of cluster the mS will be deployed within. Either a dedicated
cluster or shared cluster.

Funding Source

Yes

How the effort is funded. (Business Funded or TechDev Funded)

Effort Type

Yes

A designation of the type of effort.

**(Should only be used for BU Funded)**

***New***: A new mS effort

***Refactor Existing mS***: Enhancements to an existing mS

**(Should only be used for Tech Dev Funded)**

***Refactor Existing API***: Enhancements to an existing API to meet mS
principles

***Decompose Existing App***: The process of transforming a monolithic
application to Microservices

***New IP Creation***: Creating a new platform enabled with mS for a new
or existing Domain

Populated when moved to Development

Version

Yes

The major version of the mS

mS Pattern

Yes

The mS design pattern or patterns used to implement the service. The
patterns are
defined[here](Vendor-Guidelines-for-Microservices_806425095.html#VendorGuidelinesforMicroservices-_Appendix_A_–).

mS Template

Yes

The Eco seed template that the service was generated from

Cluster Ops Tier1 Associate Director

Yes

The ATTUID of the Cluster Ops Tier1 Associate Director

Cluster Ops Tier1 Director

Yes

The ATTUID of the Cluster Ops Tier1 Director

Cluster Ops Tier2 Associate Director

Yes

The ATTUID of the Cluster Ops Tier2 Associate Director

Cluster Ops Tier2 Director

Yes

The ATTUID of the Cluster Ops Tier2 Director

mS Ops Tier1 Associate Director

Yes

The ATTUID of the mS Ops Tier1 Associate Director

mS Ops Tier1 Director

Yes

The ATTUID of the mS Ops Tier1 Director

mS Ops Tier2 Associate Director

Yes

The ATTUID of the mS Ops Tier2 Associate Director

mS Ops Tier2 Director

Yes

The ATTUID of the mS Ops Tier2 Director

Populated when moved to Testing

Maturity Score

Yes

The score received from the mS maturity model assessment. The maturity
model can be
found[here](Vendor-Guidelines-for-Microservices_806425095.html#VendorGuidelinesforMicroservices-_Appendix_B_–).

Maturity Score Link

Yes

Provide a tspace link to the completed maturity model excel spreadsheet

Populated when moved to Production

Audit Date

No

The date when an auditor reviewed the maturity assessment

Audit Contact

No

The ATTUID of the auditor who reviewed the maturity assessment

## Attachments:

![](images/icons/bullet_blue.gif) [image2017-6-29
13:33:0.png](attachments/806426215/806426193.png) (image/png)  
