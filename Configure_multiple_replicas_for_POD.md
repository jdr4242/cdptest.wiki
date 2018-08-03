# Configure multiple replicas for POD

The number of replica sets for a pod determine the number of pods for
that particular deployment.

The number of replicas for a pod could be configured as below:

The Ansible variable to be tuned is "att\_ms\_replicas" .

The following are the files to be configured to set this value :

## 1 Configure the configrole project

The config role project contains the default values for the parameters
in the file configrole/defaults/main.yml.

In this file locate the parameter att\_ms\_replicas and set it
appropriately.

The file location is at configrole/defaults/main.yml ; Set the value to
the default value. This would be used in case no specific value is
specified for the specific host or host group.

Example : : att\_ms\_replicas: "2"

Do git commit and push.

## 2. Configure playbook project

The playbook project contains the variable settings at host and group
levels.

The following files need to be updated with the required values for the
variable "att\_ms\_replicas"

-1 playbook/inventory/dev/host\_vars

Set att\_ms\_replicas to the number of pods desired.

Example file : abc.att.com

Example value: : att\_ms\_replicas: "2"

-2 Update the file playbook\\inventory\\dev\\group\_vars\\all to
configure all the hosts in the dev group

Set : att\_ms\_replicas: "2"

Do git commit and push.

-3 . Update the file playbook\\inventory\\test\\group\_vars\\all

Set : att\_ms\_replicas: "2"

Do git commit and push.

-4. Update the file playbook\\inventory\\prod\\group\_vars\\all

Set : att\_ms\_replicas: "2"

Do git commit and push.

## 3 Deploy the project using pipeline

Once these changes are done, the service should be deployed to the
required environment.

## 4 Verifying the number of replica sets

The Kuberntes console should be used to check the number of replica sets
as below :

Access the replica sets section and click on the service.

It would display the following information. The highlighted 2/2
indicates the number of running pods/ replica sets.

sgjerseyjune2-1-0-d2a-8674ccdbf7  
app: SGJerseyJune2 pod-template-hash: 4230778693 routeoffer: D2A
version: 1.0.0  
<span class="underline">**2 / 2**</span>  
37 minutes  
&lt;IMAGE\_REGISTRY&gt;:5100/com.att.api.framework/sgjerseyjune2:1.0.0  
  
