# Inheritance - Scenario 3 - Sample

#### com.att.aft namespace – has Route XML as defined in Case 2

#### com.att.aft.TestService3 - has its own Route XML but does not extend any RouteInfo templates from parents

#### Route XML for com.att.aft.TestService3 is as follows.

``` java
 <routeInfo envContext="LAB" serviceName="com.att.aft.TestService3" xmlns="http://aft.att.com/dme2/types">
 <routeGroups>
 <routeGroup name="whatever">
 <partner>*</partner>
 <route name="DEFAULT">
 <stickySelectorKey>U97_IFSQ22</stickySelectorKey>
 <routeOffer name="BAU" sequence="1" allowDynamicStickiness="true" active="true"/>
 <routeOffer name="ro3" sequence="1" active="true"/>
 <routeOffer name="ro1" sequence="1" active="true"/>
 </route>
 </routeGroup>
 </routeGroups>
</routeInfo>
```

#### Effective Route XML for com.att.aft.TestService3 is as follows.

Same as Service Level Route XML above.

#### Inheritance Notes :

In this case Service does not inherit any Route XML.

Effective Route XML is same as the Route XML defined at the Service
level.
