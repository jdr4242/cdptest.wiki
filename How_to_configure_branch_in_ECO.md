# How to configure branch in ECO

When a new branch is created for a microService, for instance a release
or production bug fix, a corresponding ECO pipeline is needed in order
to trigger the CI/CD process (i.e. master, release/v1.0, etc.). When
creating a release branch, create the new branched ECO Pipeline by
cloning the master pipeline created automatically at time of Generate.
This newly cloned pipeline should be named
&lt;serviceName&gt;-&lt;branchName&gt; (i.e. inventoryms-v1.0).

The process to configure the branch in ECO is as follows:

## Step-by-step guide

Using the CodeCloud branch name:

1.  Go to the Jenkins Dashboard for the microService/ECO Pipeline (i.e.
    Shared ECO Jenkins instance http://localhost:19592/jenkins/)
2.  Navigate to the corresponding namespace folder and microService
    Jenkins job
3.  If the desired branch name is not listed in the branches, click the
    **Scan Multibranch Pipeline Now** menu item on the left. This will
    be required for newly created branches.  
    ![](attachments/806426403/806426398.png)  
      
4.  Verify the branch is added to the list (errors can be seen in the
    **Scan Multibranch Pipeline** Log on the left
5.  Click the desired branch so the full URL can be determined
6.  In the browser address bar, copy the portion of the URL after
    http://localhost:19592/jenkins/job/. This will generally follow the
    format
    &lt;namespace&gt;/job/&lt;namespace&gt;.&lt;service&gt;./job/&lt;branch&gt;

    Capturing the job name/URL from the address bar is important because
    some special characters in the branch name will be encoded, such as
    slashes.  
    A branch named **release/v1.0** will actually require a value of
    **release%2Fv1.0** for the Jenkins REST API call to succeed.

7.  In a separate tab, take the copied partial Jenkins job branch URL
    and go to the **[ECO UI](https://github.com/att/Eco-UI/wiki)**. If
    you do not have one for this branch yet, you can go to the existing
    pipeline for the master branch (created with the generate of the
    microService and **clone** it, including something related to the
    branch in the name to make it unique (i.e. extension of \_v1.0) as
    well as filling in the branch value.
8.  **Configure** the newly created/cloned pipeline and update the
    Jenkins Job Name text box for each step with the copied partial
    Jenkins job branch URL from step 6.

## Attachments:

![](images/icons/bullet_blue.gif) [image2018-1-2
13:50:8.png](attachments/806426403/806426398.png) (image/png)  
