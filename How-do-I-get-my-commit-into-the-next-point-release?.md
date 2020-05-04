Currently we [release a new version of DIALS](https://github.com/dials/dials/releases/) [on average every 3 months](https://github.com/dials/dials/wiki/Version-history), with the schedule somewhat correlated to the Diamond Light Source operations calendar. Sometimes there is a need to distribute changes on a faster time-scale, and for this we have point releases (e.g. 1.2.**3**). We tend to do these on a [fortnightly](https://en.wikipedia.org/wiki/Fortnight) basis.

To get your commit into the next point release it needs to go into a special branch named _dials-next_, where we collect commits between point releases.

DIALS and xia2
--------------
First, commit and push your changes to the master branch as usual.

After pushing your changes make a note of the commit id. (You can, eg. get the last three commit ids with ```git log -3```)

You then need to switch to the ```dials-next``` branch. Because this branch is a bit odd (it jumps between releases) the best way to get to a clean state is ```git fetch; git checkout dials-next; git reset --hard origin/dials-next```.

Now you can choose which commits you want to go into the next point release. For each commit run
```git cherry-pick 1234567890abcdef``` - of course replacing the commit id with the one you noted earlier.
If you want to copy multiple commits you need to run the command multiple times, and in the order you want the commits to be in.

When you are done push the changes with ```git push``` (if you get any conflicts at this stage ```git pull --rebase; git push``` should do the trick), and then you can go back to the master branch with ```git checkout master```.

The changes should then be picked up and tested by Jenkins once a day.

CCTBX and dxtbx
---------------

It is minimally more complex with the [CCTBX](https://github.com/cctbx/cctbx_project) and [dxtbx repositories](https://github.com/cctbx/dxtbx), as we do not clobber them with DIALS release branches. The _dials-next_ branch lives inside [DIALS copies of the CCTBX](https://github.com/dials/cctbx) and [dxtbx repositories](https://github.com/dials/dxtbx). To get access to this repository go to your normal ```cctbx_project```/```dxtbx``` directory and run 
```git remote add dials git@github.com:dials/cctbx.git``` or ```git remote add dials git@github.com:dials/dxtbx.git``` respectively. You only need to do this once per repository.

To get a clear dials-next branch you then need to run ```git fetch dials; git checkout dials-next; git reset --hard dials/dials-next``` (note that this is different from the **origin**/dials-next used above).

Finally, follow the remaining steps as above to cherry-pick commits over.