This is a short description of how the build system works. These notes can be modified as time goes on to account for changes in Azure, conda, github, or anything else. These notes are relevant for the repositories [n88util](https://github.com/Numerics88/n88util), [pQCTIO](https://github.com/Numerics88/pQCTIO), [AimIO](https://github.com/Numerics88/AimIO), [n88tools](https://github.com/Numerics88/n88tools) and [vtkbone](https://github.com/Numerics88/vtkbone).

# Working with GitHub
The basic workflow is as follows:
* Create a branch `git checkout -b Name/Reason`
* Do your work on said branch
* Create pull request at Numerics88/<whatever-software-you're-working-on>
* If all tests pass, merge into master

This has two advantageous. First, master never breaks. Second, we can allow outside contributions without needing to add them to the organization.

# Versioning software
Since these projects were originally built using CMake, versioning is a bit of a pain. If you feel like fixing this, please do. Below is a checklist to make sure everything goes smoothly.
* Merge your last commit to master, making sure you're happy with this upload being version X.X.X forever.
* Locally, pull that commit.

#### First, we update the files
* vim CMakeLists.txt
* Change `*_MAJOR_VERSION`, `*_MINOR_VERSION`, and `*_PATCH_VERSION` appropriately
* Commit and push back
* NOTE: If you are working with n88tools, instead of updating CMakeLists.txt update setup.py.

#### Second, we tag the repository
* `git tag -a vX.Y.Z -m "Message about tag"` where X, Y, and Z match `*_MAJOR_VERSION`, `*_MINOR_VERSION`, and `*_PATCH_VERSION`, respectively
* `git push origin vX.Y.Z`

Tagging currently doesn't trigger Azure build. I go to Azure, build by hitting Queue, find the artifacts, and upload them.

# Azure
[Azure development operations](https://azure.microsoft.com/en-ca/services/devops/) is a collection of tools for, well, developing code. We are primarily using their [Azure Pipeline](https://azure.microsoft.com/en-ca/services/devops/pipelines/) service. If you need access, ask Steve to add you to the n88 project from the Azure devops page.

## Idea of a build
The general idea is to build the project, test the project, and create a conda package all in one. To avoid headaches, we do all this through conda-build. The advantage with using conda-build is that the whole process (new version up to conda release) is centralized. The disadvantage is that it can be VERY slow to test your projects. This isn't such an issue as you should have tested your projects locally first.

The files relevant to the azure build are:
* azure-pipelines.yml
* .azure-pipelines/azure-pipelines-linux.yml
* .azure-pipelines/azure-pipelines-osx.yml
* .azure-pipelines/azure-pipelines-win.yml

Essentially, on any pull request or commit to master, azure-pipelines.yml creates a linux, osx, and win job using their respective files. There are small nuances in each about how exactly to build and upload the artifact.

## Locating Artifacts
Artifacts are any outputs from a build, here referring to the conda-build tar ball. To find the artifacts associated with a specific build, first navigate to [Azure devops](https://dev.azure.com/) and go to the n88 organization. You may have to ask Steve to add you to the organization.

#### Select the pipeline associated with the repository.
[[images/azure/pipeline-select.png]]

#### Select the exact build you want to upload the artifacts from.
[[images/azure/build-select.png]]

#### Navigate to the summary window.
[[images/azure/log-summary-tests.png]]

#### The artifacts will be uploaded as zip files. You download them, uncompress them, and distribute.
[[images/azure/artifacts.png]]

There is a naming problem that has to be managed. Download all the Linux into one folder called Linux, all Mac into a folder called Mac, and all Windows into a folder called Windows. Then the files do not overwrite (or add -2, -3) when extracted. When uploaded, Anaconda reads meta.yaml to work it out correctly. You can see the OS has been added on Anaconda.

# Uploading to Anaconda
First, create an Anaconda account and ask Steve to add you to the [Numerics88](https://anaconda.org/Numerics88) organization.

You'll need to create a local conda environment with everything we need for building. Likely you will need to install the anaconda-client (you can use either Anaconda or MiniConda2).
```bash
conda create -y -n build python=3 conda-build
conda activate build
conda install anaconda-client
```

Next, after downloading and unzipping the correct artifacts, the upload procedure is rather simple:
```bash
anaconda upload --user Numerics88 n88util-2.0.0-0.tar.bz2
```
Note that you'll be asked for your username and login the first time you run `anaconda upload`. To upload to your personal conda channel (for testing purposes, etc.) you just modify user.
```bash
anaconda upload --user <your-conda-name> n88util-2.0.0-0.tar.bz2
```

#### Helpful links
[Build Variants](https://docs.conda.io/projects/conda-build/en/latest/resources/variants.html?highlight=variants#creating-conda-build-variant-config-files),
[Anaconda compiler tools](https://docs.conda.io/projects/conda-build/en/latest/resources/compiler-tools.html),
[conda forge config yaml](https://github.com/conda-forge/conda-forge-pinning-feedstock/blob/master/recipe/conda_build_config.yaml),
[wget and tar Mac SDK](https://github.com/conda/conda-build/issues/3452),
[Mac setup on azure](https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/hosted?view=azure-devops),
[Example pure mac build](https://github.com/rdkit/rdkit/blob/master/.azure-pipelines/mac_build.yml),
[Dump all cmake variables](https://gist.github.com/drautb/5922368),
[Doing CMake right](https://pabloariasal.github.io/2018/02/19/its-time-to-do-cmake-right/)

