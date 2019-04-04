# Expert level
At @dagewa's suggestion, here are some recommendations for determining the `expert_level` of a parameter:
* 0 Basics: filenames, certain algorithm choices like fft1d/fft3d indexing, resolution limits etc.
* 1 Proficient user: spot-finding parameters, override geometry at import
* 2 Expert user: Things like set sigma_m, sigma_b
* 3 Developer: Almost everything else except...
* 4+ "My special advanced option, seek_and_destroy_kittens=True, do not use!"

User interfaces should make it reasonably easy to access options up to 2.

In _xia2_, his recommendation is simpler:
> For the xia2 task in ccp4i2 I have two groups: expert_level level missing or explicitly == 0 creates the basic interface, advanced additionally includes expert_level=1, and everything above that is removed entirely. This is not very fine-grained, but works ok for something like xia2.