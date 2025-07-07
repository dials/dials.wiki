Within a reflection table, each reflection may have one or more flags to highlight key properties.
The flags are simply stored as column of integers.
In its binary representation, each bit of the integer value for a given reflection corresponds to a specific flag label.
The assignment of bit values to specific labels is in [`array_family/reflection_table.h`](/dials/dials/blob/main/src/dials/array_family/reflection_table.h#L80).
Each flag has a somewhat human-readable representation as a flags type, defined in [`array_family/boost_python/flex_reflection_table.cc`](/dials/dials/blob/main/src/dials/array_family/boost_python/flex_reflection_table.cc#L976-L1009).
In addition, certain combinations of flags are grouped as composite flags.

Reflection flags should not be confused with [shoebox pixel masks](shoebox_pixel_masks), which denote properties of individual pixels within a shoebox.

| Flag name     |  &nbsp;&nbsp;&nbsp;Value&nbsp;&nbsp;&nbsp; | Meaning | Commonly set by | Commonly queried by |
| ------------------------------------ |:-------------------:| ------- | --------------- | ------------------- |
| `predicted`                          | 1 << 0              | The reflection is a predicted one.  | dials.import_xds  | dials.refine  |
| `observed`                           | 1 << 1              | The reflection is an observed one.  | -  | -  |
| `indexed`                            | 1 << 2              | The reflection has been indexed.  | dials.index  | dials.index, dials.integrate, dials.report, dials.still_process  |
| `used_in_refinement`                 | 1 << 3              | The reflection is used for experimental model refinement.  | dials.refine, dials.two_theta_refine  | dials.refine, dials.refine_bravais_settings, dials.report  |
| _Unused_                             | 1 << 4              | -  | -  | -  |
| `strong`                             | 1 << 5              | The reflection is a strong one.  | dials.import_xds, dials/flex_ext.py  | dials.detect_blanks, dials.index, dials.report, dials.two_theta_refine   |
| `reference_spot`                     | 1 << 6              | The observed reflection is found to match with a predicted one.  | dials/flex_ext.py  | dials.report  |
| `dont_integrate`                     | 1 << 7              | The reflection is not to be used for integration. | dials.integrate  | dials.integrate  |
| `integrated_sum`                     | 1 << 8              | The reflection is integrated using summation.  | dials.indexed_as_integrated, dials.integrate, dials.reindex  | dials.anvil_correction, dials.integrate, dials.report  |
| `integrated_prf`                     | 1 << 9              | The reflection is integrated using profile-fitting.  | dials.import_xds, dials.integrate  | dials.integrate, dials.report, dials.scale  |
| `integrated`                         | 1 << 8 \|<br>1 << 9 | Composite: The reflection is integrated using summation _and_ profile-fitting.   | dials.import_xds, dials.scale  | dials.anvil_correction, dials.detect_blanks, dials.integrate, dials.report, dials.scale, dials.two_theta_refine  |
| `overloaded`                         | 1 << 10             | The pixel is overloaded.  | dials/flex_ext.py  | dials.refine, dials.report  |
| `overlapped_bg`                      | 1 << 11             | The background overlaps other shoebox(es). | -  | -  |
| `overlapped_fg`                      | 1 << 12             | The foreground overlaps other shoebox(es). | -  | -  |
| `in_powder_ring`                     | 1 << 13             | The spot is in a powder ring.  | dials.integrate  | dials.filter_reflections, dials.integrate, dials.report  |
| `foreground_includes_bad_pixels`     | 1 << 14             | The foreground includes bad pixels.  | dials/flex_ext.py | dials.integrate, dials.report  |
| `background_includes_bad_pixels`     | 1 << 15             | The background includes bad pixels.  | dials/flex_ext.py  | dials.report  |
| `includes_bad_pixels`                | 1 << 14 \|<br>1 << 15 | Composite: The foreground _and_ background both include bad pixels. | -  | -  |
| `bad_shoebox`<br>Alias: `bad_spot`                        | 1 << 10 \|<br>1 << 11 \|<br>1 << 12 \|<br>1 << 13 \|<br>1 << 14 \|<br>1 << 15 | Composite: The pixel is overloaded _and_ the background _and_ foreground overlap other shoebox(es) _and_ the spot is in a powder ring _and_ the foreground _and_ background both include bad pixels. | -  | -  |
| `used_in_modelling`                  | 1 << 16             |   | -  | dials.integrate  |
| `centroid_outlier`                   | 1 << 17             | The deviation between predicted and observed centroids is detected to be an outlier  | dials.refine  | dials.reciprocal_lattice_viewer  |
| `failed_during_background_modelling` | 1 << 18             | The reflection failed the background modelling stage.  | dials/flex_ext.py  | dials.report  |
| `failed_during_summation`            | 1 << 19             | The reflection failed the summation integration stage.  | dials/flex_ext.py  | dials.report  |
| `failed_during_profile_fitting`      | 1 << 20             | The reflection failed the profile-fitting integration stage.  | dials/flex_ext.py  | dials.report  |
| `bad_reference`                      | 1 << 21             | The reflection is a bad reference / rubbish i.e. it is unindexed _or_ bad for refinement _or_ has (h, k, l) == (0, 0, 0). | dials.integrate  | -  |
| `user_excluded_in_scaling`           | 1 << 22             | The reflection was excluded during scaling analysis based on user-controllable criteria e.g. below resolution cutoff, low partiality. This can also be set by other programs to exclude data for future scaling e.g. upon image range exclusion.  | dials.scale, dials.compute_ &nbsp;&nbsp;delta_cchalf  | dials.scale  |
| `outlier_in_scaling`                 | 1 << 23             | The reflection was determined as an outlier by the outlier rejection algorithm in scaling, or has a negative scale factor at the end of scaling and hence cannot be considered a good reflection after scaling.  | dials.scale  | dials.scale  |
| `excluded_for_scaling`               | 1 << 24             | The reflection was excluded for any analysis in scaling due to being in some way unusable (not integrated, bad d-value etc)  | dials.scale  |  dials.scale |
| `bad_for_scaling`                    | 1 << 22 \|<br>1 << 23 \|<br>1 << 24 | Composite: combination of the three scaling flags. A reflection with this flag should not be used in any post-scaling process |  dials.scale |  dials.scale, dials.export, dials.compute_delta_cchalf |
| `excluded_for_refinement`            | 1 << 25             | The reflection was explicitly excluded for experimental model refinement  | dials.refine  | dials.refine  |
| `scaled`                             | 1 << 26             | The reflection was determined to be a valid reflection during scaling and is suitable for post-scaling analysis and merging. | dials.scale | dials.scale |
| `bad_for_refinement`                 | 1 << 17 \|<br>1 << 25 | Composite: either a `centroid_outlier` or otherwise `excluded_for_refinement` | dials.refine  | dials.integrate  |