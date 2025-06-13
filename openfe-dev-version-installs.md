# Installing Development Versions of `openfe`

 ⚠️ **Use these code versions at your own risk - they're still under development!** ⚠️


This is a guide for installing pre-release versions of `openfe`, meaning that they are not tested.

## Numpy v2 and OpenMM v8.2

Upgrading to numpy v2 and openMM v8.2 requires some additional testing by our dev team, but you can install a pre-release build with:

``micromamba install -c conda-forge/label/gufe_rc -c conda-forge/label/cinnabar_rc -c conda-forge/label/openfe_dev "openfe==1.5.0.dev0"``


## Experimental Protocols

You can install a version of OpenFE with the experimental ABFE and SepTop Protocols with:

``micromamba install -c conda-forge/label/openfe_rc "openfe=1.5.0a1"``

Tutorials for running SepTop and ABFEs can be found here:

**SepTop**: https://github.com/OpenFreeEnergy/ExampleNotebooks/blob/main/openmm_septop/python_tutorial.ipynb
**ABFEs**: https://github.com/OpenFreeEnergy/ExampleNotebooks/blob/main/abfe_tutorial/python_tutorial.ipynb


