There are various algorithms for indexing serial electron diffraction patterns. The very flat Ewald sphere in ED dictates that a snapshot diffraction pattern at a single orientation contains only two-dimensional information. Therefore, these algorithms usually require prior knowledge of the cell.

Here is a list of algorithms we know about, for future benchmarking:

- `dials.index method=low_res_spot_match` - brute force, fairly slow
- `dials.index method=real_space_grid_search` - works for ED in favourable cases
- `cctbx.small_cell` - not written for ED, but has a similar concept to `low_res_spot_match`
- The indexer from `problematic` (https://github.com/stefsmeets/problematic)
- CrystFEL's PinkIndexer
- Gerhard Miehe's Program for Interpreting Electron Diffraction Patterns (PIEP)
- EDIFF (https://doi.org/10.1107/S0907444909003163 and https://doi.org/10.1107/S0021889811030731)