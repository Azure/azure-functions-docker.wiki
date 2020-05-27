Here are the steps to build and release the Linux dedicated image of Azure Functions runtime.

1. Go to [Azure Functions Host's](https://github.com/Azure/azure-functions-host) [release page](https://github.com/Azure/azure-functions-host/releases) and note down the versions of the host release. Both v2.x.y and v3.a.b.

2. Head to [Azure Functions Docker](https://github.com/Azure/azure-functions-docker) and check the versions of the Host for v2 and v3 to see the current versions deployed. If the versions are not updated, create a PR to update the version.
See the `HOST_VERSION` properties in the following files to verify the version.

* For V3: The version should look like the following:

```dockerfile
ARG HOST_VERSION=3.a`.b`
```

  * files to check:

```bash
host/3.0/buster/amd64/python/python36/python36-appservice.Dockerfile
host/3.0/buster/amd64/python/python37/python37-appservice.Dockerfile
host/3.0/buster/amd64/python/python38/python38-appservice.Dockerfile
host/3.0/buster/amd64/python/python36/python36-slim.Dockerfile
host/3.0/buster/amd64/python/python37/python37-slim.Dockerfile
host/3.0/buster/amd64/python/python38/python38-slim.Dockerfile
host/3.0/buster/amd64/python/python36/python36.Dockerfile
host/3.0/buster/amd64/python/python37/python37.Dockerfile
host/3.0/buster/amd64/python/python38/python38.Dockerfile
```

* For V2: The version should look like the following:

```dockerfile
ARG HOST_VERSION=2.x.y
```

  * files to check:

```bash
host/2.0/stretch/amd64/python/python36/python36-appservice.Dockerfile
host/2.0/stretch/amd64/python/python37/python37-appservice.Dockerfile
host/2.0/stretch/amd64/python/python36/python36-slim.Dockerfile
host/2.0/stretch/amd64/python/python37/python37-slim.Dockerfile
host/2.0/stretch/amd64/python/python36/python36.Dockerfile
host/2.0/stretch/amd64/python/python37/python37.Dockerfile
```

* Example PRs for updating the `HOST_VERSION` are, for v2 - [247](https://github.com/Azure/azure-functions-docker/pull/247) and for v3 - [248](https://github.com/Azure/azure-functions-docker/pull/248).

3. Once the versions have been validated, create two tags - one for v2 and one for v3 in the [Azure Functions Docker](https://github.com/Azure/azure-functions-docker) repo, on the master.

* You can go to the [release page](https://github.com/Azure/azure-functions-docker/releases) and [_Draft a new release_](https://github.com/Azure/azure-functions-docker/releases/new), with the tag and release title as v2.x.y, for v2 and v3.a.b for v3. This will automatically create new tags for your release and kick-off the deployment pipeline to generate the container image, published to a private image repository.

Check the [pipeline](https://azure-functions.visualstudio.com/azure-functions-docker/_build) to see if the following pipelines are in action -

* `v3 [java|python|dotnet|node|powershell]`
* `v2 [java|python|dotnet|node|powershell]`

* **Important Note**: If the above pipeline doesn't work as expected, Go into [pipeline](https://azure-functions.visualstudio.com/azure-functions-docker/_build) and start kicking off pipelines manually for the pipelines listed above. Remember, the branch/tag name is `refs/tags/2.x.y` and `refs/tags/3.a.b`.

4. After the build completes, then run `v3 publish` and `v2 publish` pipelines. Set the `PrivateVersion` and `TargetVersion` option to be the version AzFunc Host's version, being released by that pipeline.

* In our case, for pipeline `v3 publish`:
  * Tag: refs/tags/3.a.b
  * PrivateVersion: 3.a.b
  * TargetVersion: 3.a.b

* For pipeline `v2 publish`
  * Tag: refs/tags/2.x.y
  * PrivateVersion: 2.x.y
  * TargetVersion: 2.x.y

5. Once the publishing completes, validate that the image versions are available in the [public container registry](https://mcr.microsoft.com/v2/azure-functions/python/tags/list).
