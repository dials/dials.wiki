DUI2 is a graphical user interface for DIALS, developed in collaboration with CCP4. It is not yet released as a package, but can be run locally following these instructions. This assumes you have already installed DIALS and have a BASH shell active with the DIALS environment sourced (`. dials_env.sh`).

First install pyside2:
```
libtbx.conda install -c conda-forge pyside2
```

Clone the DUI2 repository (pre-release branch):
```
git clone -b v0.999.1 https://github.com/ccp4/DUI2.git

```

Run the DUI2 launcher script
```
dials.python DUI2/src/all_local.py
```