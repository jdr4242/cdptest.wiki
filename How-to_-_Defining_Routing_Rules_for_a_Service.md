# How-to - Defining Routing Rules for a Service

-   [Routing
    Info](#How-to-DefiningRoutingRulesforaService-external-RoutingInfo)
    -   [Routing Info - Anatomy of a Route
        XML](#How-to-DefiningRoutingRulesforaService-external-RoutingInfo-AnatomyofaRouteXML)
    -   [Descriptions ofRoute XML
        Entities](#How-to-DefiningRoutingRulesforaService-external-DescriptionsofRouteXMLEntities)
    -   [XML Namespacesinvolved in Route
        XML](#How-to-DefiningRoutingRulesforaService-external-XMLNamespacesinvolvedinRouteXML)
    -   [Permissions required to add, update or delete Route
        XML](#How-to-DefiningRoutingRulesforaService-external-Permissionsrequiredtoadd,updateordeleteRouteXML)
    -   [Creating a Route XML at a Namespace
        Level](#How-to-DefiningRoutingRulesforaService-external-CreatingaRouteXMLataNamespaceLevel)
        -   [Example
            1:](#How-to-DefiningRoutingRulesforaService-external-Example1:)
        -   [Example
            2:](#How-to-DefiningRoutingRulesforaService-external-Example2:)
        -   [Example
            3:](#How-to-DefiningRoutingRulesforaService-external-Example3:)
    -   [Creating a Route XML at a Service
        Level](#How-to-DefiningRoutingRulesforaService-external-CreatingaRouteXMLataServiceLevel)
        -   [Example
            1:](#How-to-DefiningRoutingRulesforaService-external-Example1:.1)
        -   [Example
            2:](#How-to-DefiningRoutingRulesforaService-external-Example2:.1)
    -   [Route XML
        Inheritance](#How-to-DefiningRoutingRulesforaService-external-RouteXMLInheritance)
        -   [Some
            Definitions:](#How-to-DefiningRoutingRulesforaService-external-SomeDefinitions:)
        -   [Inheritance
            Scenarios:](#How-to-DefiningRoutingRulesforaService-external-InheritanceScenarios:)
        -   [Inheritance
            Notes:](#How-to-DefiningRoutingRulesforaService-external-InheritanceNotes:)
-   [How Routing
    works](#How-to-DefiningRoutingRulesforaService-external-HowRoutingworks)
    -   [Logical grouping of
        hosts](#How-to-DefiningRoutingRulesforaService-external-Logicalgroupingofhosts)
    -   [Define
        routeinfo](#How-to-DefiningRoutingRulesforaService-external-Definerouteinfo)
    -   [Start service provider instance with assigned route
        offer](#How-to-DefiningRoutingRulesforaService-external-Startserviceproviderinstancewithassignedrouteoffer)
    -   [How does partner resolve specific
        instances](#How-to-DefiningRoutingRulesforaService-external-Howdoespartnerresolvespecificinstances)

[Sample routeinfo for partner affinity based
routing](#How-to-DefiningRoutingRulesforaService-external-Samplerouteinfoforpartneraffinitybasedrouting)

[Sample routeinfo for list data partition
routing](#How-to-DefiningRoutingRulesforaService-external-Samplerouteinfoforlistdatapartitionrouting)

[Regenerating Route
XML](#How-to-DefiningRoutingRulesforaService-external-RegeneratingRouteXML)

-   [Step 1 - Log on to
    GRMCLI](#How-to-DefiningRoutingRulesforaService-external-Step1-LogontoGRMCLI)
-   [Step 2 - Type the Following
    Commands](#How-to-DefiningRoutingRulesforaService-external-Step2-TypetheFollowingCommands)
-   [Step 3 - Verify the Route XML is
    Regenerated](#How-to-DefiningRoutingRulesforaService-external-Step3-VerifytheRouteXMLisRegenerated)

[Routing - Algorithm - High Level
Flow](#How-to-DefiningRoutingRulesforaService-external-Routing-Algorithm-HighLevelFlow)

<a id="How-to-DefiningRoutingRulesforaService-external-RoutingInfo"></a>

### Routing Info

Routing Information for a ServiceProvider and Partner defines how calls
to a ServiceProvider can be routed to specific service
instances/endpoints for that partner. Routing is based on the following.

-   Proximity to Partner data (data affinity)
-   Exclusive set of ServiceProvider Instances running for the Partner
    (partner affinity)
-   Geographic latitude and longitude of the Partner (geographic
    affinity)

Based on the affinity,

-   Partner calls are routed to ServiceProvider Instances closest to
    partner’s data ( or )
-   To its exclusive set of ServiceProvider Instances ( or )
-   To Service Instances that are closest to its geographic latitude and
    longitude or a combination of these.

Routing Rules are specified in XML (known herein as Route XML).

Routing Rules can be specified either at a Namespace level (Eg., com,
com.att, com.att.aft) for a group of Services or at an individual
Service level (Eg., com.att.aft.TestService1).

Routing Rules are inheritable. Inheritance is the mechanism where a
Service inherits or acquires the Route XML defined in a parent namespace
hierarchy.

Routing Rules are extendable. Extension by definition is a mechanism
where a RouteInfo template in a child namespace or service can extend a
RouteInfo template defined in a parent namespace. Extension here implies
inheriting Route XML and then extending or adding to it.

Routing Rules are stored in the SOA Cloud Datastore.

<a id="How-to-DefiningRoutingRulesforaService-external-RoutingInfo-AnatomyofaRouteXML"></a>

##### Routing Info - Anatomy of a Route XML

The diagram below shows a high level view of the various entities
involved in a Route XML.

![](attachments/806595926/806595920.jpg)

<a id="How-to-DefiningRoutingRulesforaService-external-DescriptionsofRouteXMLEntities"></a>

##### Descriptions ofRoute XML Entities

The following table describes each of the Route XML entities.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th><p>Entity</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>RouteInfoMetaData</strong></p></td>
<td><p>Represents the main metadata object for the routing info. It has either a RouteInfoTemplateGroup or a RouteInfoTemplate</p></td>
</tr>
<tr class="even">
<td><p><strong>RouteInfoTemplateGroup</strong></p></td>
<td><p>This represents a group of RouteInfoTemplate objects.It also designates one of the RouteInfoTemplate objects as the default (<strong>defaultTemplateName</strong>). This can only be defined for Namespaces.</p></td>
</tr>
<tr class="odd">
<td><p><strong>defaultTemplateName</strong></p></td>
<td><p>Identifies the template to be used by default in a RouteInfoTemplateGroup, used for inheritance.</p></td>
</tr>
<tr class="even">
<td><p><strong>RouteInfoTemplate</strong></p></td>
<td><p>This represents therouting rules. It contains 0 or more Data Partitions and 1 or more RouteGroups. It can extend other RouteInfoTemplates using the &quot;<strong>extendsTemplate</strong>&quot; attribute. This can be defined for Namespaces or Services.</p></td>
</tr>
<tr class="odd">
<td><p><strong>RouteInfo</strong></p></td>
<td><p>Thisalso represents therouting rules. It contains 0 or more Data Partitions and 1 or more RouteGroups. It however cannotextend RouteInfoTemplates. This can only be defined for a Service.</p></td>
</tr>
<tr class="even">
<td><p><strong>Partner</strong></p></td>
<td><p>Represents a consumer of Services in the Cloud. Every Service is associated with one or more partners in the Cloud.</p></td>
</tr>
<tr class="odd">
<td><p><strong>DataPartition</strong></p></td>
<td><p>An entity that defines low and high values to define a chunk of data. Used for data affinity based routing. Calling clients pass in a key value, this key value is used to identify a data partition depending upon which defined low and high values it lies within. Example if low = 100 and high = 200 for a data partition called DP1 and low = 201 and high = 300 for a data partition called DP2 and if the calling client sends in a key value of 220, we know its DP2 that qualifies.</p></td>
</tr>
<tr class="even">
<td><p><strong>ListDataPartition</strong></p></td>
<td><p>An entity similar to a regular data partition, but instead uses a list of values to define a chunk of data. For example, a list of markets could be assigned to a particular partition and if the key value passed by the client equals the market, we know this partition qualifies.</p></td>
</tr>
<tr class="odd">
<td><p><strong>RouteGroup</strong></p></td>
<td><p>Logical grouping of Routes. Each Service and Partner combination has one or more RouteGroups defined.</p></td>
</tr>
<tr class="even">
<td><p><strong>Route</strong></p></td>
<td><p>Logical grouping of various RouteOffers for a given DataPartition. A Route may have a location selector to indicate that a specific RouteOffer be picked for routing as compared to other RouteOffers within the Route.</p></td>
</tr>
<tr class="odd">
<td><p><strong>RouteOffer</strong></p></td>
<td><p>This is the end of the routing path where ServiceEndPoints register to be discovered for routing. RouteOffers are sequenced. A fully qualified route path will be routegroup.route.routeOffer. ServiceEndPoints register to be discovered with this fully qualified route path.</p></td>
</tr>
<tr class="even">
<td><p><strong>stickySelectorKey</strong></p></td>
<td><p>This is a string identifier used to select or pin a specific Route.</p></td>
</tr>
<tr class="odd">
<td><p><strong>dataPartitionRef</strong></p></td>
<td><p>This is a string identifier used to select a Route based on where data is for the Service. This is primarily the Route selector for data affinity based routing.</p></td>
</tr>
<tr class="even">
<td><p><strong>routeLocationSelector</strong></p></td>
<td><p>This is a string identifier used to select a Route based on geography proximity of the Service to the calling client. This is primarily the Route selector for geographic affinity based routing.</p></td>
</tr>
</tbody>
</table>

<a id="How-to-DefiningRoutingRulesforaService-external-XMLNamespacesinvolvedinRouteXML"></a>

##### XML Namespacesinvolved in Route XML

The routing entities are defined in two different XML Namespaces as
shown by the sample xmlns attributes and prefixes in the table

below. Entities defined in each are also indicated.

<table>
<thead>
<tr class="header">
<th><p>XML Namespace</p></th>
<th><p>Defined Entities</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>xmlns:dme2= http://aft.att.com/dme2/types</p></td>
<td><p>routeGroups<br />
routeGroup<br />
routeOffer<br />
partner<br />
route<br />
dataPartitions<br />
dataPartitionKeyPath<br />
dataPartition<br />
listDataPartition<br />
dataPartitionRef<br />
routeLocationSelector<br />
stickySelectorKey</p></td>
</tr>
<tr class="even">
<td><p>xmlns:tns= http://scld.att.com/grm/RouteInfoMetaData/v1</p></td>
<td><p>RouteInfoMetaData<br />
RouteInfoTemplateGroup<br />
defaultTemplateName<br />
routeInfoTemplate</p></td>
</tr>
</tbody>
</table>

<a id="How-to-DefiningRoutingRulesforaService-external-Permissionsrequiredtoadd,updateordeleteRouteXML"></a>

##### Permissions required to add, update or delete Route XML

Youmust belong to a Management Group to create, update or delete Route
XML.

Youcan create Route XMLs for Namespaces and Services owned by the
Management Group you belong to.

You can also create Route XMLs for Namespaces and Services owned by
other Management Groups if the other Management Groups (or SOA Cloud
Infrastructure) have explicitly assigned your group “write” permissions
on the Namespaces and Services.

If you do not have permissions, please do any of the following.

Identify the Namespaces and Services you are interested in.

Contact theadministrators of the Management Groups that own the
namespaces and services to add you to the group or if you are part of
another Management Group that does not own the namespaces and services,
request the owner Management Group to assign your group "write"
permissions on the Namespaces and Services you are interested in.

Alternately send an email to[SOA Cloud Non Emergency
Support](mailto:dl-scld-support@att.com) requesting access for the
namespaces and services you are interested in.

<a id="How-to-DefiningRoutingRulesforaService-external-CreatingaRouteXMLataNamespaceLevel"></a>

##### Creating a Route XML at a Namespace Level

<a id="How-to-DefiningRoutingRulesforaService-external-Example1:"></a>

###### Example 1:

The following lists a sample Route XML for the com.att.aft Namespace.

In the sample below we have defined a RouteInfoTemplateGroup with just 1
RouteInfoTemplate called COM\_ATT\_AFT\_DEFAULT and we have set it as
the default template using the defaultTemplateName tag.

The COM\_ATT\_AFT\_DEFAULT template defines 1 route group called
COM\_ATT\_AFT\_DEFAULT\_RG for all partners (denoted by \*). This route
group in turn defines a route called DEFAULT with a route offer also
called DEFAULT.

The below rules when applied to a Service mean that requests coming from
any partner for the Service will be routed to the Service's Endpoints
registered in the DEFAULT route offer.

``` java
<tns:RouteInfoMetaData xmlns:dme2="http://aft.att.com/dme2/types" xmlns:tns="http://scld.att.com/grm/RouteInfoMetaData/v1">
 <tns:RouteInfoTemplateGroup>

    <tns:defaultTemplateName>COM_ATT_AFT_DEFAULT</tns:defaultTemplateName>

    <tns:routeInfoTemplate envContext="LAB" name="COM_ATT_AFT_DEFAULT">
 <dme2:routeGroups>
 <dme2:routeGroup name="COM_ATT_AFT_DEFAULT_RG">
 <dme2:partner>*</dme2:partner>
 <dme2:route name="DEFAULT">
 <dme2:routeOffer name="DEFAULT" sequence="1" active="true"/>
 </dme2:route>
 </dme2:routeGroup>
 </dme2:routeGroups>
 </tns:routeInfoTemplate>

 </tns:RouteInfoTemplateGroup>
</tns:RouteInfoMetaData>
```

<a id="How-to-DefiningRoutingRulesforaService-external-Example2:"></a>

###### Example 2:

The following lists another example of a Route XML for the com.att.aft
Namespace. This one has multiple RouteInfoTemplates. They are the
default one COM\_ATT\_AFT\_DEFAULT as listed in example 1, a template
called ACME\_TEMPLATE and another template called the DOJO\_TEMPLATE.

``` java
<tns:RouteInfoMetaData xmlns:dme2="http://aft.att.com/dme2/types" xmlns:tns="http://scld.att.com/grm/RouteInfoMetaData/v1">
 <tns:RouteInfoTemplateGroup>

 <tns:defaultTemplateName>COM_ATT_AFT_DEFAULT</tns:defaultTemplateName>

 <tns:routeInfoTemplate envContext="LAB" name="COM_ATT_AFT_DEFAULT">
 <dme2:routeGroups>
 <dme2:routeGroup name="COM_ATT_AFT_DEFAULT_RG">
 <dme2:partner>*</dme2:partner>
 <dme2:route name="DEFAULT">
 <dme2:routeOffer name="DEFAULT" sequence="1" active="true"/>
 </dme2:route>
 </dme2:routeGroup>
 </dme2:routeGroups>
 </tns:routeInfoTemplate>

 <tns:routeInfoTemplate envContext="LAB" name="ACME_TEMPLATE">
 <dme2:routeGroups>
 <dme2:routeGroup name="ACME_ONLY">
 <dme2:partner>ACME</dme2:partner>
 <dme2:route name="ACME_PRIMARY">
 <dme2:routeOffer name="PRIMARY" sequence="1" active="true"/>
 </dme2:route>
 </dme2:routeGroup>
 </dme2:routeGroups>
 </tns:routeInfoTemplate>

 <tns:routeInfoTemplate envContext="LAB" name="DOJO_TEMPLATE">
 <dme2:dataPartitions>
 <dme2:dataPartitionKeyPath>/x/y/z</dme2:dataPartitionKeyPath>
 <dme2:dataPartition name="W" low="205977" high="205999"/>
 <dme2:dataPartition name="E" low="205444" high="205555"/>
 <dme2:dataPartition name="MW" low="404707" high="404707"/>
 </dme2:dataPartitions>
 <dme2:routeGroups>
 <dme2:routeGroup name="DOJO_ONLY">
 <dme2:partner>DOJO</dme2:partner>
 <dme2:route name="W">
 <dme2:dataPartitionRef>W</dme2:dataPartitionRef>
 <dme2:routeLocationSelector latitude="33.6" longitude="-86.6" maxDistance="200"/>
 <dme2:routeOffer name="PRIMARY" sequence="1" active="false"/>
 <dme2:routeOffer name="SECONDARY" sequence="2"/>
 </dme2:route>
 <dme2:route name="E">
 <dme2:dataPartitionRef>E</dme2:dataPartitionRef>
 <dme2:routeOffer name="PRIMARY" sequence="1"/>
 <dme2:routeOffer name="SECONDARY" sequence="2"/>
 </dme2:route>
 <dme2:route name="MW">
 <dme2:dataPartitionRef>MW</dme2:dataPartitionRef>
 <dme2:routeOffer name="PRIMARY" sequence="1"/>
 <dme2:routeOffer name="SECONDARY" sequence="2"/>
 </dme2:route>
 </dme2:routeGroup>
 </dme2:routeGroups>
 </tns:routeInfoTemplate>

 </tns:RouteInfoTemplateGroup>
</tns:RouteInfoMetaData>
```

<a id="How-to-DefiningRoutingRulesforaService-external-Example3:"></a>

###### Example 3:

The following sample lists a Route XML for the com.att.aft.child1
Namespace level. It shows how child namespaces can extend RouteInfo
templates from parent namespaces. In this case com.att.aft.child1
templates called ACME\_EXTENDED and DOJO\_EXTENDED extend the
ACME\_TEMPLATE and the DOJO\_TEMPLATE from the parent namespace
com.att.aft using the extendsTemplate attribute.

It also designates the ACME\_EXTENDED template as the default template.

``` java
<tns:RouteInfoMetaData xmlns:dme2="http://aft.att.com/dme2/types" xmlns:tns="http://scld.att.com/grm/RouteInfoMetaData/v1">
 <tns:RouteInfoTemplateGroup>

 <tns:defaultTemplateName>ACME_EXTENDED</tns:defaultTemplateName>

 <tns:routeInfoTemplate envContext="LAB" name="ACME_EXTENDED" extendsTemplate="com.att.aft:ACME_TEMPLATE">
 <dme2:routeGroups>
 <dme2:routeGroup name="ACME_EXTENDED_RG">
 <dme2:partner>*</dme2:partner>
 <dme2:route name="ACME_BAU">
 <dme2:routeOffer name="BAU" sequence="1" active="true"/>
 </dme2:route>
 </dme2:routeGroup>
 </dme2:routeGroups>
 </tns:routeInfoTemplate>

 <tns:routeInfoTemplate envContext="LAB" name="DOJO_EXTENDED" extendsTemplate="com.att.aft:DOJO_TEMPLATE">
 <dme2:routeGroups>
 <dme2:routeGroup name="DOJO_EXTENDED_RG">
 <dme2:partner>*</dme2:partner>
 <dme2:route name="DOJO_BAU">
 <dme2:routeOffer name="BAU" sequence="1" active="true"/>
 </dme2:route>
 </dme2:routeGroup>
 </dme2:routeGroups>
 </tns:routeInfoTemplate>

 </tns:RouteInfoTemplateGroup>
</tns:RouteInfoMetaData>
```

<a id="How-to-DefiningRoutingRulesforaService-external-CreatingaRouteXMLataServiceLevel"></a>

##### Creating a Route XML at a Service Level

<a id="How-to-DefiningRoutingRulesforaService-external-Example1:.1"></a>

###### Example 1:

The following sample lists a Route XML for a service
com.att.aft.TestService1. It does not extend any template from its
parent namespaces. It defines route groups and route offers as indicated
below.

``` java
<routeInfo envContext="LAB" xmlns="http://aft.att.com/dme2/types">
 <routeGroups>

 <routeGroup name="MYPARTNER-RG">
 <partner>MYPARTNER</partner>
 <route name="MYPARTNER_RT">
 <routeOffer name="MYPARTNER_SE" sequence="1" active="true"/>
 </route>
 </routeGroup>

 <routeGroup name="DOJO-RG">
 <partner>DOJO</partner>
 <route name="DOJO_RT">
 <routeOffer name="DOJO_SE" sequence="1" active="true"/>
 </route>
 </routeGroup>

 <routeGroup name="ALL-RG">
 <partner>*</partner>
 <route name="ALL_RT">
 <routeOffer name="DOJO_SE" sequence="1" active="true"/>
 <routeOffer name="MYPARTNER_SE" sequence="1" active="true"/>
 </route>
 </routeGroup>

 </routeGroups>
</routeInfo>
```

<a id="How-to-DefiningRoutingRulesforaService-external-Example2:.1"></a>

###### Example 2:

The following is another sample of a Route XML for the
com.att.aft.TestService1. It shows how a templatefor this service can
extend a template in the parent namespace com.att.aft using the
extendsTemplate attribute.

``` java
<tns:RouteInfoMetaData xmlns:dme2="http://aft.att.com/dme2/types" xmlns:tns="http://scld.att.com/grm/RouteInfoMetaData/v1">

 <tns:RouteInfoTemplate envContext="LAB" name="AW" extendsTemplate="com.att.aft:DOJO_TEMPLATE">

 <dme2:routeGroups>

 <dme2:routeGroup name="DOJO-OTHERS">
 <dme2:partner>*</dme2:partner>
 <dme2:route name="W">
 <dme2:dataPartitionRef>W</dme2:dataPartitionRef>
 <dme2:routeLocationSelector latitude="33.6" longitude="-86.6" maxDistance="200"/>
 <dme2:routeOffer name="PRIMARY" sequence="1" active="false"/>
 <dme2:routeOffer name="SECONDARY" sequence="2"/>
 </dme2:route>
 <dme2:route name="E">
 <dme2:dataPartitionRef>E</dme2:dataPartitionRef>
 <dme2:routeOffer name="PRIMARY" sequence="1"/>
 <dme2:routeOffer name="SECONDARY" sequence="2"/>
 </dme2:route>
 <dme2:route name="MW">
 <dme2:dataPartitionRef>MW</dme2:dataPartitionRef>
 <dme2:routeOffer name="PRIMARY" sequence="1"/>
 <dme2:routeOffer name="SECONDARY" sequence="2"/>
 </dme2:route>
 </dme2:routeGroup>


 </dme2:routeGroups>
 </tns:RouteInfoTemplate>
</tns:RouteInfoMetaData>
```

<a id="How-to-DefiningRoutingRulesforaService-external-RouteXMLInheritance"></a>

##### Route XML Inheritance

Inheritance in Route XMLis the concept whereRoute XML defined in a
parent Namespace can be inherited by achild Service.

By virtue of extending a template, Route XML can be inherited.

<a id="How-to-DefiningRoutingRulesforaService-external-SomeDefinitions:"></a>

###### Some Definitions:

Below are some definitions related to inheritance.

| Term                | Definition                                                                                |
|---------------------|-------------------------------------------------------------------------------------------|
| Route XML           | Route XML currently defined for a Namespace or Service                                    |
| Effective Route XML | Final Route XML for a Service after applying inheritance (is relevant only for a Service) |

<a id="How-to-DefiningRoutingRulesforaService-external-InheritanceScenarios:"></a>

###### Inheritance Scenarios:

> **Scenario 1:**
>
> If a Service does not have a route xml of its own and if Service’s
> namespace hierarchy does not have a route xml defined either, then
> effective route xml defaults to the SOA Cloud Infrastructure defined
> default Route xml as follows.
>
> [Inheritance - Scenario 1 -
> Sample](Inheritance_-_Scenario_1_-_Sample)

> **Scenario 2:**
>
> If a Service has no Route XML, but its parent namespace has Route XML,
> the Service inherits the default RouteInfo template from its closest
> parent namespace that defines a Route xml.
>
> [Inheritance - Scenario 2 -
> Sample](Inheritance_-_Scenario_2_-_Sample)

> **Scenario 3:**
>
> If a Service has a Route XML, but does not extend any RouteInfo
> template from its parent namespace, the Service does not inherit any
> Route XML. Effective Route XML is same as the Route XML defined at the
> Service level.
>
> [Inheritance - Scenario 3 -
> Sample](Inheritance_-_Scenario_3_-_Sample)

> **Scenario 4:**
>
> If a Service has a Route XML and it extends a RouteInfo template from
> a parent namespace, the Service inherits all RouteGroups defined in
> the parent template that it extends. Service also inherits Data
> Partitions defined in the extended template.
>
> [Inheritance - Scenario 4 -
> Sample](Inheritance_-_Scenario_4_-_Sample)

> **Scenario 5:**
>
> A service does not have its own Route XML, but its namespace hierarchy
> defines Route XMLs at multiple levels where its immediate parent
> namespace has a Route XML that extends from its immediate parent. In
> this case Service inherits Route XML as defined in its immediate
> parent. It also inherits from the grand parent because its parent
> inherited from the grand parent. This demonstrated multi- hierarchical
> inheritance.
>
> [Inheritance - Scenario 5 -
> Sample](Inheritance_-_Scenario_5_-_Sample)

<a id="How-to-DefiningRoutingRulesforaService-external-InheritanceNotes:"></a>

###### Inheritance Notes:

Data Partitions cannot be overridden.  
RouteGroups defined in a parent template that is extended cannot be
overridden.  
A RouteInfo template can extend from only 1 parent RouteInfo template
(cannot extend multiple) , but it can extend a parent, and the parent
can extend another and so on.  
A Service can only define 1 RouteInfo Template and can only extend from
1 parent RouteInfo Template.  
Namespaces can define multiple RouteInfo templates and each can extend
from a different RouteInfo Template.

<a id="How-to-DefiningRoutingRulesforaService-external-HowRoutingworks"></a>

#### How Routing works

<a id="How-to-DefiningRoutingRulesforaService-external-Logicalgroupingofhosts"></a>

##### Logical grouping of hosts

ServiceProvider decides on node instances to be serving specific partner
and logical grouping of requests.

E.g,

-   com.att.aft.DME2EchoService serving MYPARTNER partner client
    requests based on data affinity.
-   myprodnode1.mo.sbc.com, myprodnode2.mo.sbc.com is assigned to serve
    NPANXX requests ranging205444 through 205555.

<a id="How-to-DefiningRoutingRulesforaService-external-Definerouteinfo"></a>

##### Define routeinfo

ServiceProvider configures a routeInfo xml definition as shown below for
com.att.aft.DME2EchoService using GRM GUI.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<routeInfo serviceName="com.att.aft.DME2EchoService" serviceVersion="1.0.0" envContext="PROD" xmlns="http://aft.att.com/dme2/types">

    <dataPartitionKeyPath>/x/y/z</dataPartitionKeyPath>

    <dataPartitions>
        <dataPartition name="SE" low="205977" high="205999"/>
        <dataPartition name="E" low="205444" high="205555"/>
        <dataPartition name="ATL" low="404707" high="404707"/>
    </dataPartitions>
    <routeGroup name="MYPARTNER">
            <partner>MYPARTNER</partner>
            <route name="SE">
                <dataPartitionRef>SE</dataPartitionRef>
                <routeOffer name="MYPARTNER_SE" sequence="1" active="true"/>
            </route>
            <route name="E">
                <dataPartitionRef>E</dataPartitionRef>
                <routeOffer name="MYPARTNER_E" sequence="2" active="true"/>
            </route>
            <route name="ATL">
                <dataPartitionRef>MW</dataPartitionRef>
                <routeOffer name="PRIMARY_ATL" sequence="1" active="true"/>
                <routeOffer name="SECONDARY_ATL" sequence="3" active="true"/>
            </route>
         </routeGroup>
</routeInfo>
```

<a id="How-to-DefiningRoutingRulesforaService-external-Startserviceproviderinstancewithassignedrouteoffer"></a>

##### Start service provider instance with assigned route offer

ServiceProvider configures com.att.aft.DME2EchoService on
myprodnode1.mo.sbc.com, myprodnode2.mo.sbc.com to run with MYPARTNER\_E.

<a id="How-to-DefiningRoutingRulesforaService-external-Howdoespartnerresolvespecificinstances"></a>

##### How does partner resolve specific instances

Client partner should utilize either Routing Gateway or DME2 API in
order to route the requests to specific instances started above. The
below DME2SEARCH allows partner to resolve endpoints via dataContext and
partner information.

http://DME2SEARCH/service=com.att.aft.DME2EchoService/version=1.0/envContext=PROD/dataContext=205452/partner=MYPARTNER

Based on the above input and routing configuration fetched from SOA
Cloud repository, DME2 Client API can resolve the endpoints assigned
with MYPARTNER\_E and use them as primary endpoints to send the request.

**Note: If the routeInfo is configured to use dataPartition, then
DME2SEARCH requires both dataContext and partner information**

<a id="How-to-DefiningRoutingRulesforaService-external-Samplerouteinfoforpartneraffinitybasedrouting"></a>

### Sample routeinfo for partner affinity based routing

ServiceProviders grouping the instances, based on logical partner names
can define the routeInfo with just partner information as shown below.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<routeInfo serviceName="com.att.aft.DME2EchoService" serviceVersion="*" envContext="PROD" xmlns="http://aft.att.com/dme2/types">

    <routeGroup name="MYPARTNER">
            <partner>MYPARTNER</partner>
            <route name="SE">
                <routeOffer name="MYPARTNER_SE" sequence="1" active="true"/>
            </route>
            <route name="E">
                <routeOffer name="MYPARTNER_E" sequence="2" active="true"/>
            </route>
            <route name="ATL">
                <routeOffer name="PRIMARY_ATL" sequence="1" active="true"/>
                <routeOffer name="SECONDARY_ATL" sequence="3" active="true"/>
            </route>
         </routeGroup>
       <routeGroup name="DOJO">
            <partner>DOJO</partner>
            <route name="DEFAULT">
                <routeOffer name="DOJO_SE" sequence="7" active="true"/>
            </route>
       </routeGroup>
       <routeGroup name="BAU">
            <partner>*</partner>
            <route name="SE">
                <routeOffer name="BAU_SE" sequence="1" active="true"/>
            </route>
            <route name="E">
                <routeOffer name="PRIMARY_E" sequence="2" active="true"/>
                <routeOffer name="SECONDARY_E" sequence="1" active="true"/>
            </route>
            <route name="ATL">
                <routeOffer name="BAU_ATL" sequence="1" active="true"/>
            </route>
         </routeGroup>
</routeInfo>
```

As shown in above sample,

-   ServiceName will have to match the exact service definition name
    under which the routeInfo will be saved
-   ServiceVersion can be a specific value with major.minor.patch info (
    e.g, 48.1.52 ) or major.minor ( e.g, 48.1 ) or major ( e.g, 48 ) or
    "\*" ( represents routeInfo applies for all version of the service).
-   The envContext associates the routeInfo with a specific environment
    of the service and it should be noted that a separate routeInfo is
    required to manage service routing for each environment.
-   Multiple partner specific route groups can be defined to assign
    different nodes/route offers serving different clients.

<!-- -->

-   Each route can define multiple route offer and sequence in it that
    defines the primary service provider instances. The numbering
    sequence is utilized by Gateway/DME2 API's for routing requests to
    the instances behind the highest priority first. If the primary
    sequence instances fail to connect or throw failover for some
    internal reasons, then requests are routed to other sequences in the
    order defined.
-   Each routeOffer can be dynamically turned on and off , thus allowing
    the service provider to take routeOffer specific nodes offline
    transparently if required.

<a id="How-to-DefiningRoutingRulesforaService-external-Samplerouteinfoforlistdatapartitionrouting"></a>

### Sample routeinfo for list data partition routing

Using the xml from our previous example, we can add in list data
partition routing.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<routeInfo serviceName="com.att.aft.DME2EchoService" serviceVersion="*" envContext="PROD" xmlns="http://aft.att.com/dme2/types">
         <dataPartitions>
        <dataPartitionKeyPath>xyz</dataPartitionKeyPath>
        <listDataPartition name="LISTPARTITION">
            <value>LISTVALUE1</value>
            <value>LISTVALUE2</value>
            <value>LISTVALUE3</value>
        </listDataPartition>
    </dataPartitions>
    <routeGroup name="MYPARTNER">
            <partner>MYPARTNER</partner>
            <route name="SE">
                                    <dataPartitionRef>LISTPARTITION</dataPartitionRef>
                     <routeOffer name="MYPARTNER_SE" sequence="1" active="true"/>
            </route>
            <route name="E">
                <routeOffer name="MYPARTNER_E" sequence="2" active="true"/>
            </route>
            <route name="ATL">
                <routeOffer name="PRIMARY_ATL" sequence="1" active="true"/>
                <routeOffer name="SECONDARY_ATL" sequence="3" active="true"/>
            </route>
         </routeGroup>
       <routeGroup name="DOJO">
            <partner>DOJO</partner>
            <route name="DEFAULT">
                <routeOffer name="DOJO_SE" sequence="7" active="true"/>
            </route>
       </routeGroup>
       <routeGroup name="BAU">
            <partner>*</partner>
            <route name="SE">
                <routeOffer name="BAU_SE" sequence="1" active="true"/>
            </route>
            <route name="E">
                <routeOffer name="PRIMARY_E" sequence="2" active="true"/>
                <routeOffer name="SECONDARY_E" sequence="1" active="true"/>
            </route>
            <route name="ATL">
                <routeOffer name="BAU_ATL" sequence="1" active="true"/>
            </route>
         </routeGroup>
</routeInfo>
```

As shown in above sample, if the dataContext sent passed in equals one
of the list values, and the partner is MYPARTNER, route offer
MYPARTNER\_SE will be chosen.

<a id="How-to-DefiningRoutingRulesforaService-external-RegeneratingRouteXML"></a>

### Regenerating Route XML

In the rare case the route xml is not generated properly, or is missing
from GRM. One can easily regenerate a route xml for a specific service
using the following steps:

<a id="How-to-DefiningRoutingRulesforaService-external-Step1-LogontoGRMCLI"></a>

#### Step 1 - Log on to GRMCLI

Log into GRMCLI on the same platform of the service.

<a id="How-to-DefiningRoutingRulesforaService-external-Step2-TypetheFollowingCommands"></a>

#### Step 2 - Type the Following Commands

``` java
routeinfo geneffective -e [ENV] -sn [SERVICE NAME]
```

<a id="How-to-DefiningRoutingRulesforaService-external-Step3-VerifytheRouteXMLisRegenerated"></a>

#### Step 3 - Verify the Route XML is Regenerated

Verify from GRM GUI or other means that the route xml is regenerated.

<a id="How-to-DefiningRoutingRulesforaService-external-Routing-Algorithm-HighLevelFlow"></a>

### [Routing - Algorithm - High Level Flow](Routing_-_Algorithm_-_High_Level_Flow)

## Attachments:

![](images/icons/bullet_blue.gif)
[Route\_Schema3.jpg](attachments/806595926/806595920.jpg) (image/jpeg)  
