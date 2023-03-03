We are working towards full support for DIALS on Windows. This page provides instructions for building and testing a developer install.

## Dependencies
- Install git from https://git-scm.com/download/win
- Install Python from the Microsoft Store, currently Python 3.9.1
- Install Visual Studio 2019 Community edition from https://visualstudio.microsoft.com/vs/community/

This was tested with VS2019 installer `vs_community__1719487712.1612278598.exe`. During set up select "Desktop development with C++". This provides:
> :heavy_check_mark: C++ core desktop features
>
> :heavy_check_mark: IntelliCode

and a pre-selected list of optional extras:

> :heavy_check_mark: MSVC v142 - VS 2019 C++ x64/x86 build tools (v14.28)
>
> :heavy_check_mark: Windows 10 SDK (10.0.18362.0)
>
> :heavy_check_mark: Just-In-Time debugger
>
> :heavy_check_mark: C++ profiling tools
>
> :heavy_check_mark: C++ CMake tools for Windows
>
> :heavy_check_mark: C++ ATL for latest v142 build tools (x86 & x64)
>
> :heavy_check_mark: Test Adapter for Boost.Test
>
> :heavy_check_mark: Test Adapter for Google Test
>
> :heavy_check_mark: Live Share
>
> :heavy_check_mark: C++ AddressSanitizer (Experimental)

In addition the following options were selected:
> :heavy_check_mark: MSVC v141 - VS 2017 C++ x64/x86 build tools (v14.16)
>
> :heavy_check_mark: MSVC v140 - VS 2015 C++ build tools (v14.00)

## Build

To build from the command line, use either the "Developer Command Prompt for VS 2019" or the "Developer PowerShell for VS 2019", which have the environments set up correctly. In a fresh directory, obtain the `bootstrap.py` script. In PowerShell that can be done with this command:

```
wget -v https://raw.githubusercontent.com/dials/dials/main/installer/bootstrap.py -outfile bootstrap.py
```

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
As of 2021-07-08 the final output should read something like:
```
========================= 1173 passed, 4 skipped, 2 xfailed, 35 warnings in 410.24s (0:06:50) =========================
```
Also run tests for dxtbx
```
cd ..
cd modules\dxtbx
pytest -n auto --regression --html=dxtbx-report.html --self-contained-html
```
Results as of 2021-06-11:
```
==================== 1 failed, 522 passed, 19 skipped, 4 xfailed, 61 warnings in 75.28s (0:01:15) =====================
```

This failure was in `tests\test_imageset.py`

:warning: As of 2021-07-08 I get 13 test failures, not 1. I'm investigating why this is so.


