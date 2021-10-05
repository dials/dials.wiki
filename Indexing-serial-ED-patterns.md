# Snapshot indexing
Construction of a 3D lattice model from individual snapshot diffraction images can be challenging. With serial electron diffraction (Serial ED) the challenge is greater because the flatness of the Ewald sphere means there is no information about the lattice along the beam direction from a single image. Various algorithms have been employed to improve indexing success in such cases. These algorithms rely on prior knowledge of unit cell constants, so that only the crystal orientation is determined.

Here is a list of algorithms we know about. We would like to benchmark these algorithms and implement the best-performing in DIALS. It may be necessary to try multiple algorithms on every image, so improving the speed of each is also important.

- `dials.index method=low_res_spot_match` - brute force, fairly slow
- `dials.index method=real_space_grid_search` - works for ED in favourable cases
- `cctbx.small_cell` - not written for ED, but has a similar concept to `low_res_spot_match`
- The indexer from `problematic` (https://github.com/stefsmeets/problematic)
- CrystFEL's PinkIndexer
- Gerhard Miehe's Program for Interpreting Electron Diffraction Patterns (PIEP)
- EDIFF (https://doi.org/10.1107/S0907444909003163 and https://doi.org/10.1107/S0021889811030731)

# Powder indexing
To index unknown samples one would require a unit cell determined externally by rotation data, or by analysis of virtual powder patterns. We need powder indexing algorithms in DIALS to deal with this second case.

# Manual indexing
Difficult indexing cases can be assisted by manual, visual indexing with a suitable GUI. This is demonstrated for the ED case by software such as [RED](https://www.mmk.su.se/zou/electron-crystallography-software/rotation-electron-diffraction-red). Programs such as `dials.reciprocal_lattice_viewer` and `dials.rs_mapper` already provide the means to view diffraction in reciprocal space. Inclusion of manual indexing tools will benefit challenging cases for both ED and X-ray diffraction, and both serial and rotation data collection.

