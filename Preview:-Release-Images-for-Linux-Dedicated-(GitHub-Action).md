This operation requires Contributor role. 

# Create a PR for updating Host Version 

This pipeline will update the host version and create a Pull Request. 


Go to `Actions` tab, click `Host version up and create PR`.  
Click `Run workflow`. Fill the following column. 

* Branch: `dev`
* Major Version: `(e.g. 3.0)`
* Target Version: `(e.g. 3.0.151471)`

Click `Run workflow`
Review the PR that is created by this pipeline and merge it. 

# Release 

This pipeline will merge dev into a branch then tag with the host version. then create a release. 

Go to `Actions` tab, click `Release`. 

Click `Run workflow`. Fill the following column. 

* Branch: `dev`
* Release Version: `(e.g. 3.0.151471)`
* TargetBranch to tag: `(e.g. release/3.x)`

Click Run workflow. 

After the pipeline has been finished, go to the [Release](https://github.com/Azure/azure-functions-docker/releases)
You will find Draft Release Not is created. click `Edit` and review it. If you are ok, click `publish`.

# Auto labeling 

When you create a Pull Request with label, it classified automatically on the release.
![image](https://user-images.githubusercontent.com/1390976/113971795-4f194980-97ee-11eb-8acd-fe982659b04c.png)
For the supported labels,Please refer to the [configuration](https://github.com/Azure/azure-functions-docker/blob/dev/.github/release-drafter.yml)  
