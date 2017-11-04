Shoeboxes are little two or three dimensional arrays which correspond to the image pixels around a spot - these may come from spot finding or integration. In addition to the pixel data, they contain a mask which classifies pixels into valid, invalid, peak, background etc. If after spot finding you want to identify which pixels in a shoebox were found to be "signal" you can check the bit mask fields:

    from dials.algorithms.shoebox import MaskCode
    good = (MaskCode.Foreground | MaskCode.Valid)

    shoeboxes = reflections['shoebox']

    for j, s in enumerate(shoeboxes):
      max_pixel = flex.max(s.data)
      valid = (s.mask.as_1d() == good)
      max_valid = flex.max(s.data.as_1d().select(valid))

Here we have iterated through the shoebox column of the table, checking the whole data for each box (s.data) and the mask values (s.mask). This is using the CCTBX flex array syntax which is documented elsewhere.

An additional concept is the bounding box - this is the lower and upper limits (in C/Python syntax) for each array dimension - these are kept in the 'bbox' column:

    x0, x1, y0, y1, z0, z1 = reflections['bbox'].parts()
    dx = x1 - x0
    dy = y1 - y0
    dz = z1 - z0

Will give the x, y, z dimensions of the boxes - you can also use this to extract the pixel data if not already extracted...