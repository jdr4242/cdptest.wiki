# Northbound APIs - AT&T Technology Policy

### Executive Summary

This document is just a summary of the internal document and does not
link to any internal pages. Your AT&T representative should have access
to any materials that are appropriate.

Northbound APIs (NB APIs) expose functions to developers who are
external to AT&T for use in their applications  
(e.g.,

-   applications accessing AT&T B2Bi APIs,
-   apps running on mobile devices that access NB APIs over the mobility
    network,
-   apps running on app servers that access NB APIs over the Internet,
    and
-   apps running on AT&T set top boxes that expose APIs to phones and
    tablets).

Because they are exposed to applications that are outside of AT&T’s
trust boundary, these APIs are subject to attacks which could adversely
affect AT&T customers and as a result, hurt the AT&T brand and incur
financial liabilities. This policy defines requirements and provides
guidance to projects that are developing NB APIs.

### Scope

This Policy applies to all new and modified NB APIs. This Policy is the
responsibility of all AT&T employees and contractors.

### Policy

Northbound APIs must comply with applicable legal, regulatory, security
and policy requirements, which are dynamic and subject to change as
conditions warrant (e.g., changing laws, regulations and public
perceptions in the wake of new exploits and attacks). The following is a
non-exhaustive list of API related issues that may be affected by
current laws and policies:

-   Access or exposure of information that can be used to identify a
    customer or website user
-   Access or exposure of information that can be used to identify a
    customer or website user
-   Access or exposure of customer proprietary network information
    including type and quantity of telecommunications services
-   Access or exposure of user location information
-   Use of data derived from deep packet inspection tools or probes
-   Targeted advertising using customer information on an individual or
    aggregate basis
-   Collection of information from children known to be under the age of
    13
-   Tracking of a customer or device
-   Associating or accessing a persistent identifier with a specific
    individual or device
-   Access or exposure of user keystrokes
-   Access or exposure of data stored on a customer device
-   Storage of information beyond the session in which an app is in use
-   Access or exposure of browsing history
-   Access or exposure of any customer communications content including
    SMS, MMS, voice and email

See the following relevant policies and regulations:

-   Industry Standards and Regulations -
    <http://www.infosyssec.org/infosyssec/security/secpol1.htm>

-   AT&T Privacy Policy - <http://about.att.com/sites/privacy_policy>

-   ASPR (Security Policy)

-   Supplier Information Security Requirements (SISR)

If there are questions, consult with the legal representative for your
business unit or consult with NB API Governance
(<DL-NB_API_Governance@att.com>) to obtain the proper contacts (see ref
below).

### Rationale

This policy seeks to ensure that NB APIs exposed to external developers
by AT&T or by partners on behalf of AT&T, are compliant with all
applicable laws, regulations and company policies, including security
policies.

### Responsibility

Compliance with this Policy is the responsibility of every AT&T
employee. Employees with supervisory responsibility are responsible for
ensuring that all of their subordinates know, understand, and comply
with this Policy.

### References and Aids

Hyperlinks to references and aids are provided within the body of this
document as they are referenced.

### Governance

Given the number of disparate software development lifecycle (SDLC)
processes impacted, a single common governance review is not required by
this Policy. It is the delivery team’s responsibility to ensure
compliance. The NB API Governance team, as described in the NB API TSS
Practice (R111040) may be used to certify compliance with applicable
laws, regulations and company policies with respect to Northbound API
exposure, including NB API related security policies. Alternatively, the
NB API Governance team may elect to provide delivery teams with contacts
which they can engage with to verify compliance.

### Exceptions

If you feel that you have a valid business need that requires you to
vary from this policy, you can request an Exception to this Policy.  
Submitting a TSS Exception request does not mean that you can vary from
the Policy, your request will be evaluated to determine if a waiver is
warranted.
