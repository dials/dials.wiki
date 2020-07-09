Most DIALS programs work with experiment lists, reflections tables or both, and take libtbx PHIL commands as input. While it would be possible to write the code for this each time you write a program, this would be inefficient so there is some "boilerplate" we have which makes this simpler. This is tested automatically and therefore kept up to date. The current `boilerplate.py` example script can be found here:

https://github.com/dials/dials/blob/master/doc/examples/boilerplate.py

This should be used as the start point for writing a new DIALS program.