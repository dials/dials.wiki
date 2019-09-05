Currently we [release a new version of DIALS](https://github.com/dials/dials/releases/) on average every 3 months, with the schedule somewhat correlated to the Diamond Light Source operations calendar. Sometimes there is a need to distribute changes on a faster time-scale, and for this we have point releases (e.g. 1.2.**3**). These happen when needed, and are not on any specific schedule.

To get your commit into the next point release it needs to go into a special branch named _dials-next_, in which we collect commits between point releases.

Lazy version
-------------
Please go to the [point release updates project](https://github.com/dials/dials/projects/6) and add either a note (which MUST include a link to the relevant commit on the master branch), or an issue (where your commit comment MUST refer to the issue) to the _"To Do"_ column. This can refer to dials, cctbx, or xia2 commits. The note/issue should ideally also include a 1-line-summary of the change for release notes. (And no, _"bugfix"_ is not acceptable.)

$SOMEONE will then pick up the change for the next point release.

If you know what you are doing - DIALS and xia2
------------------------------------------------
First, commit and push your changes to the master branch as usual.

Then, as above, go to the [point release updates project](https://github.com/dials/dials/projects/6) and add either a note (which MUST include a link to the relevant commit on the master branch), or an issue (where your commit comment MUST refer to the issue) to the _"To Do"_ column. This can refer to dials, cctbx, or xia2 commits.

After pushing your changes make a note of the commit id. (You can, eg. get the last three commit ids with ```git log -3```)

You then need to switch to the ```dials-next``` branch. Because this branch is a bit odd (it will jump between releases) the best way to get to a clean state is ```git fetch; git checkout dials-next; git reset --hard origin/dials-next```.

Now you can choose which commits you want to go into the next point release. For each commit run
```git cherry-pick 1234567890abcdef``` - of course replacing the commit id with the one you noted earlier.
If you want to copy multiple commits you need to run the command multiple times, and in the order you want the commits to be in.

When you are done push the changes with ```git push``` (if you get any conflicts at this stage ```git pull --rebase; git push``` should do the trick), and then you can go back to the master branch with ```git checkout master```.

The changes should then be picked up and tested by Jenkins.

Now go to the [point release updates project](https://github.com/dials/dials/projects/6) once more and move your note/issue to the _cherry-picked_ column.

For CCTBX
----------

It is minimally more complex with the [CCTBX repository](https://github.com/cctbx/cctbx_project), as we do not clobber the CCTBX project repository with DIALS release branches. The _dials-next_ branch lives inside a [DIALS copy of the CCTBX repository](https://github.com/dials/cctbx). To get access to this repository go to your normal ```cctbx_project``` directory and run 
```git remote add dials git@github.com:dials/cctbx.git```. You only need to do this once.

To get a clear dials-next branch here, run ```git fetch dials; git checkout dials-next; git reset --hard dials/dials-next``` (note that this is different from the **origin**/dials-next used above).

Then follow the remaining steps as above.

Cherry-picking into 1.14 dxtbx (across repositories)
----------------------------------------------------

1.14 dxtbx lives in the cctbx_project repository, whereas >1.14 lives in the dxtbx repository. To cherry-pick changes across run one the following in the source repository (dxtbx):
```bash
git format-patch HEAD^  # to cherry-pick the latest commit

git format-patch HEAD~4  # to cherry-pick the last 4 commits

git format-patch 111111..222222  # to cherry-pick every commit after 111111 up to and including 222222

git format-patch -1 <commit>  # to cherry-pick just a single commit
```

This creates a bunch of 0001, 0002, 0003, ... files.
Go to the target repository (cctbx_project) and
```bash
git checkout dials-next
git pull --rebase
git am --directory=dxtbx path/to/00*.patch   # --directory adds a common prefix to all patch paths
```