# Release Process: Overview
First we create a release on GitHub, then we make a release on conda-forge.
Once that process is done we can make the container images and single file installers.

## Create the release PR

Make the PR:
1. Create a new release-prep branch corresponding to the version name, e.g. `release/v1.2.0`.  Note: please follow [semantic versioning](https://semver.org/).
2. Check that all user-relevant updates are included in the `news/` rever `.rst` files. You can backfill any additional items by making a new .rst, e.g. `backfill.rst`
3. Run [rever](https://regro.github.io/rever-docs/index.html#), e.g. `rever 1.2.0`. This will auto-commit `docs/CHANGELOG.rst` and remove the `.rst` files from `news/`. 
4. Verify that`docs/CHANGELOG.rst` looks correct. Add a few sentences to summarize the changes (for example, if there is a major API change, it can be helpful to add a section telling users how to migrate to new API).
5. Make the PR and verify that CI/CD passes. 
6. Merge the PR into `main`.


## Create Release on Github

1. [Create a release on Github](https://github.com/OpenFreeEnergy/openfe/releases/new)
2. The title should be the version, e.g. `v0.10.1`
3. Select "Choose Tag" and type in the new version, and click "Create new tag ... on publish" 

![image](https://github.com/OpenFreeEnergy/openfe/assets/11765982/17ffe11e-6b6f-4fae-8cb5-6d6d9e2c1b06)

4. Then click "Generate Release Notes"
5. Replace the header title with:

```
## Changelog for humans

https://docs.openfree.energy/en/latest/CHANGELOG.html#vx-x-x

## All PRs included in this release:
```

5. Make sure "Set as the latest release" is checked, then click "Publish release":
 
![image](https://github.com/user-attachments/assets/a63cef1a-ff57-4602-93c5-fbf7d19b505d)


## Create Release on Conda-Forge

Either wait for the conda-forge bot to pickup the new version ([example](https://github.com/conda-forge/openfe-feedstock/pull/18)) or create a pull request ([example](https://github.com/conda-forge/openfe-feedstock/pull/29)).

## Create Docker and Apptainer Images

1. Wait for the conda-forge release process to finish. 
2. Check [here](https://anaconda.org/conda-forge/openfe/files) to see if the new version shows up.
3. Once the version shows up, go [here](https://github.com/OpenFreeEnergy/openfe/actions/workflows/release-docker-image.yaml) and click the "Run workflow" button, select the tag that you created for the release (on the tab next to branch) and then click "Run workflow" button. 

![image](https://github.com/OpenFreeEnergy/openfe/assets/11765982/2ce7e0ca-2d89-46eb-b919-c43b5f3ac5a2)


4. After the workflow finishes, the images should show up [here](https://github.com/OpenFreeEnergy/openfe/pkgs/container/openfe)

## Create the `conda-lock` file
1. Wait for the conda-forge release process to finish
2. Check [here](https://anaconda.org/conda-forge/openfe/files) to see if the new version shows up.
3 Once the version shows up, go [here](https://github.com/OpenFreeEnergy/openfe/actions/workflows/release-make-condalock.yaml) and click the "Run workflow" button, select the tag that you created for the release (on the tab next to branch) and then click "Run workflow" button.


## Create Single File Installers

1. Wait for the conda-forge release process to finish. 
2. Check [here](https://anaconda.org/conda-forge/openfe/files) to see if the new version shows up.
3. Once the version shows up, go [here](https://github.com/OpenFreeEnergy/openfe/actions/workflows/release-installers.yaml) and click the "Run workflow" button, select the tag that you created for the release (on the tab next to branch) and then click "Run workflow" button. 

![image](https://github.com/OpenFreeEnergy/openfe/assets/11765982/1069098b-d50d-4723-a9c2-b614f1bcd331)

### Note: The workflow now should automatically upload the single file installer, so the next steps are not needed.

4. Once the workflow finishes (both jobs need to finish) go to the "Summary" page for the workflow:

![image](https://github.com/OpenFreeEnergy/openfe/assets/11765982/485e4e74-c56e-4055-abef-639ec0b1ce0e)

5. Then scroll down to the "Artifacts" section (Note: Even if the Linux job finishes, the artifacts will not show up until both jobs are done)

![image](https://github.com/OpenFreeEnergy/openfe/assets/11765982/5454156a-40a1-4429-884d-b2094699cc38)

6. Download both artifacts and unzip them.
7. Go back to the [release](https://github.com/OpenFreeEnergy/openfe/releases) you just made and click "Edit"

![image](https://github.com/OpenFreeEnergy/openfe/assets/11765982/6a7818a7-3617-4a2a-848a-cb85a5c7ef2c)

8. Either drag the unzipped files into the box, or click the gray box to open a selection window for the files  

![image](https://github.com/OpenFreeEnergy/openfe/assets/11765982/5b612570-ba84-46b6-938a-484fe0edf5b1)

9. Wait for the files to finish uploading, then click "Update Release"

10. Make a PR into the [example notebooks repository](https://github.com/OpenFreeEnergy/ExampleNotebooks) to update the version used in `showcase/openfe_showcase.ipynb` and `.binder/environment.yml`

