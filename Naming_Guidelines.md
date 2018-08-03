# Naming Guidelines

![](attachments/806427410/806427392.png)

------------------------------------------------------------------------

# What is a Namespace?

Namespace is a way to allow multi-tenancy and control access to manage
"who" can do "what" and "where".

Namespace is a grouping of roles,users and permissions.

Users can be associated to one or more roles.

Permissions are granted to each role and will control what actions can
be performed by the users in any role.

For more information about namespace please click
[here](https://wiki.onap.org/pages/viewpage.action?pageId=3247151).

### Using Namespaces in the Platform

Users are allowed to pick any unique namespace under which they want to
build and publish the application/services.

The team that first requests the business domain namespace will own the
same until well defined governance policies and standards are in place.

Namespace name should always start with com.att.

If there are any additional teams that want to build
application/services under an existing business domain namespace, the
admin of the existing namespace will have to grant permissions to
another team using
[AAF](https://wiki.onap.org/pages/viewpage.action?pageId=3247151).

### Following is the recommended naming convention:

Note:

1.  Text surrounded by &lt; &gt; specified that its a placeholder and
    the user is expected to replace it with value that's applicable to
    their use case.
2.  Name of docker image should be all Lowercase
3.  &lt;env&gt; - This could be any dynamic environment and is not
    restricted to any pre-defined list.

<table>
<thead>
<tr class="header">
<th>Category</th>
<th>Template</th>
<th>Example</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Business Domain/Sub-Domain</td>
<td>&lt;business domain&gt;</td>
<td>uverse/digitalphone</td>
</tr>
<tr class="even">
<td>Application/Service Name</td>
<td><p>&lt;name of the application/service&gt;</p></td>
<td>CVoipFeatures</td>
</tr>
<tr class="odd">
<td>Team Namespace (who)</td>
<td>com.att.&lt;application team name&gt;</td>
<td><p>com.att.oms</p>
<p>(Could be any team that have permissions to deploy to &quot;com.att.uverse.digitalphone&quot; namespace)</p></td>
</tr>
<tr class="even">
<td>MS Catalog (Fully Qualified mS Name) (what)</td>
<td><p>com.att .&lt;business domain&gt;.&lt;application/service name&gt;</p></td>
<td>com.att.uverse.digitalphone</td>
</tr>
<tr class="odd">
<td>K8S Ns (where)/resource Quotas are allocated *k8s</td>
<td><p>com-att-&lt;team namespace&gt;-&lt;env&gt;</p></td>
<td><p>com-att-oms-prod-p23 (production env)</p>
<p>com-att-oms-dev-Q1</p></td>
</tr>
<tr class="even">
<td>Docker</td>
<td><p>com.att.&lt;team namespace&gt;/&lt;application or service name&gt;</p></td>
<td>com.att.oms/cvoipfeatures:2.0.0</td>
</tr>
<tr class="odd">
<td><p>GRM Endpoint</p></td>
<td><p>com.att .&lt;business domain&gt;.&lt;application/service name&gt;</p></td>
<td>com.att.uverse.digitalphone.CVoipFeatures</td>
</tr>
</tbody>
</table>

## Overriding Namespace in which GRM Endpoint is registered

Clients can decouple the Kubernetes namespace from the GRM namespace
where the endpoint is registered.

Add the following annotations to deployment or replication controller
yaml file

GRM\_NS

GRM\_ENV

Example:

![](attachments/806427410/806427394.png)

## Attachments:

![](images/icons/bullet_blue.gif)
[CDP\_Logo1.png](attachments/806427410/806427392.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-11-3
15:0:25.png](attachments/806427410/806427394.png) (image/png)  
