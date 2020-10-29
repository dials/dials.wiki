You have installed a DIALS environment. Good job! But someone has already made a change - and you want to have it. So how do you update your environment?

Note: All of these instructions only apply to installations set up with the DIALS [`bootstrap.py`](https://github.com/dials/dials/tree/master/installer). If you used the cctbx script then go directly to Level 6 or 7.

## Level 1: `cctbx`/`dxtbx`/`dials`/`xia2` sources
This is something you can (and probably should) do fairly regularly.
Basically, you go into each of those directories, ie.
* `modules/cctbx_project`
* `modules/dxtbx`
* `modules/dials`
* `modules/xia2`
and run `git pull --rebase` or an equivalent command.
Generally this is safe to run, although for `cctbx_project` it is advised to track the `stable` branch. (If you don't know what that means - if you bootstrapped after 2020-07-06 this is already set up for you)

This updates all existing python files, but it does not update any C++ code or dispatchers. For that you need to load your environment, go into the `build/` directory and run `make reconf`.

## Level 2: Update other sources/modules
There is other stuff in `modules/` that you may not be interested in. Generally, it is safe to leave those as they are. If you want to update them for some reason you can run `python modules/dials/installer/bootstrap.py update` to do so.

From time to time some of those modules become obsolete. For example `boost`, `clipper`, `eigen`, and `msgpack` may no longer be relevant and could even interfere with a build. This very much depends on how old your bootstrapped environment is. If you are unsure, you can always just rename those directories or move them out of `modules/` into, say, `modules_old/`.

## Level 3: Update dependency packages
_(If your environment was bootstrapped before 2020-06-04 then this does not apply to you.)_

From time to time you may want to update installed packages, or install more packages. Basically, you can update these whenever you want. Load your environment and use `conda install` as you see fit. As long as your environment is still consistent, that is. The good news is that your environment, when left alone by itself, will remain consistent. The most common way to break environment consistency is to `pip install` stuff. Don't `pip install` stuff. Use `conda install` and you should be fine.

You can install/update specific packages, you can run your environment against the current environment definition by running `conda install --file modules/dials/.conda-envs/linux.txt` (substitute `macos.txt`/`windows.txt` as needed).

Or you could update everything with `conda update --all`. When you do something on that scale though I would recommend making a backup of the `conda_base` directory, and paying close attention to what `conda` tells you it is going to do.

The one thing you **must not** update this way is the Python major/minor version (such as 3.8 to 3.9. Patch releases, 3.9 -> 3.9.1, are fine). The environment is set up so that conda should never attempt this unless you explicitly ask for it. Conda itself does very much support this, but cctbx will then shout at you until the end of time.

## Level 4: Rebuild dials from scratch
Not entirely sure why you would want to do that, but here goes:
If you suspect you have superfluous leftovers in your `build/` directory you can remove it (or rename it) and run `bootstrap.py build`, which gives you a brand new `build/` directory. Note that this will use whatever environment you currently have. Any cctbx modules you installed previously will need to be re-configured (such as for example `dials_scratch`)

You can probably achieve the same result with much less collateral damage by running `make clean; make reconf` in the `build/` directory.

## Level 5: Rebuild the conda environment from scratch
This gives you a brand new conda environment will lots of new and exciting packages and language features. Remove (or rename) the `conda_base/` directory to start with. I would also strongly recommended to remove (or rename) the `build/` directory, as you will be building against a completely new environment. See the previous section for the related gotchas. You can then run `bootstrap.py base build` to recreate the environment, and at this point you can also change the Python version if you wish.

## Level 6: Only keep the bits you want
This will allow you to get rid of ancient, unsupported, possibly unused directories in `modules/`, while at the same time keeping those wonderful local branches that you spent so much time on. Rename your `modules/` directory to `modules_old/`, run `bootstrap.py` without options and then move the module directories you want to keep back into place. Reconfigure the modules you care about and don't forget to run `libtbx.precommit install` at the end to round things off.

## Level 7: Scorched earth
Ironically this is the easiest one of all. `rm -rf` and then run `bootstrap.py`

## And what about the `miniconda` directory?
This is a temporary conda environment we use to set up the real `conda_base` environment. The recommendation is to just keep it around and leave it alone, as it will speed up the next time you run `bootstrap base`. However if you are short on disk space you can just delete it - it is not a runtime dependency and will simply be recreated when needed.