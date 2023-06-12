# Release Process: Overview
First we create a release on GitHub 

## Create Release on Github

1. [Create a release on Github](https://github.com/OpenFreeEnergy/openfe/releases/new)
2. The title should be the version, e.g. `v0.10.1`
3. Select "Choose Tag" and type in the new version, and click "Create new tag ... on publish" 

![image](https://github.com/OpenFreeEnergy/openfe/assets/11765982/17ffe11e-6b6f-4fae-8cb5-6d6d9e2c1b06)

4. The click "Generate Release Notes"
5. Feel free to modify the release notes to add more clarity (for example, if there is a major API change, it can be helpful to add a section telling users how to migrate to new API).

## Create Release on Conda-Forge

Either wait for the conda-forge bot to pickup the new version ([example](https://github.com/conda-forge/openfe-feedstock/pull/18)) or create a pull request ([example](https://github.com/conda-forge/openfe-feedstock/pull/29)).

## Create Docker and Apptainer Images

First, wait for the conda-forge release to 

## Create Single File Installers

Steps go here