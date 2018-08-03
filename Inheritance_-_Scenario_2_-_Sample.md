# Inheritance - Scenario 2 - Sample

#### Namespace com.att.aft – has Route XML

#### com.att.aft.TestService2 – has NO Route XML

#### Route XML for com.att.aft namespace is as follows.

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

#### Effective Route XML for com.att.aft.TestService2 is as follows.

``` java
<routeInfo envContext="LAB" xmlns:ns2="http://scld.att.com/grm/RouteInfoMetaData/v1" xmlns="http://aft.att.com/dme2/types">
<routeGroups>
  <routeGroup name="COM_ATT_AFT_DEFAULT_RG">
    <partner>*</partner>
    <route name="DEFAULT">
      <routeOffer name="DEFAULT" sequence="1" active="true"/>
    </route>
 </routeGroup>
</routeGroups>
</routeInfo>
```

#### Inheritance Notes :

A Service inherits the default RouteInfo template from its closest
parent namespace that defines a route xml. For example, if there was a
Route XML at com.att level and another Route XML at com.att.aft level,
Service would inherit from the one at the com.att.aft level
