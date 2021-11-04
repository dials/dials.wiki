DUI is a graphical user interface for DIALS, developed in collaboration with CCP4. DUI is not bundled with DIALS releases from https://dials.github.io/installation.html, but it can be installed within a release version of DIALS >= 3.7.0 fairly easily.

These instructions assume you have installed DIALS and have a BASH shell active with the DIALS environment sourced (`. dials_env.sh`).

First install pyside2:
```
libtbx.conda install -c conda-forge pyside2
```

Download a release of DUI from https://github.com/ccp4/DUI/releases, or clone the DUI repository.

Install DUI in editable mode via pip:
```
dials.python -m pip install -e /path/to/DUI
```

Generate a `libtbx.dui` dispatcher:
```
libtbx.refresh
```

Now DUI can be started with `libtbx.dui`