# Expert level
At @dagewa's suggestion, here are some recommendations for determining the `expert_level` of a parameter:
* 0 Basics: filenames, certain algorithm choices like fft1d/fft3d indexing, resolution limits etc.
* 1 Proficient user: spot-finding parameters, override geometry at import
* 2 Expert user: Things like set sigma_m, sigma_b
* 3 Developer: Almost everything else except...
* 4+ "My special advanced option, seek_and_destroy_kittens=True, do not use!"

User interfaces should make it reasonably easy to access options up to 2.