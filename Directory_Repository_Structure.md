# Directory Repository Structure

Create a repository in CodeCloud (AT&T's git repository) for the
configs.

Config Repository should have the following structure

Example: com-att-swm-configs

Have the structure as : (onboardingservice is an example microservice
that we are configuring and deploying)

![](attachments/810910932/810910920.png)

<table>
<tbody>
<tr class="odd">
<td>deploy.yml</td>
<td>file which contains the path where ansible playbook will execute the main.yml</td>
<td><p>---<br />
- name: 'Deploy onboarding service'<br />
hosts: all<br />
roles:<br />
- deployconfigure<br />
...</p></td>
</tr>
<tr class="even">
<td>inventory</td>
<td><p>contains sub-directories specific to different environments.</p>
<p><img src="attachments/810910932/810910921.png" /></p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>Each environment will have the following sub-directories:</p>
<img src="attachments/810910932/810910922.png" height="250" /></td>
<td></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td>hosts</td>
<td>a file which contains a list of node/server(s) specific to the environment</td>
<td><p>[zlp22256.vci.att.com]<br />
'zlp22256.vci.att.com'</p></td>
</tr>
<tr class="even">
<td>host_vars</td>
<td><p>a directory which contains a file having the same name defined in the hosts file</p></td>
<td></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td><div class="table-wrap">
<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="odd">
<td>zlp22256.vci.att.com</td>
<td>contains actual key/value pairs specific to the node/server</td>
<td><p>AFT_LATITUDE: 33.6<br />
AFT_LONGITUDE: -86.6</p></td>
</tr>
</tbody>
</table>
</div></td>
<td></td>
</tr>
<tr class="even">
<td>group_vars</td>
<td><p>a directory which contains &quot;all&quot; file. This file holds the actual key/value pairs needed by the application/service</p></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td><div class="table-wrap">
<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div class="table-wrap">
<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="odd">
<td>all</td>
<td>contains actual key/value pairs needed by the application/service</td>
<td><p>msname: onboarding<br />
msnameenv: onboardingenv</p></td>
</tr>
</tbody>
</table>
</div></td>
<td></td>
</tr>
</tbody>
</table>
</div></td>
<td></td>
</tr>
<tr class="even">
<td>roles</td>
<td><p>contains sub-directories specific to the object being deployed:</p>
<img src="attachments/810910932/810910923.png" /></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td><div class="table-wrap">
<table>
<tbody>
<tr class="odd">
<td>deployconfigure</td>
<td>contains task for the deployment of the <span class="underline">application and creation of configmaps</span> in kubernetes cluster</td>
</tr>
</tbody>
</table>
</div></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>Each sub-directories contains the following layer:</p>
<p><img src="attachments/810910932/810910924.png" /></p>
<img src="attachments/810910932/810910925.png" height="250" /></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td><div class="table-wrap">
<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td>defaults</td>
<td>contains files having default values common to all environment</td>
</tr>
<tr class="even">
<td>task</td>
<td><p>has the commands to create configmaps and deploy the service. This will be auto-generated through Eco and does not change.</p></td>
</tr>
<tr class="odd">
<td>templates</td>
<td><p>should have all the parameter property files for which config maps, deployment, service or secrets have to be created.</p></td>
</tr>
<tr class="even">
<td></td>
<td><p>Example parameter properties file: aft.properties</p>
<p><img src="attachments/810910932/810910926.png" /></p></td>
</tr>
<tr class="odd">
<td></td>
<td><p>All the files for which secrets have to created should be under the /secret directory.</p>
<p><img src="attachments/810910932/810910927.png" height="250" /></p></td>
</tr>
</tbody>
</table>
</div></td>
<td></td>
</tr>
</tbody>
</table>

When the pipeline is run, it will replace the values for the templates
based on how it was defined in the group\_vars or host\_vars and create
the config maps for effective files.

## Attachments:

![](images/icons/bullet_blue.gif) [image2017-7-10
11:9:57.png](attachments/810910932/810910927.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-7-10
11:4:24.png](attachments/810910932/810910924.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-7-10
11:4:52.png](attachments/810910932/810910925.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-25
16:51:21.png](attachments/810910932/810910926.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-7-10
11:2:36.png](attachments/810910932/810910921.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-7-10
11:3:12.png](attachments/810910932/810910922.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-7-10
11:3:51.png](attachments/810910932/810910923.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-7-10
10:59:53.png](attachments/810910932/810910920.png) (image/png)  
