A major DIALS release is an X.Y release where X or Y is incrementing. For X.Y.Z
release processes, please see
https://github.com/dials/dials/wiki/point-release. We call a "Major" release
one where X changes, and a "Minor" one where Y changes. Z releases are "Patch"
releases. Here we will be using "3.0" as an example. Obviously this is whatever
your actual release number is.

There are several phases of preparing a DIALS major or minor release:
- Updating the dependency mirror repositories (if necessary)
- Preparing repository branches, tags and commits
- Updating/creating Jenkins jobs to build and test the release branch

### Table of Contents
   * [Quick Summary](#quick-summary)
   * [Repository Tags and Branch Structure](#repository-tags-and-branch-structure)
   * [Making a Minor Release - Repositories](#making-a-minor-release---repositories)
      * [Dials](#dials)
      * [DXTBX](#dxtbx)
      * [XIA2](#xia2)
      * [cctbx_project](#cctbx_project)
      * [Pinned dependencies - annlib, ccp4io, etc](#pinned-dependencies---annlib-ccp4io-etc)
   * [Update Diamond-internal Jenkins Jobs](#update-diamond-internal-jenkins-jobs)

# Quick Summary

Major repositories are versioned to the release - `cctbx_project`, `dxtbx`, `dials`, `xia2`. Supporting repositories, `ccp4io` etc, only have release branches and exist for the purpose of pinning versions for dials releases.

Release tags and branches go onto `github.com/dials/*` repositories. `dxtbx`, `cctbx-project` and `dials` have:

- **dials-next** - Commits to go into release
- **dials-next-2.2** - LTS next-branch for past release
- **dials-3.0** - Latest patch release for 3.0 minor branch

# Repository Tags and Branch Structure

We use a structure in DIALS for release branches and prepared backported
commits ready for inclusion in the next release. The structure for the main
DIALS repository is the template, and other repositories mirror the structure.
A release in DIALS has, by convention, several special commits, branches and
tags:
```
        (towncrier for 3.0)
            ┊
o───M───o───T───o───o───o───o  master (v3.dev-6)
    ┊        ╲
 tag:v3.dev   ╲   o───o───o───o───o───o───o  dials-next
               ╲ ╱         ╲           ╲
                R───────────P───────────P    dials-3.0
                ┊           ┊           ┊
         tag:v3.0.0      (3.0.1)     (3.0.2)
```
More recent commits are to the right, branches are labelled at the end of their
commit chains, tags are prefixed "tag:" and diagram annotations that don't
represent these are in brackets.


Several special-meaning commits and tags:
- **M** is the major-version commit in the past that marks the switch from
  DIALS 2 to DIALS 3 development. It updates the dials internal version logic
  so that even if there is no repository, `dials.version` knows it is now v3.
  This commit has an [annotated] tag named **v3.dev** so that `git describe`
  will give a usable version identifier - e.g. "v3.dev-6" for the master branch
  in this example. This commit and tag _only_ exists on DIALS, and is created
  once per major version.
- **T** is the [towncrier] commit. This builds the release notes for the
  major/minor release. This happens on the main branch, before splitting a
  release branch (and on dxtbx and xia2, may _be_ the only new commit for a
  release)
- **R** is the minor-release preparation commit. This updates the internal
  version identifier to "v3.Y", and rewrites the bootstrap references to point
  to release-frozen copies of dependency repositories.
- **v3.0.0** is a tag pointing to the actual commit used as the public minor=0
  release commit. This is _usually_ the same commit as R, but from this point
  forwards commits must be handled under the point-release conventions.
- **dials-3.0** is a branch tracking the patch releases to the 3.0 minor
  release. Each commit **P** (following the _first parent_) on this branch is a
  separate, numbered minor release. They designate 3.0.1, 3.0.2 etc on the
  branch, although these patches don't have explicit tags
- **dials-next** is a branch tracking patch release backports. Any changes that
  are planned to go into the next release are cherry-picked onto this branch,
  and this branch is merged into the dials-3.0 branch when a release is made.
  See the patch release documentation for details. We only have one of these
  branches, for LTS releases we make a copy e.g. **dials-next-2.2**.


[annotated]: https://git-scm.com/docs/git-tag#Documentation/git-tag.txt--a
[towncrier]: https://github.com/twisted/towncrier

# Making a Minor Release - Repositories

Instructions per-repository are here, but they don't have to be done
simultaneously or in order - though obviously you want the actual versions that
make it into release to match up.

The repositories you have to deal with are:

- **dials/dials** has towncrier, a dials-3.0 and dials-next branches, and a dials-3.0.0 tag
- **xia2/xia2** has a towncrier commit, and the branches

dxtbx and cctbx_project have copies of the repositories in the dials/
organisation - only these copies have the branches:
- **dials/dxtbx** _only_ - has a towncrier commit and the release and -next branches
- **dials/cctbx_project** _only_ - has the release and -next branches

In addition, there are a slew of upstream dependencies that have copies in the
dials organisation - anything used in the `bootstrap.py` file
- **dials/annlib**
- **dials/ccp4io**
- etc

These only have a dials-3.0 branch, but because we don't do backports to these
they don't have a dials-next branch.

## Dials

1. Run towncrier to build the release notes and commit the results to the master
branch (`libtbx.pip install towncrier` if you do not have it already)
```
libtbx.towncrier --name DIALS --version 3.0
git commit -m "Towncrier for DIALS 3.0

libtbx.towncrier --name DIALS --version 3.0"
```

2. Make the release branch
```
git checkout -b dials-3.0
```
3. Alter the bootstrap, travis and version scripts to point to the
   dials-organisation repositories for all of the dependencies. As an example,
   see the dials-2.2 commit [here](https://github.com/dials/dials/commit/fdf98e0002e812471995019d87f41bdd8018c81f). Commit these changes onto the
   dials-3.0 branch you created above.
4. Continue to other repositories and updating travis. Once the release has been
   verified to be working you can continue on with the next step
5. Make an annotated tag pointing to this commit as the release, with a message
   giving the tagged packages that should be use with it, and the commit number
   of dials-regression (if it is still used):
```
git tag -a v3.0.0 -m "DIALS 3.0.0 release

recommended to use together with the relevant dials-3.0 branches of
* dials/cctbx
* dials/cbflib
* dials/dxtbx
* xia2/xia2
and for testing
* dials_regression 1941"
```
6. Move the dials-next branch to the release branch:
```
git branch -f dials-next HEAD
```

## DXTBX

DXTBX and XIA2 are simpler than DIALS, they have the towncrier commit and the
minor-release and dials-next branch, but normally no specific release commit
is necessary.

So, for dxtbx:
```
cd dxtbx
libtbx.towncrier --name DIALS --version 3.0
git commit -m "Towncrier for DIALS 3.0

   libtbx.towncrier --name DIALS --version 3.0"
```
And now create and push the new branches to the upstream dials repository for
dxtbx.

**IMPORTANT: DO NOT PUSH DIALS RELEASE BRANCHES TO cctbx/dxtbx, only dials/dxtbx**

```
git remote add dials-dxtbx git@github.com:dials/dxtbx.git
git branch -f dials-next HEAD
git branch dials-3.0
git push dials-dxtbx -f dials-next dials-3.0
```


## XIA2

For XIA2, you update the release notes with the XIA2 version also - so make sure
you know what the XIA2 version is:
```
cd xia2
libtbx.towncrier --version "0.6.446 (DIALS 3.0.0)" --name xia2
git commit -m "Towncrier for DIALS 3.0

libtbx.towncrier --version '0.6.446 (DIALS 3.0)' --name xia2"
```
For XIA2, there is no separate upstream repository so the branches can go to
the normal xia2/xia2 repository:
```
git branch -f dials-next HEAD
git branch dials-3.0
git push origin -f dials-next dials-3.0
```

## cctbx_project

This has a dials-next and dials-3.0 branch, but **no** towncrier commit. In
addition, like dxtbx, only the dials/cctbx_project repository should have the
branches.

**IMPORTANT: DO NOT PUSH DIALS RELEASE BRANCHES TO cctbx/cctbx_project,
  only dials/cctbx_project**

```
git remote add dials-cctbx git@github.com:dials/cctbx_project.git
git branch -f dials-next HEAD
git branch dials-3.0
git push dials-cctbx -f dials-next dials-3.0
```

## Pinned dependencies - annlib, ccp4io, etc

All of the cctbx-required dependencies have copies in the github.com/dials
organisation namespace. These need to be updated to whatever version is used by
cctbx and DIALS, and then have a dials-3.0 branch created.

At time of writing this is in place for the repositories:
- https://github.com/dials/annlib
- https://github.com/dials/cbflib
- https://github.com/dials/ccp4io
- https://github.com/dials/ccp4io_adaptbx
- https://github.com/dials/clipper
- https://github.com/dials/eigen
- https://github.com/dials/gui_resources
- https://github.com/dials/iota
- https://github.com/dials/tntbx

A rough script to (freshly) checkout each of these and push a dials-3.0 branch is:
```
for dep in annlib annlib_adaptbx cbflib ccp4io ccp4io_adaptbx clipper gui_resources tntbx; do
  if [[ ! -d "$dep" ]]; then git clone git@github.com:dials/$dep; fi
  pushd $dep
  git push origin master:dials-3.0
  popd
done
```
Make sure you know what this is doing before using it, and it won't make sure
that each of these is up-to-date with their respective sources.

# Update Diamond-internal Jenkins Jobs

Jenkins has several sets of jobs:

 * builds to do with master - everything starting with a digit
 * builds to do with the last release (2.2.x) - starting with "DIALS 2.2" (tracking dials-2.2)
 * builds to do with the next release (tracking dials-next). These run every 24
   hours:
   - "DIALS RC * Tests" - run tests directly, report back to Github
   - "DIALS RC * Installer*" - make an installer, then deploy and test in separate location
 * DIALS Release Upload - takes the last built release installers and dumps them into eg https://dials.diamond.ac.uk/diamond_builds/release-2.2.4/

## Extra validation steps
- Make sure cctbx_project has the commit https://github.com/dials/cctbx/commit/f217ceb32920ff4547e1cd7b26cb94e9ae3328d0 cherry-picked, to disable a broken test
- Ensure that the `dials/dials-next` commit has been fast-forwarded to match the `dials-3.x` release branch (this will break the RC tests if not)