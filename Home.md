Development
-----------
[[How do I get my commit into the next point release?]]

[[Exploring test failures after an update]]

Release process
----------------
Repositories
* cctbx_project
* dxtbx
  * these repos ^^ have a copy in the dials organisation, only that copy has release branches
* dials
* xia2
  * have release branches in the main repository
* bunch of helper repos
  * https://github.com/dials/ccp4io et al.
  * only release branches

Branches
 * dials-3.0 to be made
 * dials-3.0.1 won't happen
 * dials-next is the one leading to the next point release (3.0.1, but also 3.0.0)
 * because we have an LTS running we also need a 
dials-next-2.2

Jenkins
 * builds to do with master - everything starting with a digit
 * builds to do with the last release (2.2.x) - starting with "DIALS 2.2" (tracking dials-2.2)
 * builds to do with the next release (tracking dials-next)
   "DIALS RC * Tests" - run tests directly, report back to Github
   "DIALS RC * Installer*" - make an installer, then deploy and test in separate location
 * DIALS Release Upload 
   takes the last built release installers and dumps them into eg https://dials.diamond.ac.uk/diamond_builds/release-2.2.4/



[[How do I make a Major or Minor release? (X.Y)|Making-an-X.Y-DIALS-Release]]  
[[How do I make a point release (1.1.z)|point-release]]