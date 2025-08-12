Within a shoebox, each pixel may have one or more flags to highlight key properties.
The flags are simply stored as column of integers.
In its binary representation, each bit of the integer value for a given pixel corresponds to a specific flag label.
The assignment of bit values to specific labels is in [`model/data/mask_code.h`](/dials/dials/blob/main/src/dials/model/data/mask_code.h#L25-L32).
Each flag has a somewhat human-readable representation as a flags type, defined in [`algorithms/shoebox/boost_python/mask_code.cc`](/dials/dials/blob/main/src/dials/algorithms/shoebox/boost_python/mask_code.cc#L19-L27).

Shoebox pixel masks should not be confused with [reflection flags](Reflection-flags), which denote properties of reflections within a reflection table.

| Flag name     |  &nbsp;&nbsp;&nbsp;Value&nbsp;&nbsp;&nbsp; | Meaning | Commonly set by | Commonly queried by |
| ------------------------------------ |:-------------------:| ------- | --------------- | ------------------- |
| `Valid`                          | 1 << 0              | The pixel belongs to this reflection and is not a bad pixel.  |   |   |
| `Background`                           | 1 << 1              | The pixel is in the background.  |   |   |
| `Foreground`                            | 1 << 2              | The pixel is in the foreground.  |   |   |
| `Strong`                 | 1 << 3              | The pixel is a strong one.  |   |   |
| `BackgroundUsed`                             | 1 << 4              | The pixel was used in background calculation.  |  |  |
| `Overlapped`                             | 1 << 5              | The pixel overlaps another foreground reflection. |   |   |