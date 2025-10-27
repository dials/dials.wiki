If you get test failures following updates in `dials` there are a number of fixes you can explore:

- make sure `dxtbx` is updated
- make sure that the format classes in `dxtbx` are correctly registered with `pip install -e .` in your `dxtbx` folder
- make sure all the `dials` entry points are correctly registered with `pip install -e .` in your `dials` folder
- make sure `cctbx-base` is up-to-date with `conda update cctbx-base` (or the `mamba` equivalent)
- (should be unnecessary) `find . -name '*.pyc' -delete` to remove old compiled Python files
- `pip install -U dials_data` to get new test files

More to follow: once these are all listed we should add them to the `bootstrap.py` script to refresh a working install