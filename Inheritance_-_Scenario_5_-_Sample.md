# Inheritance - Scenario 5 - Sample

##### com.att.aft Namespace - has Route XML

##### com.att.aft.crtest Namespace - has Route XML and extends from the com.att.aft Namespace

##### com.att.aft.crtest.TestService5 - has no Route XML on its own.

##### Route XML for the com.att.aft namespace is as follows:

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

##### Route XML at the com.att.aft.crtest namespace is as follows. Note that the two RouteInfo templates defined here extend from the RouteInfo templates from the com.att.aft namespace. And also note that the ACME\_EXTENDED template has been designated as the default.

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

##### The Effective Route XML for the com.att.aft.crtest.TestService5 is as follows. Note that it has inherited from its nearest parent namespace in accordance with what was identified as default. Note also that it has inherited from the grand parent namespace as well because the parent namespace inherited from the grand parent.

``` java
 <routeInfo envContext="LAB" xmlns:ns2="http://scld.att.com/grm/RouteInfoMetaData/v1" xmlns="http://aft.att.com/dme2/types">
 <routeGroups>
 <routeGroup name="ACME_ONLY">
 <partner>ACME</partner>
 <route name="ACME_PRIMARY">
 <routeOffer name="PRIMARY" sequence="1" active="true"/>
 </route>
 </routeGroup>
 <routeGroup name="ACME_EXTENDED_RG">
 <partner>*</partner>
 <route name="ACME_BAU">
 <routeOffer name="BAU" sequence="1" active="true"/>
 </route>
 </routeGroup>
 </routeGroups>
</routeInfo>
```

##### Inheritance Notes:

**This scenario demonstrates a Service inheriting from its immediate
parent, and the immediate parent inheriting from its immediate parent.**
