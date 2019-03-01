Within a reflection table, each reflection may have one or more flags to highlight key properties.
The flags are simply stored as column of integers.
In its binary representation, each bit of the integer value for a given reflection corresponds to a specific flag label.
The assignment of bit values to specific labels is in [`array_family/reflection_table.h`](/dials/dials/blob/839ff9b54444ffe04910e9f04279fae70a4bceef/array_family/reflection_table.h#L104).
Each flag has a somewhat human-readable representation as a flags type, defined in [`array_family/boost_python/flex_reflection_table.cc`](/dials/dials/blob/13e829ac63d9df47ffe1d61ff6c83847d23a5b62/array_family/boost_python/flex_reflection_table.cc#L1045).
In addition, certain combinations of flags are grouped as composite flags.

Reflection flags should not be confused with [shoebox pixel masks](shoebox_pixel_masks), which denote properties of individual pixels within a shoebox.

| Flag name     |  &nbsp;&nbsp;&nbsp;Value&nbsp;&nbsp;&nbsp; | Meaning | Commonly set by | Commonly queried by |
| ------------------------------------ |:-------------------:| ------- | --------------- | ------------------- |
| `predicted`                          | 1 << 0              |   |   |   |
| `observed`                           | 1 << 1              |   |   |   |
| `indexed`                            | 1 << 2              |   |   |   |
| `used_in_refinement`                 | 1 << 3              |   |   |   |
| _Unused_                             | 1 << 4              |   |   |   |
| `strong`                             | 1 << 5              |   |   |   |
| `reference_spot`                     | 1 << 6              |   |   |   |
| `dont_integrate`                     | 1 << 7              |   |   |   |
| `integrated_sum`                     | 1 << 8              |   |   |   |
| `integrated_prf`                     | 1 << 9              |   |   |   |
| `integrated`                         | 1 << 8 \|<br>1 << 9 | Composite:    |   |   |
| `overloaded`                         | 1 << 10             |   |   |   |
| `overlapped_bg`                      | 1 << 11             |   |   |   |
| `overlapped_fg`                      | 1 << 12             |   |   |   |
| `in_powder_ring`                     | 1 << 13             |   |   |   |
| `foreground_includes_bad_pixels`     | 1 << 14             |   |   |   |
| `background_includes_bad_pixels`     | 1 << 15             |   |   |   |
| `includes_bad_pixels`                | 1 << 14 \|<br>1 << 15 | Composite: The foreground _and_ background both include bad pixels. |   |   |
| `bad_shoebox`                        | 1 << 10 \|<br>1 << 11 \|<br>1 << 12 \|<br>1 << 13 \|<br>1 << 14 \|<br>1 << 15 | Composite: The pixel is overloaded _and_ the background _and_ foreground overlap other shoebox(es) _and_ the spot is in a powder ring _and_ the foreground _and_ background both include bad pixels. |   |   |
| `bad_spot`                           | 〃 | Duplicates `bad_shoebox`. |   |   |
| `used_in_modelling`                  | 1 << 16             |   |   |   |
| `centroid_outlier`                   | 1 << 17             |   |   |   |
| `failed_during_background_modelling` | 1 << 18             |   |   |   |
| `failed_during_summation`            | 1 << 19             |   |   |   |
| `failed_during_profile_fitting`      | 1 << 20             |   |   |   |
| `bad_reference`                      | 1 << 21             |   |   |   |
| `user_excluded_in_scaling`           | 1 << 22             |   |   |   |
| `outlier_in_scaling`                 | 1 << 23             |   |   |   |
| `excluded_for_scaling`               | 1 << 24             |   |   |   |
| `bad_for_scaling`                    | 1 << 22 \|<br>1 << 23 \|<br>1 << 24 | Composite:  |   |   |
| `excluded_for_refinement`            | 1 << 25             |   |   |   |
| `bad_for_refinement`                 | 1 << 17 \|<br>1 << 25 | Composite:  |   |   |