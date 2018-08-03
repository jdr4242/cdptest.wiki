# Inheritance - Scenario 1 - Sample

#### com.att.aft.TestService1 – has NO Route XML

#### Parent Namespaces com, com.att, com.att.aft – have NO Route XML

#### Effective Route XML for com.att.aft.TestService1 is as follows.

``` java
<routeInfo xmlns="http://aft.att.com/dme2/types"> 
<routeGroups>
<routeGroup name="DEFAULT">
 <partner>*</partner>
 <route name="DEFAULT">
 <routeOffer name="DEFAULT" sequence="1" active="true" />
 </route>
 </routeGroup>
</routeGroups>
</routeInfo>
```

#### Inheritance Notes :

If a Service does not have a route xml of its own and if Service’s
namespace hierarchy does not have a route xml defined, then effective
route xml defaults to the INFRA defined default route xml as above.
