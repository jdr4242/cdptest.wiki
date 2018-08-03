# Data Inventory - AT&T Technology Policy

## Executive Summary

This document is just a summary of the internal document and does not
link to any internal pages. Your AT&T representative should have access
to any materials that are appropriate.

<span class="underline">**The Data Inventory Policy** **(D.I.P)**</span>
is a critical step forward in the data policy domain that will begin to
identify and classify AT&T's data-stores in a cohesive and consistent
way.

The policy goals include:

1.  Collect data entity and attribute information from across the
    enterprise into one place.
2.  Provide Visibility into technical meta-data from all data-stores.
3.  Standardize strategic tools for general use in support of data
    investigation.

The policy achieves these goals by ensuring data discovery occurs
through a process called ‘Data Profiling’ where by inventory, analysis,
and classification of production data assets is collected and stored
into a database. This data about data will be housed in a new
application called DATA360.

## Scope

Profiling will be required for applications with data-stores using the
technologies listed below (list updated 1/13/2017):

-   DB2, Oracle, MySql, MSSQLServer, SyBase, Adabas, DB2\_400, Derby,
    PostgreSQL, DB2 on Z/OS, Teradata, MSAccess, Greenplum, Netezza,
    Cache, Informix, Hana DB, Sybase IQ, XML, Salesforce, Composite, SAS
    Data File, Hive.

## Policy

The D.I.P. mandates are as follows:

1.  **Initial Profiling Directive** – All <span
    class="underline">Application Contacts</span> who’s applications
    have never been profiled in GID (Global ID’s) will receive a
    questionnaire in e-mail from DATA360 . The <span
    class="underline">Application Contact</span> must provide all
    information required on the questionnaire and return it as
    instructed. DATA360 will send out auto-reminders and escalations as
    needed.
2.  **Maintaining Profiling Directive** – As a <span
    class="underline">Application Contact</span> you are responsible for
    the profiling to be continually kept up-to-data:
    1.  The <span class="underline">Application Contact</span> must
        ensure that production instance of all profiled application
        data-stores must match their corresponding profiles. In other
        words, immediately after each release that includes data-store
        changes the <span class="underline">Application Contact</span>
        must have The <span class="underline">Invenio Production Support
        Team</span> re-profile the data store by submitting a UHS ticket
        of type profiling.
    2.  30 days after any release in which the production data-store has
        changed and it has not been re-profiled the application will be
        deemed in violation of this policy.

## Rationale

This policy is intended to support enterprise data governance in its
goals to:

1.  Collect data entity and attribute information from across the
    enterprise into one place.
2.  Provide Search and Visibility into data-stores for all data sources.
3.  Standardize strategic tools for general use in support of data
    investigation.

All of this should improve project delivery timeframes and data quality.

## Responsibility

The Actors with active responsibilities for this policy are as follows:

-   The <span class="underline">application Contac</span>t has the
    accountability to ensure application profiles are current and to
    ensure re-profile happens for the application schemas as needed to
    meet this policy directive.
-   <span class="underline">The Invenio Production Support Team</span>
    performing the profiling itself in Global IDs or with automation
    tools. The team will obtain data store access from the <span
    class="underline">PDBA</span> and the data context from the <span
    class="underline">ADBA</span> and perform the profiling activity.
    Complete profiling ASAP post release.

-   <span class="underline">ADBA</span> Application Database
    Administrator is responsible for identifying all application tables
    and supplying that information to the pDBA so the Global IDs mechID
    can be granted read access to application tables by the pDBA

-   <span class="underline">PDBA</span> Production Database
    Administrator is responsible for granting the Global IDs mechID read
    access to the application tables to enable profiling

-   <span class="underline">The Data Governance Team</span> will review
    DATA360 and audit for applications that are out of compliance in the
    following ways:

    -   Following up with the <span class="underline">Application
        Contacts</span> if DATA360 escalations were ignored.

    -   Following up with the <span class="underline">Application
        Contacts</span> if the profile is found to be out of date 30
        days post release.

-   <span class="underline">Data360 Application</span> contains
    automation to manage the processes for profiling

-   <span class="underline">Global ID’s</span> the actual inventory
    profiling application.

Support of the Data Inventory Policy is provided by the Common Platforms
and Technology Transformation Data Layer (Lu) and Data Governance
(Carlton) Teams.

## Governance

<span class="underline">The Data Governance Team</span> will review
DATA360 and audit for applications that are out of compliance in the
following ways:

-   Following up with the <span class="underline">Application
    Contacts</span> if DATA360 escalations were ignored.
-   Following up with the <span class="underline">Application
    Contacts</span> if the profile is found to be out of date 30 days
    post release.

## Definitions

**Profile**: A Profile is defined as the metadata and classification
information for a data element that comes out of DPLR Global ID as a
byproduct of the Discovery, Profiling, and Classifying processes within
the tool.

**Data Profiling**: Examining information about schemas, tables and
columns in a data source and collecting information. Profiling is an
automated process performed by Global Id for identifying all the data
owned by an application and then automatically classifying this data
using the Global Id information model.

**Data Discovery**: Identifying and evaluating the enterprise data
inventory against common data categories.

**Data360**: An integrated set of tools that utilize a common
information model to document a single definition for data attributes
and prevent duplication of data. Data360’s goal is to move metadata into
a central repository, presenting it in a UI representation (catalog)
that enables discovery and reuse.

**Data Governance**: Data governance (DG) refers to the overall
management of the availability, usability, integrity, and security of
the data employed in an enterprise. A sound data governance program
includes a governing body or council, a defined set of procedures, and a
plan to execute those procedures.
