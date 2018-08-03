# Contract Testing User Guide

-   [Introduction](#ContractTestingUserGuide-external-Introduction)
-   [Goal &
    Objective](#ContractTestingUserGuide-external-Goal&Objective)
-   [Intended
    Audience](#ContractTestingUserGuide-external-IntendedAudience)
-   [Contract Test
    Overview](#ContractTestingUserGuide-external-ContractTestOverview)
    -   [What is a
        Contract?](#ContractTestingUserGuide-external-WhatisaContract?)
    -   [Contract
        Characteristics:](#ContractTestingUserGuide-external-ContractCharacteristics:)
    -   [What is Contract
        Testing?](#ContractTestingUserGuide-external-WhatisContractTesting?)
    -   [Contract Test
        Entities:](#ContractTestingUserGuide-external-ContractTestEntities:)
-   [Pact Framework](#ContractTestingUserGuide-external-PactFramework)
    -   [What is Pact?](#ContractTestingUserGuide-external-WhatisPact?)
    -   [How does Pact
        work?](#ContractTestingUserGuide-external-HowdoesPactwork?)
    -   [Does pact support rest based
        service?](#ContractTestingUserGuide-external-Doespactsupportrestbasedservice?)
    -   [Does pact support SOAP based
        service?](#ContractTestingUserGuide-external-DoespactsupportSOAPbasedservice?)
    -   [What languages does Pact framework
        support?](#ContractTestingUserGuide-external-WhatlanguagesdoesPactframeworksupport?)
-   [PACT File
    Attributes](#ContractTestingUserGuide-external-PACTFileAttributes)
    -   [What is the naming conversion to be followed for Pact
        file?](#ContractTestingUserGuide-external-WhatisthenamingconversiontobefollowedforPactfile?)
-   [What is the versioning strategy for Pact
    file?](#ContractTestingUserGuide-external-WhatistheversioningstrategyforPactfile?)
    -   [What is the tagging strategy for Pact
        file?](#ContractTestingUserGuide-external-WhatisthetaggingstrategyforPactfile?)
    -   [How to tag the pact
        file?](#ContractTestingUserGuide-external-Howtotagthepactfile?)
    -   [How to retrieve pact file with specific
        tag?](#ContractTestingUserGuide-external-Howtoretrievepactfilewithspecifictag?)
-   [Contact Test Execution from ECO
    Portal](#ContractTestingUserGuide-external-ContactTestExecutionfromECOPortal)
    -   [Is Pact Framework Integrated with Eco
        Framework?](#ContractTestingUserGuide-external-IsPactFrameworkIntegratedwithEcoFramework?)
    -   [How do I know whether AJSC6 seed has pact framework included or
        not?](#ContractTestingUserGuide-external-HowdoIknowwhetherAJSC6seedhaspactframeworkincludedornot?)
-   [ECO Portal Parameter
    Configuration](#ContractTestingUserGuide-external-ECOPortalParameterConfiguration)
    -   [For Provider
        microService(s)](#ContractTestingUserGuide-external-ForProvidermicroService(s))
    -   [For Consumer
        microService(s)](#ContractTestingUserGuide-external-ForConsumermicroService(s))
-   [Contract Test using Pact Framework Across Eco
    Pipeline](#ContractTestingUserGuide-external-ContractTestusingPactFrameworkAcrossEcoPipeline)
    -   [What Pre-requisites/ Access are
        needed?](#ContractTestingUserGuide-external-WhatPre-requisites/Accessareneeded?)
    -   [How to Implement Pact Framework in Java based application
        across
        Pipeline?](#ContractTestingUserGuide-external-HowtoImplementPactFrameworkinJavabasedapplicationacrossPipeline?)
    -   [Consumer End](#ContractTestingUserGuide-external-ConsumerEnd)
-   [Guide for Writing Contract
    Test](#ContractTestingUserGuide-external-GuideforWritingContractTest)
    -   [How to write contract test for Get
        method?](#ContractTestingUserGuide-external-HowtowritecontracttestforGetmethod?)
    -   [How to write contract test for Get Request with Query
        Parameter?](#ContractTestingUserGuide-external-HowtowritecontracttestforGetRequestwithQueryParameter?)
    -   [How to write contract test for Post
        Method?](#ContractTestingUserGuide-external-HowtowritecontracttestforPostMethod?)
    -   [How to write contract test for Multiple
        API?](#ContractTestingUserGuide-external-HowtowritecontracttestforMultipleAPI?)
    -   [Does pact looks for exact value in the
        response?](#ContractTestingUserGuide-external-Doespactlooksforexactvalueintheresponse?)
    -   [How to force the pact to look for exact
        value?](#ContractTestingUserGuide-external-Howtoforcethepacttolookforexactvalue?)
    -   [Available Matching
        methods](#ContractTestingUserGuide-external-AvailableMatchingmethods)
    -   [Does Pact framework support Regular expression for
        matching?](#ContractTestingUserGuide-external-DoesPactframeworksupportRegularexpressionformatching?)
    -   [How do you perform Matching on
        paths?](#ContractTestingUserGuide-external-HowdoyouperformMatchingonpaths?)
    -   [How to match on query
        parameters?](#ContractTestingUserGuide-external-Howtomatchonqueryparameters?)
    -   [How to write contract test for Pact
        XML?](#ContractTestingUserGuide-external-HowtowritecontracttestforPactXML?)
    -   [Is there any limitation of Pact
        XML?](#ContractTestingUserGuide-external-IsthereanylimitationofPactXML?)
-   [Miscellaneous Attributes of
    Pact](#ContractTestingUserGuide-external-MiscellaneousAttributesofPact)
    -   [What is Provider
        States?](#ContractTestingUserGuide-external-WhatisProviderStates?)
    -   [How to Specify Provider States in contract
        file?](#ContractTestingUserGuide-external-HowtoSpecifyProviderStatesincontractfile?)
-   [How to execute pact contract Test on Developer box before
    deployment?](#ContractTestingUserGuide-external-HowtoexecutepactcontractTestonDeveloperboxbeforedeployment?)
    -   [Pact Broker
        Configuration](#ContractTestingUserGuide-external-PactBrokerConfiguration)
        -   [Where to specify the pact Broker information to upload
            (publish) pact
            files?](#ContractTestingUserGuide-external-WheretospecifythepactBrokerinformationtoupload(publish)pactfiles?)
        -   [Where to specify the pact Broker information to download
            the pact
            files?](#ContractTestingUserGuide-external-WheretospecifythepactBrokerinformationtodownloadthepactfiles?)
        -   [AAF Authentication and
            Authorization](#ContractTestingUserGuide-external-AAFAuthenticationandAuthorization)
    -   [Pact Contract Test
        Creation](#ContractTestingUserGuide-external-PactContractTestCreation)
    -   [Pact Contract Test
        Execution](#ContractTestingUserGuide-external-PactContractTestExecution)
        -   [Consumer
            End](#ContractTestingUserGuide-external-ConsumerEnd.1)
        -   [Provider
            End](#ContractTestingUserGuide-external-ProviderEnd)
    -   [Pact Verify in Development
        Box](#ContractTestingUserGuide-external-PactVerifyinDevelopmentBox)
-   [Appendix](#ContractTestingUserGuide-external-Appendix)
    -   [How do I include the pact framework in my
        project?](#ContractTestingUserGuide-external-HowdoIincludethepactframeworkinmyproject?)
    -   [Publishing to an authenticated pact
        broker](#ContractTestingUserGuide-external-Publishingtoanauthenticatedpactbroker)
    -   [Verifying pacts from an authenticated pact
        broker](#ContractTestingUserGuide-external-Verifyingpactsfromanauthenticatedpactbroker)

****

<a id="ContractTestingUserGuide-external-Introduction"></a>

# **Introduction**

------------------------------------------------------------------------

As part of the microService Testing Strategy each microService will be
verified & validated using different types of testing approach at each
phase. The intent and coverage for each type of testing approach is
different from other with holistic goal to ensure minimum defect leakage
to production.

With the decomposition of monolithic application into granular
microService the approach towards testing of each microService needed a
shift in the paradigm concentrating more on the early defect detection
or shift left approach and resolving interaction and dependencies
between individual microService from within and from external
application. With that intent in mind and in order to ensure appropriate
backward compatibility when interacting with other microService contract
testing evolved as a primary component into the microService testing
strategy.

This document encompasses the details on contract testing and its
approaches intended solely for users who will be involved in performing
contract test.

<a id="ContractTestingUserGuide-external-Goal&amp;Objective"></a>

# **Goal & Objective**

------------------------------------------------------------------------

The main objective of creating the document are listed below for
reference.

-   Acts as a one stop document for developers / testers to understand
    the concept of contract testing and to use as reference for
    performing Contract Test
-   Provides detailed step-by-step approach a developer / tester need to
    take in order to ensure he or she is able to configure the framework
    required to perform contract test
-   Includes sample test cases for some ideal scenarios which can be
    used as a reference to get an idea on the approach towards creating
    Contract test cases
-   Refers to the definition and explanation of different terminologies
    used for certain framework implemented for contract testing
-   Covers both “what” and “how” part of the contract testing along with
    instructions on specific configuration including code snippets to be
    copy pasted “as is”

<a id="ContractTestingUserGuide-external-IntendedAudience"></a>

# **Intended Audience**

------------------------------------------------------------------------

This document is mainly intended for the following audience.

-   microService Developer
-   Software Development Engineer in Test (SDET)

Hence the content of the document is created with default skill
consideration for the both the roles.

<a id="ContractTestingUserGuide-external-ContractTestOverview"></a>

# **Contract Test Overview**

------------------------------------------------------------------------

<a id="ContractTestingUserGuide-external-WhatisaContract?"></a>

## **What is a Contract?**

A Contract is a collection of agreements between a client (Consumer) and
an API (Provider) that describes the interactions that can take place
between them.

<a id="ContractTestingUserGuide-external-ContractCharacteristics:"></a>

## **Contract Characteristics:** 

-   In order for the contract to be created we need collaboration
    between Client (Consumer) and API (Provider)
-   Contracts are generally driven by Consumer and are validated at
    Provider end
-   Consumer-Driven Contracts are a pattern for evolving services. A
    discussion is required between the Consumer and Provider wherein the
    expectations on the contract is sorted out
-   Every time there is a new interaction required between the Consumer
    and the Provider both need to collaborate and a new contract is
    generated
-   All of these contracts are shared with the Provider so they gain
    insight into the obligations they must fulfill for each individual
    client and perform the validation

<a id="ContractTestingUserGuide-external-WhatisContractTesting?"></a>

## **What is Contract Testing?**

Validation between Provider and Consumer to ensure that there is a
proper interaction between both entities and the terms of the contract
are fulfilled.

-   Testing a service in isolation is easier, faster, more reliable
-   Easy to run locally – so we do
-   No dependency setup
-   Eliminates non-determinism
-   Code -&gt; Test -&gt; Deploy
-   Puts pressure back on good design
-   Ensure backward compatibility in case of multiple microServices
-   Early defect detection/ Shift left mechanism

<a id="ContractTestingUserGuide-external-ContractTestEntities:"></a>

## **Contract Test Entities:**

**Consumer:** In microService world, a Consumer is a receiver of a
service or in other words one who consumes the service from other
microService/s. In technical term, a Consumer initiates a HTTP request
to another component to fulfill a particular need.

**Provider:** In microService world, a Provider is a giver of a service
or in other words one who provides the service to one or more Consumers.
In technical Term, a Provider is a server that responds to an HTTP
request from another component in order to fulfill a Consumer need.

**Contract:** Contract (Pact) is an agreement between Consumer &
Provider for a certain interaction which will contain the request and
response captured in Json format referred as pact file for exchange
between both.

**Pact Broker**: Pact broker is the intermediate non- microService
entity who acts as a bridge between Consumer and Provider for transfer
of contracts in the form of Pact files (currently only JSON format
supported). It is a repository to store pact files (contract) which in
turn gets downloaded by Provider to perform verification. ( More details
in later section)

Relationship diagram between different entities of Contract Test is
depicted in the fig below.

![](attachments/806595995/806595971.png)

<a id="ContractTestingUserGuide-external-PactFramework"></a>

# **Pact Framework**

------------------------------------------------------------------------

<a id="ContractTestingUserGuide-external-WhatisPact?"></a>

## **What is Pact?**

Pactis a testing tool that guarantees that`Contracts`between Consumers
and Providers are satisfied.

<a id="ContractTestingUserGuide-external-HowdoesPactwork?"></a>

## **How does Pact work?**

-   Junit test written to replicate the contract or agreement between
    consumer and provider
-   Expectation from consumer side are set up on a mock service Provider
    to verify the consumer
-   When the tests executes, the mock service returns the expected
    responses. The requests and their expected responses, are then
    recorded in a “pact” file in Json format.
-   The requests in the pact file are later re-executed against the
    Provider, and the actual responses are checked to make sure they
    match the expected responses.

![](attachments/806595995/806595972.png)

<a id="ContractTestingUserGuide-external-Doespactsupportrestbasedservice?"></a>

## **Does pact support rest based service?**

Yes - Pact Supports Rest based microServices.

<a id="ContractTestingUserGuide-external-DoespactsupportSOAPbasedservice?"></a>

## **Does pact support SOAP based service?**

NO - Pact supports only Rest based microServices at this time.

<a id="ContractTestingUserGuide-external-WhatlanguagesdoesPactframeworksupport?"></a>

## **What languages does Pact framework support?**

At this time, Pact framework (within AT&T) support is for Java based
microServices only.

<a id="ContractTestingUserGuide-external-PACTFileAttributes"></a>

# **PACT File Attributes**

------------------------------------------------------------------------

<a id="ContractTestingUserGuide-external-WhatisthenamingconversiontobefollowedforPactfile?"></a>

## **What is the naming conversion to be followed for Pact file?**

Default name for the pact file is “**Consumer-Provider.json”**. However
for easy traceability and identification purpose and to maintain
consistency, following naming convention is recommended to be followed
by all project team. This will help maintaining a unique name for all
pact files created.

The recommended naming convention for the pact file is

**“Consumer\_Provider\_Domain\_mS
Name\_TestCaseNumber\_Version\_abbreviation\_Any 20 length character
(optional) . json”**

**Example**: For a certain contract where

**Consumer Name**: CSI

**Provider Name**: Telegence

**Domain Name**: Porting

**mS Name** : AddPort

**Test case**: Ts1

**Version**: 1.0

**Abbreviation**: AP

**Any 20 length character:** port2linesHappyFlow

Name for the pact file will be as follows

“**CSI\_TELEGENCE\_Porting\_AddPort\_TS1\_1.0\_AP\_port2linesHappyFlow.json**"

**How to rename the pact files?**

Rename the files after the tests run (using a **@AfterClass annotated
method**)

![](attachments/806595995/806595973.png)

<a id="ContractTestingUserGuide-external-WhatistheversioningstrategyforPactfile?"></a>

# **What is the versioning** **strategy** **for Pact file?**

Pact file uses the project version by default. If the project version
has any literals like SNAPSHOT, it will not accept the version.

**Acceptable version**

    <version>0.0.1 </version>

  

**Not Acceptable version**

    <version>0.0.1-SNAPSHOT</version>

  

However default version of the pact files can be overridden in pact
([au.com](http://au.com/).dius) plugin tag as shown in the below example

**![](attachments/806595995/806595974.png)**

<a id="ContractTestingUserGuide-external-WhatisthetaggingstrategyforPactfile?"></a>

## **What is the tagging** **strategy** **for Pact file?**

The pact file can be tagged as DEV, TEST and PROD based on the version.
This can be done only in Pact broker.

<a id="ContractTestingUserGuide-external-Howtotagthepactfile?"></a>

## **How to tag the pact file?**

The following configuration required on Consumer side POM file to tag
the PACT while publishing to Pact Broker

![](attachments/806595995/806595975.png)

<a id="ContractTestingUserGuide-external-Howtoretrievepactfilewithspecifictag?"></a>

## **How to retrieve pact file with specific tag?**

The following annotation is required to be added in Junit test case on
the Provider side in order to retrieve the tagged PACT

     @PactBroker (host="pactbroker", port = "80", tags = {"latest", "dev", "prod"})

  

**What is the project scaffolding / package structure to store the pact
Junit Testing (AJSC6)?**

1.  Create mockito file
    under *src/test/java/*com/att/xxx*/&lt;&lt;*servicePackage*&gt;&gt;/componenttest/mockito*
2.  Create pact contract file
    under *src/test/java/*com/att/xxx*/&lt;&lt;*servicePackage*&gt;&gt;/contracttest/pact*
3.  Create junit test case
    under *src/test/java/*com/att/xxx*/&lt;&lt;servicePackage&gt;&gt;/unittest/service*  
    *  
    *

**Note**: The files should not end with “Test” however can end with
“Pact”

![](attachments/806595995/806595976.png)

**Note**: com/att/xxx is the root test package (Usually the namespace)

  

**What is the project scaffolding / package structure to store the pact
Junit Testing (AJSC7)?**

1.  Create mockito file under
    *Testmodule/src/test/java/*com/att/xxx*/&lt;&lt;*servicePackage*&gt;&gt;/componenttest/mockito*
2.  Create pact contract file
    under *Testmodule/src/test/java/*com/att/xxx*/&lt;&lt;*servicePackage*&gt;&gt;/pact*
3.  Create junit test case under
    *service/src/test/java/*com/att/xxx*/&lt;&lt;servicePackage&gt;&gt;/unittest/service*  
    *  
    *

**Note**: The files should not end with “Test” however can end with
“Pact”

![](attachments/806595995/806595977.png)

<a id="ContractTestingUserGuide-external-ContactTestExecutionfromECOPortal"></a>

# **Contact Test Execution from ECO Portal**

------------------------------------------------------------------------

<a id="ContractTestingUserGuide-external-IsPactFrameworkIntegratedwithEcoFramework?"></a>

## **Is Pact Framework Integrated with Eco Framework?**

Current Version of AJSC (6) does not have pact framework integrated with
it. The new version of AJSC (6) seed rolled out post June, will have the
pact seed integrated in it.

<a id="ContractTestingUserGuide-external-HowdoIknowwhetherAJSC6seedhaspactframeworkincludedornot?"></a>

## **How do I** **know** **whether AJSC6 seed has pact framework included or not?**

The POM file should have following dependency and plug-in with for pact
framework.

    <groupId>au.com.dius</groupId> 

If this dependency is absent, then seed doesn’t have pact framework
included.

<a id="ContractTestingUserGuide-external-ECOPortalParameterConfiguration"></a>

# **ECO Portal Parameter Configuration**

------------------------------------------------------------------------

<a id="ContractTestingUserGuide-external-ForProvidermicroService(s)"></a>

## For Provider microService(s)

The following 3 deployment which needs to be configured in eco
deployment pipeline are listed below

1.  **Phase = Build** **![](attachments/806595995/806595978.png)  
      
    **
2.  **Phase = Deploy**  
    **![](attachments/806595995/806595979.png)  
      
    **
3.  **Phase = Contract\_Verify**

    **![](attachments/806595995/806595980.png)  
      
    **Once all these 3 deployment are configured the next step is to
    arrange all three in the order as shown in the below snapshot.

    **<span
    class="underline">![](attachments/806595995/806595981.png)</span>**

<a id="ContractTestingUserGuide-external-ForConsumermicroService(s)"></a>

## For Consumer microService(s)

The following three phases should be configured in Eco deployment
pipeline:

1.  **Phase = Build** **![](attachments/806595995/806595982.png)  
      
    **
2.  **Phase = Deploy** **![](attachments/806595995/806595983.png)  
      
    **
3.  **Phase = Contract\_Generate**

    **![](attachments/806595995/806595984.png)  
      
    **Once these are configured, arrange all three in the order as shown
    in the below snapshot.  
    ![](attachments/806595995/806595985.png)

<a id="ContractTestingUserGuide-external-ContractTestusingPactFrameworkAcrossEcoPipeline"></a>

# **Contract Test using Pact Framework Across Eco Pipeline**

------------------------------------------------------------------------

<a id="ContractTestingUserGuide-external-WhatPre-requisites/Accessareneeded?"></a>

## **What Pre-requisites/ Access are needed?**

-   Code Cloud access
-   ECO Pipeline access
-   Jenkins access
-   kubernetes cluster access
-   GIT client for windows
-   Eclipse Software
-   Java SDK 8
-   Maven
-   Curl Software for Windows
-   Junit – Knowledge of Junit framework and JUnit installed on personal
    laptop/PC

<a id="ContractTestingUserGuide-external-HowtoImplementPactFrameworkinJavabasedapplicationacrossPipeline?"></a>

## **How to Implement Pact Framework in Java based application across Pipeline?**

<a id="ContractTestingUserGuide-external-ConsumerEnd"></a>

## **<span class="underline">Consumer End</span>** 

The generation of a Pact is always done from the Consumer point of view.
This should be implemented as Junit Test case. This generation can be
broken down into three parts.

**<span class="underline">Part 1: Pact Rule</span>**

In this part, we define a Provider, Pact Specification and target to
represent the Provider

![](attachments/806595995/806595986.png)

**<span class="underline">Part 2: Pact Fragment</span>**

In this part, we construct a Pact Fragment, which defines the expected
contract from a Provider:

![](attachments/806595995/806595987.png)

**<span class="underline">Part 3: Pact Verification</span>**

In this part, we ensure that the constructed fragment in Part 2, matches
the response from the mock server:

![](attachments/806595995/806595988.png)

**<span class="underline">Provider Side</span>**

Invoke **mvn pact: verify** to verify the contract

<a id="ContractTestingUserGuide-external-GuideforWritingContractTest"></a>

# **Guide for Writing Contract Test**

------------------------------------------------------------------------

<a id="ContractTestingUserGuide-external-HowtowritecontracttestforGetmethod?"></a>

## **How to write contract test for Get method?**

Please find the sample junit code to write contract test for Get method

``` java
 return builder
            .uponReceiving("ExampleJavaConsumerPactTest test interaction")
                .path("/")
                .method("GET")
                .headers(headers)
            .willRespondWith()
                .status(200)
                .headers(headers)   
                .body("{\"responsetest\": true, \"name\": \"harry\"}")
```

<a id="ContractTestingUserGuide-external-HowtowritecontracttestforGetRequestwithQueryParameter?"></a>

## **How to write contract test for Get Request with Query Parameter?**

Please find the sample junit code to write contract test for Get method
with query parameter.

``` java
return builder
                .uponReceiving(
                        "a request to say Consumer1 - Get the Average temperature of a week")
                .path("/web/service/api/getAvgTemp")
                .method("GET")
                .query("City=Sydney")
                .willRespondWith()
                .headers(headers)
                .status(200)
                .body(new PactDslJsonBody()
                .decimalType("AvgTemp", 250.06))
                .toFragment();
```

<a id="ContractTestingUserGuide-external-HowtowritecontracttestforPostMethod?"></a>

## **How to write contract test for Post Method?**

Please find the sample junit code to write contract test for post method

``` java
 return builder
    .uponReceiving("a request for something")
        .path("/hello")
        .method("POST")
        .body("{\"name\": \"harry\"}")
    .willRespondWith()
        .status(200)
    .body("{\"hello\": \"harry\"}")
```

<a id="ContractTestingUserGuide-external-HowtowritecontracttestforMultipleAPI?"></a>

## **How to write contract test for Multiple API?**

Please see the below example for contract test for 2 API

``` java
 return builder
            .given("test state") // NOTE: Using Provider states are optional, you can leave it out
            .uponReceiving("ExampleJavaConsumerPactTest test interaction")
                .path("/")
                .method("GET")
                .headers(headers)
            .willRespondWith()
                .status(200)
                .headers(headers)
                .body("{\"responsetest\": true, \"name\": \"harry\"}")
            .given("test state 2") // NOTE: Using Provider states are optional, you can leave it out
            .uponReceiving("ExampleJavaConsumerPactTest second test interaction")
                .method("OPTIONS")
                .headers(headers)
                .path("/second")
                .body("")
            .willRespondWith()
                .status(200)
                .headers(headers)
                .body("")
            .toPact();
```

<a id="ContractTestingUserGuide-external-Doespactlooksforexactvalueintheresponse?"></a>

## **Does pact looks for exact value in the response?**

By default pact will look for exact value match. But using DSL matching
this can be overridden.

<a id="ContractTestingUserGuide-external-Howtoforcethepacttolookforexactvalue?"></a>

## **How to force the pact to look for exact value?**

In the contract junit provide the exact Json body in the body text to
look for exact value

``` java
 .given("a certain state on the Provider")
    .uponReceiving("a request for something")
        .path("/hello")
        .method("POST")
        .body("{\"name\": \"harry\"}")
    .willRespondWith()
        .status(200)
        .body("{\"hello\": \"harry\"}")
```

     

    How to force the pact to look for Match value?

Use PactDslJsonBody object to specify the matching. Example(s)

``` java
 return builder.given("good state")
                    .uponReceiving("Invoke multiplier service for TS1") 
                    .path("/restservices/multiply") 
                    .method("POST") 
                    .body( 
                            new PactDslJsonBody() 
                            .decimalType("valA",2.2) 
                            .decimalType("valB",2.2) 
                    ) 
                    .willRespondWith() 
                    .headers(headers) 
                    .status(200) 
                    .body("4.84") 
                    .toFragment();
```

``` java
 return builder
                .uponReceiving(
                        "a request to say Consumer1 - Get the Average temperature of a week")
                .path("/web/service/api/getAvgTemp")
                .method("GET")
                .query("City=Sydney")
                .willRespondWith()
                .headers(headers)
                .status(200)
                .body(new PactDslJsonBody()
                .decimalType("AvgTemp", 250.06))
                .toFragment();
```

``` java
PactDslJsonBody body = new PactDslJsonBody()
    .stringType("name")
    .booleanType("happy")
    .hexValue("hexCode")
    .id()
    .ipAddress("localAddress")
    .numberValue("age", 100)
    .timestamp();
```

<a id="ContractTestingUserGuide-external-AvailableMatchingmethods"></a>

## **Available Matching methods**

DSL provides the following matching methods. In most cases, they take an
optional value parameter, used to generate example values (i.e. when
returning a mock response). If no example value is given, it will
generate a random one.

| **Method**          | **Description**                                                                                                 |
|---------------------|-----------------------------------------------------------------------------------------------------------------|
| string, stringValue | Match a string value (using string equality)                                                                    |
| number, numberValue | Match a number value (using Number.equals)\*                                                                    |
| booleanValue        | Match a boolean value (using equality)                                                                          |
| stringType          | Will match all Strings                                                                                          |
| numberType          | Will match all numbers\*                                                                                        |
| integerType         | Will match all numbers that are integers (both ints and longs)\*                                                |
| decimalType         | Will match all real numbers (floating point and decimal)\*                                                      |
| booleanType         | Will match all boolean values (true and false)                                                                  |
| stringMatcher       | Will match strings using the provided regular expression                                                        |
| timestamp           | Will match string containing timestamps. If a timestamp format is not given, will match an ISO timestamp format |
| date                | Will match string containing dates. If a date format is not given, will match an ISO date format                |
| time                | Will match string containing times. If a time format is not given, will match an ISO time format                |
| ipAddress           | Will match string containing IP4 formatted address.                                                             |
| id                  | Will match all numbers by type                                                                                  |
| hexValue            | Will match all hexadecimal encoded strings                                                                      |
| uuid                | Will match strings containing UUIDs                                                                             |

<a id="ContractTestingUserGuide-external-DoesPactframeworksupportRegularexpressionformatching?"></a>

## **Does Pact framework support Regular expression for matching?**

Yes - Please see the examples below

``` java
.uponReceiving("a request for an alligator")
        .path("/alligators/Mary")
        .method("GET")
        .willRespondWith()
        .headers(headers)
        .status(200)
        .body(new PactDslJsonBody()
        .stringType("name", "Mary")     
        .stringMatcher("dateOfBirth", "(0?[1-9]|[12][0-9]|3[01])/(0?[1-9]|1[012])/((19|20)\\d\\d)", "02/11/2013"))
        .toFragment();
```

**![](attachments/806595995/806595989.png)**

``` java
animal_service.given("an alligator named Mary exists").
  upon_receiving("a request for an alligator").
  with(
    method: "get",
    path: "/alligators/Mary", 
    headers: {"Accept" => "application/json"}).
  will_respond_with(
    status: 200,
    headers: {"Content-Type" => "application/json"},
    body: {
      name: "Mary",
      dateOfBirth: Pact.term(
        generate: "02/11/2013", 
        matcher: /\d{2}\/\d{2}\/\d{4}/)
    })
```

<a id="ContractTestingUserGuide-external-HowdoyouperformMatchingonpaths?"></a>

## **How do you perform Matching on paths?**

You can use regular expressions to match incoming requests. The DSL has
a“`matchPath”`method for this. You can provide a real path as a second
value to use when generating requests, and if you leave it out it will
generate a random one from the regular expression.

For example:

``` java
.given("test state")
    .uponReceiving("a test interaction")
        .matchPath("/transaction/[0-9]+") // or .matchPath("/transaction/[0-9]+", "/transaction/1234567890")
        .method("POST")
        .body("{\"name\": \"harry\"}")
    .willRespondWith()
        .status(200)
        .body("{\"hello\": \"harry\"}")
```

**How to match on headers?**

You can use regular expressions to match request and response headers.
The DSL has a“`matchHeader”`method for this. You can provide an example
header value to use when generating requests and responses, and if you
leave it out it will generate a random one from the regular expression.

For example:

``` java
.given("test state")
    .uponReceiving("a test interaction")
        .path("/hello")
        .method("POST")
        .matchHeader("testreqheader", "test.*value")
        .body("{\"name\": \"harry\"}")
    .willRespondWith()
        .status(200)
        .body("{\"hello\": \"harry\"}")
        .matchHeader("Location", ".*/hello/[0-9]+", "/hello/1234")
```

<a id="ContractTestingUserGuide-external-Howtomatchonqueryparameters?"></a>

## **How to match on query parameters?**

You can use regular expressions to match request query parameters. The
DSL has a“`matchQuery``”`method for this. You can provide an example
value to use when generating requests, and if you leave it out it will
generate a random one from the regular expression.

For example:

``` java
.given("test state")
    .uponReceiving("a test interaction")
        .path("/hello")
        .method("POST")
        .matchQuery("a", "\\d+", "100")
        .matchQuery("b", "[A-Z]", "X")
        .body("{\"name\": \"harry\"}")
    .willRespondWith()
        .status(200)
        .body("{\"hello\": \"harry\"}")
```

<a id="ContractTestingUserGuide-external-HowtowritecontracttestforPactXML?"></a>

## **How to write contract test for Pact XML?**

Please refer to the following example for writing contract testing for
Pact XML

![](attachments/806595995/806595990.png)

<a id="ContractTestingUserGuide-external-IsthereanylimitationofPactXML?"></a>

## **Is there any limitation of Pact XML?**

Yes - The Pact framework does not have DSL implementation for Pact XML.
So the pattern matching on the values is not possible for XML. The
exactly values should be matched on XML.

<a id="ContractTestingUserGuide-external-MiscellaneousAttributesofPact"></a>

# **Miscellaneous Attributes of Pact**

------------------------------------------------------------------------

<a id="ContractTestingUserGuide-external-WhatisProviderStates?"></a>

## **What is Provider States?**

Each interaction in a pact should be verified in isolation, with no
context maintained from the previous interactions. Tests that depend on
the outcome of previous tests are brittle and land you back in
integration test hell, which is the nasty place you're trying to escape
by using pacts.

So how do you test a request that requires data to already exist on the
Provider? Provider states allow you to set up data on the Provider by
injecting it straight into the data source before the interaction is
run, so that it can make a response that matches what the Consumer
expects. The name of the Provider state is specified in the`given`clause
of an interaction in the Consumer, and then used to find the block of
code to run in the Provider to set up the right data. If you need to
stub a downstream system, or return an error response that is difficult
to cause in the normal scheme of things (eg. a 500), this is the place
where you can set up stubs.

Provider states also allow the Consumer to make the same request with
different expected responses (eg. different response codes, or the same
resource with a different subset of data).

<a id="ContractTestingUserGuide-external-HowtoSpecifyProviderStatesincontractfile?"></a>

## **How to Specify Provider States in contract file?**

Provider States should be specified in the Consumer contract file as
shown in the below example. Please see the highlighted text in Green.
This is optional and will be ignored if the States is not available in
Provider side.

``` java
@Pact(Consumer="test_Consumer") // will default to the Provider name from mockProvider
    public RequestResponsePact createFragment(PactDslWithProvider builder) {
        return builder
            .given("test state")
            .uponReceiving("ExampleJavaConsumerPactRuleTest test interaction")
                .path("/")
                .method("GET")
            .willRespondWith()
                .status(200)
                .body("{\"responsetest\": true}")
            .toPact();
    }
```

<a id="ContractTestingUserGuide-external-HowtoexecutepactcontractTestonDeveloperboxbeforedeployment?"></a>

# **How to execute pact contract Test on Developer box before deployment?**

------------------------------------------------------------------------

<a id="ContractTestingUserGuide-external-PactBrokerConfiguration"></a>

## **Pact Broker Configuration**

------------------------------------------------------------------------

<a id="ContractTestingUserGuide-external-WheretospecifythepactBrokerinformationtoupload(publish)pactfiles?"></a>

### **Where to specify the pact Broker information to upload (publish) pact files?**

The “***pactBrokerUrl”*** should be specified under configuration tag to
publish pact files to Broker

``` java
<plugin>
    <groupId>au.com.dius</groupId>
    <artifactId>pact-jvm-Provider-maven_2.11</artifactId>
    <version>3.3.8</version>
    <configuration>
      <pactBrokerUrl>http://pactbroker:1234</pactBrokerUrl>
      <projectVersion>1.0.100</projectVersion> <!-- Defaults to ${project.version} -->
      <trimSnapshot>true</trimSnapshot> <!-- Defaults to  false -->
    </configuration>
</plugin>
```

You can now execute`mvn pact: publish`to publish the pact files.

<a id="ContractTestingUserGuide-external-WheretospecifythepactBrokerinformationtodownloadthepactfiles?"></a>

### **Where to specify the pact Broker information to download the pact files?**

The “***pactBrokerUrl”*** tag should be specified under each
serviceProvider tag

``` java
<plugin>
    <groupId>au.com.dius</groupId>
    <artifactId>pact-jvm-Provider-maven_2.11</artifactId>
    <version>3.3.8</version>
    <configuration>
      <pactBrokerUrl>http://pactbroker:1234</pactBrokerUrl>
      <projectVersion>1.0.100</projectVersion> <!-- Defaults to ${project.version} -->
      <trimSnapshot>true</trimSnapshot> <!-- Defaults to  false -->
    </configuration>
</plugin>
```

<a id="ContractTestingUserGuide-external-AAFAuthenticationandAuthorization"></a>

### AAF Authentication and Authorization

1.  Before accessing the pactbrokerproxy, we should provide user
    credential to get validated by AAF framework.This should be given in
    seed pipeline.
2.  After getting authenticated , user can access pactbroker url. While
    we trigger delete webhook or delete pacticipant,only pactbroker
    admin has the privilege to invoke these methods(autorization).This
    should be configured in AAFUserRoles.properties
3.  All Read/write operation for example createPacticipant ,fetch pact
    file,pact publish can be accessed by all user even if they are from
    different namespace.
4.  PactVerfication is invoked from provider end, and it directly
    invokes pactbroker and do verification.  
      

<a id="ContractTestingUserGuide-external-PactContractTestCreation"></a>

## **Pact Contract Test Creation**

------------------------------------------------------------------------

Please refer to the same steps mentioned above to create contract test
across the pipeline.

<a id="ContractTestingUserGuide-external-PactContractTestExecution"></a>

## **Pact Contract Test Execution**

------------------------------------------------------------------------

<a id="ContractTestingUserGuide-external-ConsumerEnd.1"></a>

### **Consumer End**

1.  Create pact contract file under
    **“*src/test/java/*com/att/xxxx*/&lt;&lt;servicePackage&gt;&gt;/pact****”*

Note

The “xxxx” should be replaced by your namespace.

The files should not end with “Test” however can end with “Pact”

1.  Add the file into PactTestSuit.java
2.  Execute mvn clean install
3.  Execute the following maven command from command prompt

-   ***“mvn -Dtest=PactTestSuit test**”*** (will create the pact file
    under target/pacts folder)
-   ***“mvn
    [au.com](http://au.com/).dius:pact-jvm-Provider-maven\_2.11:publish”***
    (will publish (upload) the pact files to pact broker )

Or

Execute the following maven command from Eclipse

-   ***“mvn -Dtest=PactTestSuit test”*** (will create the pact file
    under target/pacts folder)
-   ***“mvn pact:publish”*** (will publish (upload) the pact files to
    pact broker )

------------------------------------------------------------------------

<a id="ContractTestingUserGuide-external-ProviderEnd"></a>

### **Provider End**

1) Execute the following maven command from command prompt to start the
application

***“Java -jar
target/fat-microServices-pact-Provider-1.0.0-SNAPSHOT.jar**”***

2)Execute the following maven command from command to run the
verification

***“mvn
[au.com](http://au.com/).dius:pact-jvm-Provider-maven\_2.11:verify
-DK8S\_APP\_URL=localhost DK8S\_NODE\_PORT=8080”***

Alternatively if you are executing from eclipse use the following
command for verify

***“mvn pact:verify -DK8S\_APP\_URL=localhost DK8S\_NODE\_PORT=8080”***

------------------------------------------------------------------------

<a id="ContractTestingUserGuide-external-PactVerifyinDevelopmentBox"></a>

## **Pact Verify in Development Box**

------------------------------------------------------------------------

Pact junit runner facilitate to play contract tests against a Provider
service in JUnit fashionable way. Please find the sample Junit Provider
test file below

``` java
@RunWith(PactRunner.class)
@Provider("agecalculatorProvider" )
@PactBroker(host = "localhost", port = "80" )
@PactFolder("target/pacts")
@VerificationReports(value = {"console", "markdown", "json"}, reportDir = "myreports")
public class TestPacts {
    private static ConfigurableApplicationContext application;
    @TestTarget
    public final Target target = new HttpTarget(8090);

    @BeforeClass
    public static void startSpring(){
        application = SpringApplication.run(AgeCalculator.class);
    }
    @State({"default", "extra"})
    public void toDefaultState() {
        System.out.println("Now service in default state");
    }

    @State("good state")
    public void toExtraState() {
        System.out.println("Now service in good state");
    }
    @AfterClass
    public static void kill(){
        application.stop();
    }
}
```

Note

Though it is a junit test file, it’s name should not be ended with Test.
The reason for that is not execute the Provider verification during the
regular junit test phase

This can be executed using the following command

**mvn -Dtest=TestPacts test**

<a id="ContractTestingUserGuide-external-Appendix"></a>

# Appendix

------------------------------------------------------------------------

<a id="ContractTestingUserGuide-external-HowdoIincludethepactframeworkinmyproject?"></a>

## **How do I** **include** **the pact framework in my project?**

The following dependencies and plugins should be available in POM file

![](attachments/806595995/806595991.png)

![](attachments/806595995/806595992.png)

![](attachments/806595995/806595993.png)

Disclaimer

**\[Disclaimer:** *Please note all these plugins or dependencies are
included as part of the new AJSC6 seed. Hence these are mentioned only
for reference and there is no action needed to include them manually
unless you have generated your seed before July 1<sup>st</sup>.* **\]**

<a id="ContractTestingUserGuide-external-Publishingtoanauthenticatedpactbroker"></a>

## **Publishing to an authenticated pact broker**

For an authenticated pact broker, you can pass in the credentials with
the“`pactBrokerUsername”`and“`pactBrokerPassword”`` `properties.
Currently it only supports basic authentication.

``` java
<plugin>
    <groupId>au.com.dius</groupId>
    <artifactId>pact-jvm-Provider-maven_2.11</artifactId>
    <version>3.3.9</version>
    <configuration>
      <pactBrokerUrl>http://pactbroker:1234</pactBrokerUrl>
      <pactBrokerUsername>USERNAME</pactBrokerUsername>
      <pactBrokerPassword>PASSWORD</pactBrokerPassword>
    </configuration>
</plugin>
```

<a id="ContractTestingUserGuide-external-Verifyingpactsfromanauthenticatedpactbroker"></a>

## **Verifying pacts from an authenticated pact broker**

If your pact broker requires authentication (basic authentication is
only supported), you can configure the username and password to use by
configuring the`authentication`element of `pactBroker`element of your
Provider.

``` java
<plugin>
    <groupId>au.com.dius</groupId>
    <artifactId>pact-jvm-Provider-maven_2.11</artifactId>
    <version>3.3.8</version>
    <configuration>
      <serviceProviders>
        <serviceProvider>
          <name>Provider1</name>
          <stateChangeUrl>http://localhost:8080/tasks/pactStateChange</stateChangeUrl>
          <pactBroker>
              <url>http://pactbroker:1234</url>
              <authentication>
                  <username>test</username>
                  <password>test</password>
              </authentication>
          </pactBroker>
        </serviceProvider>
      </serviceProviders>
    </configuration>
</plugin>
```

****

## Attachments:

![](images/icons/bullet_blue.gif)
[1.png](attachments/806595995/806595971.png) (image/png)  
![](images/icons/bullet_blue.gif)
[2.png](attachments/806595995/806595972.png) (image/png)  
![](images/icons/bullet_blue.gif)
[3.png](attachments/806595995/806595973.png) (image/png)  
![](images/icons/bullet_blue.gif)
[4.png](attachments/806595995/806595974.png) (image/png)  
![](images/icons/bullet_blue.gif)
[5.png](attachments/806595995/806595975.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-20
22:4:20.png](attachments/806595995/806595976.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2018-3-8
13:31:6.png](attachments/806595995/806595977.png) (image/png)  
![](images/icons/bullet_blue.gif)
[7.png](attachments/806595995/806595978.png) (image/png)  
![](images/icons/bullet_blue.gif)
[8.png](attachments/806595995/806595979.png) (image/png)  
![](images/icons/bullet_blue.gif)
[9.png](attachments/806595995/806595980.png) (image/png)  
![](images/icons/bullet_blue.gif)
[10.png](attachments/806595995/806595981.png) (image/png)  
![](images/icons/bullet_blue.gif)
[11.png](attachments/806595995/806595982.png) (image/png)  
![](images/icons/bullet_blue.gif)
[12.png](attachments/806595995/806595983.png) (image/png)  
![](images/icons/bullet_blue.gif)
[13.png](attachments/806595995/806595984.png) (image/png)  
![](images/icons/bullet_blue.gif)
[14.png](attachments/806595995/806595985.png) (image/png)  
![](images/icons/bullet_blue.gif)
[15.png](attachments/806595995/806595986.png) (image/png)  
![](images/icons/bullet_blue.gif)
[16.png](attachments/806595995/806595987.png) (image/png)  
![](images/icons/bullet_blue.gif)
[17.png](attachments/806595995/806595988.png) (image/png)  
![](images/icons/bullet_blue.gif)
[18.png](attachments/806595995/806595989.png) (image/png)  
![](images/icons/bullet_blue.gif)
[19.png](attachments/806595995/806595990.png) (image/png)  
![](images/icons/bullet_blue.gif)
[20.png](attachments/806595995/806595991.png) (image/png)  
![](images/icons/bullet_blue.gif)
[21.png](attachments/806595995/806595992.png) (image/png)  
![](images/icons/bullet_blue.gif)
[22.png](attachments/806595995/806595993.png) (image/png)  
