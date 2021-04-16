This operation requires Contributor role. 

# Step 1: Create a PR for updating Host Version 

This pipeline will update the host version and create a Pull Request. 


Go to `Actions` tab, click `Host version up and create PR`.  
Click `Run workflow`. Fill the following column. 

* Branch: `dev`
* Major Version: `(e.g. 3.0)`
* Target Version: `(e.g. 3.0.151471)`

Click `Run workflow`
Review the PR that is created by this pipeline and merge it once approved.

# Step 2: Release tag

This pipeline will merge dev into a branch then tag with the host version. then create a release. 

Go to `Actions` tab, click `Release`. 

Click `Run workflow`. Fill the following column. 

* Branch: `dev`
* Release Version: `(e.g. 3.0.151471)`
* TargetBranch to tag: `(e.g. release/3.x)`

Click Run workflow. 

After the pipeline has been finished, go to the [Release](https://github.com/Azure/azure-functions-docker/releases)
You will find Draft Release Not is created. click `Edit` and review it. If you are ok, click `publish`.

## Auto labeling
When you create a Pull Request with label, it classified automatically on the release.
![image](https://user-images.githubusercontent.com/1390976/113971795-4f194980-97ee-11eb-8acd-fe982659b04c.png)
For the supported labels,Please refer to the [configuration](https://github.com/Azure/azure-functions-docker/blob/dev/.github/release-drafter.yml)  

# Step 3: Check if the build is completed in the following pipeline:
For each of the builds below, check for a successful build triggered on the version tag you are releasing.
e.g. ![image](https://user-images.githubusercontent.com/22335857/114648070-07ce0580-9c93-11eb-9a0b-e10a445cec0f.png)
- [v3 python build](https://azure-functions.visualstudio.com/azure-functions-docker/_build?definitionId=25)
- [v3 node build](https://azure-functions.visualstudio.com/azure-functions-docker/_build?definitionId=23)
- [v3 java build](https://azure-functions.visualstudio.com/azure-functions-docker/_build?definitionId=22)
- [v3 powershell build](https://azure-functions.visualstudio.com/azure-functions-docker/_build?definitionId=24)
- [v3 dotnet build](https://azure-functions.visualstudio.com/azure-functions-docker/_build?definitionId=21)
- [v2 upgrade python build](https://azure-functions.visualstudio.com/azure-functions-docker/_build?definitionId=20)
- [v2 upgrade node build](https://azure-functions.visualstudio.com/azure-functions-docker/_build?definitionId=18)
- [v2 upgrade dotnet build](https://azure-functions.visualstudio.com/azure-functions-docker/_build?definitionId=16)

# Step 4: Publish images to MCR
After the build completes, then run [v3 publish](https://azure-functions.visualstudio.com/azure-functions-docker/_build?definitionId=32) and [v2 publish](https://azure-functions.visualstudio.com/azure-functions-docker/_build?definitionId=31) pipelines. 
* Set `Branch/tag` to "refs/tags/<Functions-host-version>"
* Leave `Commit` blank
* Under `Variables` set `PrivateVersion` to "<Functions-host-version>"
* Under `Variables` set `TargetVersion` to "<Functions-host-version>"

* In our case, for pipeline `v3 publish`:
  * Branch/tag: refs/tags/3.a.b
  * PrivateVersion: 3.a.b
  * TargetVersion: 3.a.b

* For pipeline `v2 publish`
  * Branch/tag: refs/tags/2.x.y
  * PrivateVersion: 2.x.y
  * TargetVersion: 2.x.y

# Step 5: Validation
Once the publishing completes, validate that the image versions are available in the public container registry (MCR)
* [Dotnet MCR](https://mcr.microsoft.com/v2/azure-functions/dotnet/tags/list)
* [Node MCR](https://mcr.microsoft.com/v2/azure-functions/node/tags/list)
* [Python MCR](https://mcr.microsoft.com/v2/azure-functions/python/tags/list)
* [Java MCR](https://mcr.microsoft.com/v2/azure-functions/java/tags/list)
* [Powershell MCR](https://mcr.microsoft.com/v2/azure-functions/powershell/tags/list)

# Step 6: Rollout to production
In this step, we publish the version being released (e.g. 3.a.b) to the public image tag (e.g. 3.0).

* [Publish pipeline v3](https://azure-functions.visualstudio.com/azure-functions-docker/_release?_a=releases&view=all&definitionId=2)
* [Publish pipeline v2](https://azure-functions.visualstudio.com/azure-functions-docker/_release?definitionId=1&view=mine&_a=releases)
