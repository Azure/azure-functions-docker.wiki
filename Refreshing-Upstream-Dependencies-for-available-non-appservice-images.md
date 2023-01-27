All Azure Functions Docker Images for Linux Dedicated/Elastic Premium are built and distributed based on tagged releases from this repo.  There are also CI/CD pipelines that allow us to refresh Docker images with new upstream dependencies outside of the standard release cycle.  We use this to resolve vulnerabilities as quickly as possible.  This refresh only applies to non-appservice tagged images. Images are regularly refreshed with new upstream dependencies outside of standard host release using two mechanisms. 

### Refresh images for the most recent release

Using [refresh pipelines](https://github.com/Azure/azure-functions-docker/blob/dev/.github/workflows/refresh.yml), the most recent fully deployed v4 releases are refreshed about twice a month to bring in patched upstream dependencies.  These fully tested releases are refreshed by rebuilding Functions images with fresh sources.  These images are published to the major version tag and are available as a reliably updated source for custom images. Refreshed images are pushed to tags of the following form for each language and runtime.

ex. `mcr.microsoft.com/azure-functions/python:4-python3.8` 

### Nightly Build for Functions v4 images

On a nightly basis, images are rebuilt based on the current `dev` branch of this repository.  Those images are published to all v4 tags listed in the main readme under the tag `4-nightly`.  ex. `mcr.microsoft.com/azure-functions/python:4-nightly-python3.8`.  These images will contain the freshest dependencies. But being that they are built off of the `dev` branch, the bits have not been as thoroughly tested. 