To update the HDF5 library without going through the entire bootstrap process you can use these commands (after sourcing the DIALS environment, obviously):

```bash
# This example updates to version 1.10.1 of the HDF5 library
wget https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.10/hdf5-1.10.1/src/hdf5-1.10.1.tar.bz2
tar xvfj hdf5-1.10.1.tar.bz2
cd hdf5-1.10.1
./configure --enable-build-mode=production --prefix=$(libtbx.show_build_path)/../base
make
make install
HDF5_DIR=$(libtbx.show_build_path)/../base dials.python -m pip install h5py --no-binary=h5py --upgrade --upgrade-strategy only-if-needed --force-reinstall
```

To show the installed versions of the HDF5 library and h5py:
```
dials.python -c "import h5py; print h5py.version.hdf5_version; print h5py.__version__"
```