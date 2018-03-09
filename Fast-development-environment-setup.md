To set up DIALS in the current directory run:
```bash
wget http://dials.diamond.ac.uk/diamond_builds/dials-source.tar.xz -O - | tar xJ --strip-components=2 --exclude=modules/{annlib_adaptbx,boost,cbflib,cctbx_project,dials,xia2}
python bootstrap.py --builder=dials --git-ssh -v
```

This downloads all the dependencies in one go and then runs the bootstrap script, using DLS local copies of the repositories where possible. A github SSH key must be set up for the user.

Once bootstrap has completed you can run
```bash
git clone git@github.com:xia2/xia2_regression.git modules/xia2_regression
. build/setpaths.sh
libtbx.configure xia2_regression
xia2_regression.fetch_test_data_local.sh
```
to set up xia2_regression and dials_regression. Don't forget to
```bash
cd modules/dials_regression
svn switch --relocate svn+ssh://mgerstel@cci.lbl.gov/dials_regression/trunk svn+ssh://XXXXXX@cci.lbl.gov/dials_regression/trunk
```
with ```XXXXXX``` replaced by your CCI user name.