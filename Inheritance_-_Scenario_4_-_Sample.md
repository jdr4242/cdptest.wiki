# Inheritance - Scenario 4 - Sample

#### Namespace com.att.aft – has Route XML

#### com.att.aft.TestService4 - has Route XML and extends a RouteInfo template from parent namespace com.att.aft

#### Route XML for namespace com.att.aft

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

``` java
```

#### Route XML for com.att.aft.TestService4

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

#### Effective Route XML for com.att.aft.TestService4

``` java
 <routeInfo envContext="LAB" xmlns:ns2="http://scld.att.com/grm/RouteInfoMetaData/v1" xmlns="http://aft.att.com/dme2/types">
 <dataPartitions>
 <dataPartitionKeyPath>/x/y/z</dataPartitionKeyPath>
 <dataPartition name="W" low="205977" high="205999"/>
 <dataPartition name="E" low="205444" high="205555"/>
 <dataPartition name="MW" low="404707" high="404707"/>
 </dataPartitions>
 <routeGroups>
 <routeGroup name="DOJO_ONLY">
 <partner>DOJO</partner>
 <route name="W">
 <dataPartitionRef>W</dataPartitionRef>
 <routeLocationSelector latitude="33.6" longitude="-86.6" maxDistance="200.0"/>
 <routeOffer name="PRIMARY" sequence="1" active="false"/>
 <routeOffer name="SECONDARY" sequence="2"/>
 </route>
 <route name="E">
 <dataPartitionRef>E</dataPartitionRef>
 <routeOffer name="PRIMARY" sequence="1"/>
 <routeOffer name="SECONDARY" sequence="2"/>
 </route>
 <route name="MW">
 <dataPartitionRef>MW</dataPartitionRef>
 <routeOffer name="PRIMARY" sequence="1"/>
 <routeOffer name="SECONDARY" sequence="2"/>
 </route>
 </routeGroup>
 <routeGroup name="DOJO-OTHERS">
 <partner>*</partner>
 <route name="W">
 <dataPartitionRef>W</dataPartitionRef>
 <routeLocationSelector latitude="33.6" longitude="-86.6" maxDistance="200.0"/>
 <routeOffer name="PRIMARY" sequence="1" active="false"/>
 <routeOffer name="SECONDARY" sequence="2"/>
 </route>
 <route name="E">
 <dataPartitionRef>E</dataPartitionRef>
 <routeOffer name="PRIMARY" sequence="1"/>
 <routeOffer name="SECONDARY" sequence="2"/>
 </route>
 <route name="MW">
 <dataPartitionRef>MW</dataPartitionRef>
 <routeOffer name="PRIMARY" sequence="1"/>
 <routeOffer name="SECONDARY" sequence="2"/>
 </route>
 </routeGroup>
 </routeGroups>
</routeInfo>


```

#### Inheritance Notes :

In this case Service inherits all RouteGroups defined in the parent
template that it extends.

Service also inherits Data Partitions defined in the extended template.
