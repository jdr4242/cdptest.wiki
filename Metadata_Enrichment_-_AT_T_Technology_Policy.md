# Metadata Enrichment - AT&T Technology Policy

### Executive Summary

This document is just a summary of the internal document and does not
link to any internal pages. Your AT&T representative should have access
to any materials that are appropriate.

The Metadata Enrichment Policy (MEP) identifies tasks that must be
completed to ensure the metadata of applications impacted by funded
projects are documented. The policy achieves this goal by ensuring
Business Data Stewards or Application Owners complete the Data Supply
Chain (DSC) Data Maturity Survey and for profiled technical metadata:

-   Supply the business descriptions
-   Map profiled technical metadata to the AT&T Information Model
-   Document horizontal lineage
-   Identify systems of record
-   assign data quality rules

### Scope

The MEP applies to all new and changed data elements in Business Support
Systems (BSS), Operational Support Systems (OSS), and Data Warehouse
Systems which have been profiled in accordance with the Data Inventory
Policy and use the technologies listed below:

-   DB2, Oracle, MySql, MSSQLServer, SyBase, Adabas, DB2\_400, Derby,
    PostgreSQL, DB2 on Z/OS, Teradata, MSAccess, Greenplum, Netezza,
    Cache, Informix, Hana DB, Sybase IQ, XML, Salesforce, Composite, SAS
    Data File, Hive.

### Policy

The MEP mandates that the Business Data Steward or Application owner
must complete the following tasks:

1.  **DSC Data Maturity Survey** – Complete the Data Supply Chain Data
    Maturity Survey within 30 days after days after the application is
    profiled as per the Data Inventory Policy and refresh the survey at
    least annually thereafter
2.  **Business Metadata Enrichment** – Define business descriptions of
    the profiled technical metadata within 30 days after the application
    is profiled as per Data Inventory Policy
3.  **AT&T Information Model (AIM) Alignment** – Map profiled technical
    metadata to the AT&T Information Model within 30 days after the
    application is profiled as per the Data Inventory Policy
4.  **Horizontal Lineage** – Document the flow of data into and out of
    the application for each data element in the profiled technical
    metadata within 30 days after the application is profiled as per the
    Data Inventory Policy
5.  **System of Record** - Identify data elements where the application
    is the authoritative source within 30 days after the application is
    profiled as per the Data Inventory Policy
6.  **Data Quality Rules** – Assign data quality rules within 30 days
    after the application is profiled as per Data Inventory Policy

### Rationale

This policy supports AT&T’s stated direction of becoming a data-powered
enterprise, establishing Data Supply Chain (DSC) governance, and the
capability to efficiently find the best data and data compliance.

### Responsibility

Business Data Stewards or Application Owners have the responsibility to:

-   Complete the Data Supply Chain Data Maturity Survey
-   Define business descriptions for the profiled technical metadata
-   Mapped the profiled technical metadata to the AT&T Information Model
-   Document the flow of the profiled technical metadata into and out of
    the application
-   Identify any profiled technical metadata which are system of record
-   Assign data quality rules for the profiled technical metadata

The DSC Governance Team will audit applications that are out of
compliance

### Governance

The Data Supply Chain (DSC) Governance Team will audit applications  
that are out of compliance.

### Defintions

**Data Governance**: Data governance refers to the overall management of
the availability, usability, integrity, and security of the data
employed in an enterprise. A sound data governance program includes a
governing body or council, a defined set of procedures, and a plan to
execute those procedures.

**AIM Alignment**: Mapping data elements in source systems to the AT&T
Information Model (AIM)

**Business Metadata**: Business metadata includes business terms or
concepts, their definitions, examples of usage, business rules policies,
and constraints. Business metadata includes how, when, and by whom data
are used, and what policies, rules and restrictions might apply to the
use of the data asset.

**Technical Metadata**: Technical description of data asset
implementation including schemas, tables, columns

**Profiled Technical Metadata**: technical metadata which has been
gathered by profiling tool Global IDs (DPLR GID)

**DSC Data Maturity Survey**: An objective assessment of DSC data
maturity based on whether a set of data is known, understood, trusted,
resilient, and optimized.

**Horizontal Lineage**: The flow of a data element from a source
(origin) to a target (destination) including the various intermediate
transfers, transformations, splits, and convergences.

**System of Record**: A system of record is an authoritative source for
a particular data element.

**Data Quality Rules**: A set of rules for assessing data in the
dimensions of Uniqueness, Validity, Completeness, Timeliness,
Consistency and Integrity.
