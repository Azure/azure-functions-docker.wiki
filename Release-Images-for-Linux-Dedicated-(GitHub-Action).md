This operation requires Contributor role. 

# Step 1: Create a PR for updating Host Version 

This pipeline will update the host version and create a Pull Request. If all images in a Major Version do not share hostVersion and extensionBundleVersions scripts in this action will fail.  If the intention is to update only some of the images, these checks can be safely skipped.  But, the removal of the scripts should be called out in the hotfix PR

Go to `Actions` tab, click `Host version up and create PR`.  
Click `Run workflow`. Fill the following column. 

* Branch: `dev`
* Major Version: `(e.g. 3)`
* Target Version: `(e.g. 3.1.1)`

Click `Run workflow`

# Step 2: Review and merge PR
Review and merge the PR that is created by this pipeline.

**Note:** It is important to merge the PR before proceeding to the next step

# Step 3: Release tag

This pipeline will merge dev into a branch then tag with the host version. then create a release. 

Go to `Actions` tab, click `Release`. 

Click `Run workflow`. Fill the following column. 

* Branch: `dev`
* Release Version: `(e.g. 3.1.1)`
* TargetBranch to tag: `(e.g. release/3.x)`

Click Run workflow. 

After the pipeline has been finished, go to the [Release](https://github.com/Azure/azure-functions-docker/releases)
You will find Draft Release Not is created. click `Edit` and review it. If you are ok, click `publish`.

## Auto labeling
When you create a Pull Request with label, it classified automatically on the release.
![image](https://user-images.githubusercontent.com/1390976/113971795-4f194980-97ee-11eb-8acd-fe982659b04c.png)
For the supported labels,Please refer to the [configuration](https://github.com/Azure/azure-functions-docker/blob/dev/.github/release-drafter.yml)  

# Step 4: Check if the build is completed in the following pipeline:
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

# Step 5: Publish images to MCR
After the build completes, then run [v3 publish](https://azure-functions.visualstudio.com/azure-functions-docker/_build?definitionId=32) pipeline. 
* Set `Branch/tag` to "refs/tags/<Functions-host-version>"
* Leave `Commit` blank
* Under `Variables` set `PrivateVersion` to "<Functions-host-version>"
* Under `Variables` set `TargetVersion` to "<Functions-host-version>"

* In our case, for pipeline `v3 publish`:
  * Branch/tag: refs/tags/3.a.b
  * PrivateVersion: 3.a.b
  * TargetVersion: 3.a.b

# Step 6: Validation
Once the publishing completes, validate that the image versions are available in the public container registry (MCR)
* [Dotnet MCR](https://mcr.microsoft.com/v2/azure-functions/dotnet/tags/list)
* [Dotnet-Isolated MCR](https://mcr.microsoft.com/v2/azure-functions/dotnet-isolated/tags/list)
* [Node MCR](https://mcr.microsoft.com/v2/azure-functions/node/tags/list)
* [Python MCR](https://mcr.microsoft.com/v2/azure-functions/python/tags/list)
* [Java MCR](https://mcr.microsoft.com/v2/azure-functions/java/tags/list)
* [Powershell MCR](https://mcr.microsoft.com/v2/azure-functions/powershell/tags/list)

# Step 7: Rollout to production
In this step, we publish the version being released (e.g. 3.a.b) to the public image tag (e.g. 3.0).

* [Publish pipeline v3](https://azure-functions.visualstudio.com/azure-functions-docker/_release?_a=releases&view=all&definitionId=2)

# Step 8: Release validation/monitoring
Use [this Kusto dashboard](https://dataexplorer.azure.com/dashboards/caaa26f9-ccd3-4836-b35d-183de027f1e8?_startTime=3hours&_endTime=now&_previousFunctionsVersion=3.0.15417.0&_currentFunctionsVersion=3.0.15571.0&_stage=2&_exceptionPrefixLength=50&_exceptionPrefix=all&_exceptionRowCount=100#67612442-b952-4870-b049-47fb4f89bac1) to monitor the health of Function apps as they start running on the version you released above.   Follow the instructions below to get familiar with it.

Set the appropriate time range, stage, previous and current versions you are comparing:

Optional filters:
* Exception prefix: This allows you to specify a prefix to filter the results of the crashes and exception tables by.  Find an exception prefix from the table of counts that you want to drill into and type it out here.  Note that this is a prefix and not a substring filter.
* App Name: Filters results for just this app in the crashes and exceptions tables.  Find an app from the "Top 10 … Apps" table.
* Percentile: Change the percentile used in relevant summary tables (Exceptions per App - Percentile)
* Exception prefix length: This controls the width of the prefix that the Exception messages will be truncated to for summarization of counts.  The narrower the width the fewer the buckets.
* Exceptions to show: Allows you to show more or less results in the drill down table that all exceptions ordered by time.

If not clear, review the Kusto queries to get familiar with what each table means.  You are looking for significant relative differences between the new version you released and the older version.