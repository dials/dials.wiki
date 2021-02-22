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
wget -v https://raw.githubusercontent.com/dials/dials/master/installer/bootstrap.py -outfile bootstrap.py
```

and now simply run it with Python:
```
python.exe .\bootstrap.py
```
this should run to completion with the message
```
Bootstrap success: update, base, build
```

## Tests
Set up the DIALS environment in a console by running
```
dials.bat
```
This current works in a `cmd.exe` console only, not in PowerShell.

If you have access to the DIALS regression data, ensure this is unpacked under the `modules\` directory and run
```
libtbx.configure modules\dials_regression
```
The Windows console is awful for scrolling back (even after increasing buffers), so it is recommended to install `pytest-html` to generate HTML reports
```
conda install pytest-html
```
Now run DIALS tests. There are sometimes problems with file locks while regression data are downloaded, leading to test failures with errors like `OSError: [Errno 36] Resource deadlock avoided`. It might be worth running the tests without `-n auto` the first time to try to download the required data sequentially. After that, the following commands _should_ work fine:
```
cd modules\dials
pytest --regression --runslow -n auto --html=dials-report.html --self-contained-html
```
This command sometimes stalls at the end of the test run, requiring Ctrl-C to exit. There are numerous failures, which we are working towards fixing
```
======== 45 failed, 943 passed, 2 skipped, 3 xfailed, 8 xpassed, 11 warnings, 160 errors in 281.21s (0:04:41) =========
```
Also run tests for dxtbx (which does not use `--runslow`)
```
cd ..
cd modules\dxtbx
pytest --regression -n auto --html=dxtbx-report.html --self-contained-html
```
To run tests that are skipped due to `xfail` markers, add `--runxfail` to the pytest command. Note that this currently crashes Python during the test `test_dlsnxs2cbf.py`.

![](https://i.imgur.com/LiTfx75.png)

There are also some test failures in tests that are expected to pass, but we are working on reducing this number:
```
========================= 6 failed, 500 passed, 24 skipped, 4 xfailed, 237 warnings in 22.62s =========================
```