# Installing Development Versions of `openfe`

 ⚠️ **Use these code versions at your own risk - they're still under development! ** ⚠️


This is a guide for installing pre-release versions of `openfe`, meaning that they are not tested.

## Numpy v2 and OpenMM v8.2

Upgrading to numpy v2 and openMM v8.2 requires some additional testing by our dev team, but you can install a pre-release build with:

``micromamba install -c conda-forge/label/gufe_rc -c conda-forge/label/cinnabar_rc -c conda-forge/label/openfe_dev "openfe==1.5.0.dev0"``


## Experimental Protocols

Install ABFE and SepTop protocols that are still under development with:

``micromamba install -c conda-forge/label/openfe_rc "openfe=1.5.0a0"``


