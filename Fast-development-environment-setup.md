To set up DIALS in the current directory run:
```bash
wget http://dials.diamond.ac.uk/diamond_builds/dials-source.tar.xz -O - | tar xJ --strip-components=2 --exclude=modules/{annlib_adaptbx,boost,cbflib,cctbx_project,dials,xia2}
python bootstrap.py --builder=dials --git-ssh -v
```

This downloads all the dependencies in one go and then runs the bootstrap script, using DLS local copies of the repositories where possible. A github SSH key must be set up for the user.

While this is running you can then open a second terminal window, go to the same location and run
```bash
git clone git@github.com:xia2/xia2_regression.git modules/xia2_regression
```