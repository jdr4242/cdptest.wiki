# Ansible API

AT&T provides a RestAPI for Ansible that can be used to checkout and run
any ansible playbook on a given host or group of hosts. Access to this
playbook can be provided by your AT&T representative.

## API Endpoints

<table>
<tbody>
<tr class="odd">
<td>POST</td>
<td><strong>/swm/ansible/applyEffectiveConfig</strong></td>
<td><div class="line number34 index33 alt1">
<p>Sample Data:</p>
<p>{</p>
<p>&quot;nodegroup&quot;: &quot;&quot;,</p>
<p>&quot;appnamespace&quot;: &quot;com.att.swm.swm-dev&quot;,</p>
<p>&quot;playbookyaml&quot;: &quot;sitetest.yaml&quot;,</p>
<p>&quot;githubpath&quot;: &quot;codecloud.web.att.com/scm/aft_swm/&quot;,</p>
<p>&quot;playbookdir&quot;: &quot;onboardingservice-configs&quot;,</p>
<div class="line number34 index33 alt1">
&quot;inventoryfilepath&quot;: &quot;inventory/dev/hosts&quot;,
</div>
<p>&quot;nodeNamesList&quot;:[&quot;&quot;]</p>
<p>, &quot;targetenv&quot;:&quot;dev&quot;</p>
<p>}</p>
</div></td>
<td>Json</td>
<td><p>Endpoint to Post the Apply Configuration</p>
<p>HTTP Response code :</p>
<p>Response Code <strong>200</strong> is successfully request Ansible Palybook request is submitted.</p></td>
<td><p>Request - N/A</p>
<strong>Response</strong>:
<div>
<div class="toolbar">

</div>
<div class="table-wrap">
<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div class="container" title="Hint: double-click to select code">
<div class="line number34 index33 alt1">
<p>{</p>
<p>&quot;status&quot;:&quot;SUBMITTED&quot;,</p>
<p>&quot;swmActionMap&quot;:</p>
<p>{</p>
<p>&quot;trackingId&quot;:&quot; ID:20170331110750.229&quot;</p>
<p>}</p>
<p>,</p>
<p>&quot;ansiblePlaybookstatus&quot;:false,</p>
<p>&quot;ansiblePlaybook&quot;:&quot;InProgress&quot;,</p>
<p>&quot;nodes&quot;:[</p>
<p>&quot;node1.att.com&quot;</p>
<p>],</p>
<p>}</p>
</div>
</div></td>
</tr>
</tbody>
</table>
</div>
<p><strong>Verify:</strong> SWM CLI/GUI The following details are updated.</p>
<p><strong>action list -t ID:20170331110750.229</strong></p>
<p>COMPONENT VERSION NODE ACTION DFLAG <strong>STATUS</strong> TRACKINGID CHANGE_ID USER SUBMIT_DATE SUBMIT_TIME ERROR CODE ERROR MESSAGE</p>
<p>--------- ------- ---- ------ ----- ------ ---------- --------- ---- ----------- ----------- ---------- -------------</p>
<p>com.att.swm.swm-dev:sitetest 1.0.12 node1.att.com install P <strong>COMPLETE</strong> ID:20170331110750.229 mid@swm.att.com 2017/03/31 10:07:58(CDT)</p>
<p>--------------------------------------------------------------------------------</p>
<p>1 Records Found.</p>
<p>--------------------------------------------------------------------------------</p>
<p>--------------------------------------------------------------------------------</p>
<p>Successful - Elapsed Time Millis: [123]</p>
<p>--------------------------------------------------------------------------------</p>
</div></td>
</tr>
<tr class="even">
<td>GET</td>
<td><strong>/swm/ansible/applyConfigSample</strong></td>
<td>N/A</td>
<td>Json</td>
<td><p>Endpoint to Get the Sample Request</p>
<p>Optional Parameters are :</p>
<p>githubtag</p>
<p>ansibleuser</p>
<p>example: &quot;ansibleuser&quot;: &quot;attuid@csp.att.com&quot;</p>
<p>is used to send email of the playbook execution logs to the user.</p>
<p>apitype</p>
<p>envvarList</p>
<p>example: &quot;envvarList&quot;:[&quot;--skip-tags=deploy&quot;],</p>
<p>example2: &quot;envvarList&quot;:[ &quot;--skip-tags=deploy&quot;, &quot;-e docker_version=123&quot;, &quot;-e othervariable=4532&quot; ],</p>
<p>forks</p>
<p>When &quot;NodenameList&quot; has data.</p>
<p>Example : &quot;nodeNamesList&quot;:[&quot;node2.att.com&quot; ]</p>
<p>User has to set &quot;targetenv&quot;:&quot;dev&quot;</p>
<p>githubuser/githubpwd: is used to checkout the configs from git repo.</p>
<p>runOnLocalhost: is used to execute the tasks on localhosts.</p></td>
<td><p><strong>Response</strong></p>
<div class="punctuation brace" style="text-decoration: none;">
<div class="punctuation brace">
{
</div>
<div class="node" style="margin-left: 24.0px;">
&quot;nodegroup&quot;:&quot;&quot;
</div>
<div class="node" style="margin-left: 24.0px;">
&quot;appnamespace&quot;:&quot;&quot;
</div>
<div class="node" style="margin-left: 24.0px;">
&quot;playbookyaml&quot;:&quot;&quot;
</div>
<div class="node" style="margin-left: 24.0px;">
&quot;githubpath&quot;:&quot;&quot;
</div>
<div class="node" style="margin-left: 24.0px;">
&quot;githubtag&quot;:&quot;&quot;
</div>
<div class="node" style="margin-left: 24.0px;">
&quot;playbookdir&quot;:&quot;&quot;
</div>
<div class="node" style="margin-left: 24.0px;">
&quot;inventoryfilepath&quot;:&quot;&quot;
</div>
<div class="node" style="margin-left: 24.0px;">
&quot;ansibleuser&quot;:&quot;&quot;
</div>
<div class="node" style="margin-left: 24.0px;">
&quot;apitype&quot;:&quot;ansible&quot;
</div>
<div class="node" style="margin-left: 24.0px;">
&quot;nodeNamesList&quot;:[]
</div>
<div class="node" style="margin-left: 24.0px;">
&quot;envvarList&quot;:[],
</div>
<div class="node" style="margin-left: 24.0px;">
&quot;targetenv&quot;:&quot;dev&quot;
</div>
<div class="node" style="margin-left: 24.0px;">
&quot;githubuser&quot;:&quot;&quot;,
</div>
<div class="node" style="margin-left: 24.0px;">
&quot;githubpwd&quot;:&quot;&quot;,
</div>
<div class="node" style="margin-left: 24.0px;">
&quot;forks&quot;:0,&quot;runOnLocalhost&quot;:false
</div>
<div class="punctuation brace">
}
</div>
</div></td>
</tr>
</tbody>
</table>

**Ansible Service Flow**

ApplyEffectiveConfig is an hybrid application where it will integrate
SWM , CodeCloud and Deployment.

**Ansible API.**

**![](attachments/810910948/810910937.png)**

## AuthorizationDetails

It uses AAF basic *Authentication* and user:password for the AAF
Authorization key value.

<table>
<tbody>
<tr class="odd">
<td>Dev</td>
<td><div>
HEADER
</div>
<div>
key value
</div>
<div>
Authorization Basic
</div>
<div>

</div>
<div>
<p>Content-Type application/json</p>
<p>Note: Generate the key is based on the</p>
<div>
attuid@csp.att.com:globalpassword
</div>
<p>encrypted in Base64.</p>
</div></td>
<td><div>

</div></td>
</tr>
<tr class="even">
<td>Test</td>
<td><p>HEADER</p>
<p>key value</p>
<p>Authorization Basic</p>
<p>Content-Type application/json</p></td>
<td><p>http://testnode.att.com:9095</p></td>
</tr>
</tbody>
</table>

Issue Resolution :

** 1) kubectl After upgrade is not working. 8080 port is not working

Need to change the kubectl main.yml in tasks/main.yml,

/usr/bin/kubectl --server={{k8server}} --username={{k8susername}}
--password={{k8spassword}} --namespace={{kube\_namespace}}
{{k8\_addargs}}

k8s/deploy.sh file the curl data needs to be changed.

  
arrayData='" -e k8server='${k8server}'" , " -e
kube\_namespace='${kube\_namespace}'", "-e k8susername='${k8susername}'"
, "-e k8spassword='${k8spassword}'", "-e
k8\_addargs=--insecure-skip-tls-verify=true"'  
nodeList='"'${nodeNamesList}'"'  
  
echo $arrayData  
  
curl\_data='{"nodegroup": "", "appnamespace": "'${appnamespace}'",
"playbookyaml": "deploy.yml", "githubpath":
"codecloud.web.att.com/scm/aft\_swm/'${SERVICENAME}-configs.git'",
"playbookdir":"", "inventoryfilepath":
"inventory/'${TARGET\_ENV\_NAME}'/hosts","nodeNamesList":
\['${nodeList}'\], "envvarList":\['${arrayData}'\],
"runOnLocalhost":true, "targetenv":"'${TARGET\_ENV\_NAME}'"}'  
  
echo $curl\_data &gt; /tmp/ansibledata$$.json

**2) Upgrade tasks/main.yml**

\- name: delete configmaps all recursively

tags: configure

action: command /usr/bin/kubectl --server={{k8server}}
--username={{k8susername}} --password={{k8spassword}}
--namespace={{kube\_namespace}} {{k8\_addargs}} delete configmap
{{msname}}-{{item.split('templates/')\[1\]\|replace( '/' , '-')}}

ignore\_errors: true

with\_items:

\- "{{ lookup('pipe', 'find {{role\_path}}/templates/ -type d \| tail -n
+2 \| grep -v k8s \| grep -v secrets').split('\\n') }}"

\- name: create configmaps all recursively

tags: configure

action: command /usr/bin/kubectl --server={{k8server}}
--username={{k8susername}} --password={{k8spassword}}
--namespace={{kube\_namespace}} {{k8\_addargs}} create configmap
{{msname}}-{{item.split('templates/')\[1\]\|replace('/' ,'-')}}
--from-file={{msname\_tmpdir}}/templates/{{
item.split('templates/')\[1\] }}

ignore\_errors: true

with\_items:

\- "{{ lookup('pipe', 'find {{role\_path}}/templates/ -type d \| tail -n
+2 \| grep -v k8s \| grep -v secrets').split('\\n') }}"

**Jenkins BUILD ERROR:**

**The changes to be done to work PHASE as build in Jenkins.**

![](attachments/810910948/810910938.png)

## Attachments:

![](images/icons/bullet_blue.gif) [image2017-4-6
11:10:17.png](attachments/810910948/810910937.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-9-7
13:39:26.png](attachments/810910948/810910938.png) (image/png)  
