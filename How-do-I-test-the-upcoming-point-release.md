Essentially go into your ```module``` directory and run the following.
**Warning:** This will remove all uncommitted changes to your source repositories.

```
cd cctbx_project
git remote add dials git@github.com:dials/cctbx.git
git fetch dials
git checkout dials/dials-next
git reset --hard dials/dials-next
cd ../dials
git fetch
git checkout dials-next
git reset --hard dials-next
cd ../xia2
git fetch
git checkout dials-next
git reset --hard dials-next
cd ../../build
make
```

To get back to your normal environment run ```git checkout master``` in the git repositories.