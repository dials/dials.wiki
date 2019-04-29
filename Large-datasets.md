Large datasets for testing DIALS and xia2 performance issues (see https://github.com/dials/dials/projects/13):

1) Neil Patterson high-res ProtK
- https://ispyb.diamond.ac.uk/dc/visit/cm23003-2/id/3474639
- /dls/i03/data/2019/cm23003-2/proteinasek/protk_1/protk_1_1_master.h5
- ProtK, 3600 images @ 0.1 deg, 0.99 Å at corners
- dials integrates 5.7m reflections, 4.2m remain after scaling/resolution cutoff (0.91 Å)
2) GW firehose protk
- https://ispyb.diamond.ac.uk/dc/visit/cm23003-2/id/3557757
- 28,800 CBF images converted from H5: /dls/i03/data/2019/cm23003-2/processing/gw/firehose/004-cbf (as cbf.gz: 10% of the size)
- As HDF5 /dls/i03/data/2019/cm23003-2/gw/20190424/firehose-collect/protk_1_13/protk_1_13_3_master.h5 et seq.
