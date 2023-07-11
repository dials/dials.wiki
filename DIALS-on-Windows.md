We are working towards full support for DIALS on Windows. This page provides instructions for building and testing a developer install.

## Dependencies
- Install git from https://git-scm.com/download/win
- Install Python from the Microsoft Store (I got Python 3.9.13)
- Install Build Tools for Visual Studio 2019 (Microsoft Visual C++ 14.2), as linked from from https://wiki.python.org/moin/WindowsCompilers

During Visual Studio set up select "Desktop development with C++". I also selected the Windows 10 SDK.

## Build

To build from the command line, use the "Select x64 Native Tools Command Prompt for VS 2019", which has the environment set up correctly. Obtain the `bootstrap.py` script from https://raw.githubusercontent.com/dials/dials/main/installer/bootstrap.py and put it in a fresh directory, which will be the parent directory of your build.

and now simply run it with Python:
```
python.exe .\bootstrap.py
```
If all is well, this should run to completion with the message:
```
Bootstrap success: update, base, build
```

## Adding regression data
Set up the DIALS environment in a console by running
```
dials.bat
```
This currently works in a `cmd.exe` console only, not in PowerShell.

If you have access to the DIALS regression data, ensure this is unpacked under the `modules\` directory and run
```
libtbx.configure modules\dials_regression
```
To update the build without running `bootstrap.py` again, change to the `build\` directory and enter:
```
libtbx.refresh
libtbx.scons
```
## Tests
The Windows console using `conhost.exe` is awful for scrolling back (even after increasing buffers), so it is recommended to install `pytest-html` to generate HTML reports. The new [Windows Terminal](https://devblogs.microsoft.com/commandline/windows-terminal-1-0/) may provide a better experience, though we have not tested that yet.
```
conda install pytest-html
```

:warning: There are problems with `pytest-html` version 3.2.0, explained here https://github.com/pytest-dev/pytest-html/issues/559. Until this is resolved, installing version 3.1.1 instead is recommended: `conda install pytest-html=3.1.1`

Now run DIALS tests. It is recommended to use `pytest-xdist`, by supplying the option `-n auto`. If `pytest-xdist` is *not* used, that is if the `-n` flag is *not* passed, one test may hang indefinitely, for unclear reasons. It is *not* recommended to install `pytest-sugar`. This produces broken console output on Windows.

```
cd modules\dials
pytest -n auto --regression --html=dials-report.html --self-contained-html
```
As of 2023-07-11 the final output should read something like:
```
=================================== 3 failed, 1370 passed, 5 skipped, 6 xfailed, 2 xpassed, 3 warnings in 799.34s (0:13:19) ====================================
```
Also run tests for dxtbx
```
cd ..
cd modules\dxtbx
pytest -n auto --regression --html=dxtbx-report.html --self-contained-html
```
Results as of 2023-07-11:
```
============================================= 740 passed, 21 skipped, 7 xfailed, 16 warnings in 111.80s (0:01:51) ==============================================
```

This failure was in `tests\test_imageset.py`

:warning: As of 2023-07-11 I get 13 test failures, not 1. I'm investigating why this is so.


