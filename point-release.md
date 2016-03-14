There are a minimum of 22 steps that must be followed meticulously to prepare a point release update.  

Step 1: Create update branches
===========================
You must do this with the ```dials``` repository. Otherwise this is only necessary on those repositories that are changed for the update. The exact names of the branches do not really matter, but they are visible in the merge commits, so a useful name (such as ```dials-1.1.1``` or ```dials-1.1.1-brief-description-of-fix```) is useful.

To create the branches:

* **cctbx**
```
cd cctbx_project
git checkout dials-1.1
git pull --rebase
git checkout -b dials-1.1.1 # or any other name
git push origin -u
```
NB: For this you need the git repository of cctbx checked out, not the SVN repository!


* **dials**
```
cd dials
git checkout release-1.1
git pull --rebase
git checkout -b update-1.1.1 # or any other name, avoid 'release-'-prefix
git push origin -u
```

* **xia2**
```
cd xia2
git checkout dials-1.1
git pull --rebase
git checkout -b dials-1.1.1 # or any other name
git push origin -u
```

* **xia2_regression**
```
cd xia2_regression
git checkout dials-1.1
git pull --rebase
git checkout -b dials-1.1.1 # or any other name
git push origin -u
```

Step 2: Make changes
==================
Do what you usually do. In 'pure' git repository land (ie. not ```cctbx```) you can easily "cherry-pick" (copy) commits from the master branch with
```
git cherry-pick $commitid
```

With ```cctbx``` it is recommended to use
```
git cherry-pick -e $gitcommitid
```
and prepend '_cctbx r$svncommitid_' to the commit message.


Step 3: Push changes
==================
Run ```git push``` in all repositories where you modified things. Do not use ```-f```.

If you have not made any changes in ```dials``` you **must** create an empty commit by running
```
git commit --allow-empty
```
Give it a release-worthy comment, describing all the changes you made in the other repositories.


Step 4: Build and run tests
=========================
This is important, because the Jenkins tests will only run _after_ your changes are deployed.

Get ```dials_regression``` (r1309), ```phenix_regression``` (r3700), ```xia2_regression``` (branch ```dials-1.1```). Go to your ```build``` directory and run ```make reconf```

To run the tests:
```
mkdir junk
cd junk
libtbx.run_tests_parallel nproc=$(libtbx.show_number_of_processors) module=xia2_regression module=dials_regression module=xia2 module=dials module=dxtbx module=scitbx module=iotbx module=rstbx module=cctbx module=libtbx
```
Grab a cup of tea. While you are waiting you can start the next step, namely

Step 5: Initiate pull requests
============================
Go to the branch page of each repository you modified. For your convenience they are: [```cctbx```](https://github.com/xia2/cctbx/branches) [```dials```](https://github.com/dials/dials/branches) [```xia2```](https://github.com/xia2/xia2/branches) [```xia2 regression```](https://github.com/xia2/xia2_regression/branches)

Click on the ```New pull request``` button next to each of the branches you created. On the next page in the top left corner choose ```dials-1.1``` as the **base** branch (for the ```dials``` repository this is called ```release-1.1```). Your branch name will be shown next to it as the **compare** branch.

Write a sensible description and title. Click ```Create pull request```.

Step 6: Get second opinion
========================
The pull requests are visible to all other developers. Get their opinion. Let them run tests.
Check what the results of your test run were. If you, or anyone else, needs to make any further changes to your branches you do not need to create new pull requests. They will update automatically.

Step 7: Release
==============
Go to each pull request. Again, give it a proper description (ie. copy and paste from above because you already did the work in Step 5, right?). This is the text that will end up in the merge commit. Click the ```Merge pull request``` button. Then a button to delete the update branch appears. Click that, too.

Step 8: Jenkins
==============
Go to http://jenkins.diamond.ac.uk:8080/view/DIALS/ and trigger the ```DIALS 1.1 Build```. This will take a few hours. If all goes well this will automatically trigger the ```DIALS 1.1 Test``` job. But you already ran the tests, so there should not be any surprises. Right? Files are then published by the ```DIALS 1.1 Upload``` job.

Step 9: Tag release on Github
===========================
Go to https://github.com/dials/dials/releases/new. Choose ```release-1.1``` as target. Copy and paste the description eg. from the merge commit. Click ```Publish release```

That's it.