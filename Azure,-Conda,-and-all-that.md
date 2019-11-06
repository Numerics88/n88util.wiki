This is a short description of how the build system works. These notes can be modified as time goes on to account for changes in Azure, conda, github, or anything else. These notes are relevant for the repositories [n88util](https://github.com/Numerics88/n88util), [pQCTIO](https://github.com/Numerics88/pQCTIO), [AimIO](https://github.com/Numerics88/AimIO), [n88tools](https://github.com/Numerics88/n88tools) and [vtkbone](https://github.com/Numerics88/vtkbone).

# Working with GitHub
The basic workflow is as follows:
* Create a local branch
* Do your work
* Push to remote
* Create pull request at Numerics88/software
* If all tests pass, merge into

# Versioning software
Since these projects were originally built using CMake, versioning is a bit of a pain. If you feel like fixing this, please do. Below is a checklist to make sure everything goes smoothly.
* Merge your last commit to master, making sure you're happy with that this will be version X.X.X forever.
* Locally, pull that commit.

First, we update the files
* 

Second, we tag the repository
* 


# Azure
[Azure development operations](https://azure.microsoft.com/en-ca/services/devops/) is a collection of tools for, well, developing code. We are primarily using their [Azure Pipeline](https://azure.microsoft.com/en-ca/services/devops/pipelines/) service. If you need access, ask Steve to add you to the n88 project from the Azure devops page.

The general idea is to build the project, test the project, and create a conda package all in one. To avoid headaches, we do all this through conda-build. The advantage with using conda-build is that the whole process (new version up to conda release) is centralized. The disadvantage is that it can be VERY slow to test your projects. This isn't such an issue as you should have tested your projects locally first.

The files relevant to the azure build are:
* azure-pipelines.yml
* .azure-pipelines/azure-pipelines-linux.yml
* .azure-pipelines/azure-pipelines-osx.yml
* .azure-pipelines/azure-pipelines-win.yml

Essentially, on any pull request or commit to master, azure-pipelines.yml creates a linux, osx, and win job using their respective files. There are small nuances in each about how exactly to build and upload the artifact.



# Finding and Uploading Conda Packages
First, create an Anaconda account and ask Steve to add you to the [Numerics88](https://anaconda.org/Numerics88) organization.

You'll need to create a conda environment with everything we need for building.
```bash
conda create -y -n build python=3 conda-build
conda activate build
```

```bash
anaconda upload --user Numerics88 n88util-2.0.0-0.tar.bz2
```

