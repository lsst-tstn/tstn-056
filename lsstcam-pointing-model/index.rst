.. _sec-lsstcam-pointing-model:

######################
LSSTCam Pointing Model
######################

.. _sec-run-20251220:

Pointing Model Run 2025/12/20
=============================

For this run we executed BLOCK-T288 (execution BLOCK-E13012), which uses the ``build_pointing_model.py`` SAL Script to obtain the dataset.
The script performs an all sky grid, defined in ra/dec, and also allows specifying a rotation grid.
Data was taken in a single uninterrupted sequence, without any interleaving faults.
Furthermore, for this sequence, the hexapods used the most recent lookup table; ``laser_rotation_elevation_v23.yaml`` (the default at the time).

This run marks the first time where the pointing model data was taken and the hexapods lookup table were not immediately updated afterward, and we should be able to test the pointing model on sky with the same hexapod LUT used to calculate the pointing model.

.. _sec-run-20251220-observations:

Observations
============

In addition to the dedicated dataset taken on 2025/12/20, we also combined data taken in survey mode.
A summary of all the observations used in this analysis is shown in the :ref:`table-observations-journal-20251220`.

.. _table-observations-journal-20251220:

.. table:: Observation journal

  +------------+--------------------------+-------+
  | Night      |  Number of observations  | Label |
  +============+==========================+=======+
  | 2025/12/20 |           68             |   A   |
  +------------+--------------------------+-------+
  | 2026/01/01 |          326             |   B1  |
  +------------+--------------------------+-------+
  | 2026/01/01 |          202             |   B2  |
  +------------+--------------------------+-------+
  | 2026/01/02 |          100             |   C1  |
  +------------+--------------------------+-------+
  | 2026/01/02 |          291             |   C2  |
  +------------+--------------------------+-------+
  | 2026/01/03 |          282             |   D   |
  +------------+--------------------------+-------+
  | 2026/01/07 |          267             |   E1  |
  +------------+--------------------------+-------+
  | 2026/01/07 |          215             |   E2  |
  +------------+--------------------------+-------+
  | 2026/01/08 |          394             |   F1  |
  +------------+--------------------------+-------+
  | 2026/01/08 |           83             |   F2  |
  +------------+--------------------------+-------+
  | 2026/01/09 |          506             |   G   |
  +------------+--------------------------+-------+
  | 2026/01/10 |          622             |   H   |
  +------------+--------------------------+-------+
  | 2026/01/15 |           34             |   I1  |
  +------------+--------------------------+-------+
  | 2026/01/15 |          331             |   I2  |
  +------------+--------------------------+-------+
  | 2026/01/16 |          411             |   J   |
  +------------+--------------------------+-------+
  | 2026/01/17 |          554             |   K   |
  +------------+--------------------------+-------+
  | 2026/01/19 |          450             |   L1  |
  +------------+--------------------------+-------+
  | 2026/01/19 |           49             |   L2  |
  +------------+--------------------------+-------+
  | 2026/01/27 |          153             |   M   |
  +------------+--------------------------+-------+

Except from the dedicated pointing model dataset (A), all other datasets are survey driven observations taken with the AOS closed loop enable.
You will notice that, for some nights, the dataset is split into subgroups (e.g. B1 and B2).
This indicates that during the data acquisition there was a change in the pointing offset.
This happens because we are currently running the ``correct_pointing`` script to ensure the pointing is well centered at the beginning of the night, then, if there is a fault (in general with MTMount and MTPtg), and the script is not executed again, we miss the pointing offset.
In the end, this requires splitting the data up to ensure the zero points are not contaminated when doing the pointing fit, which is why they are labeled differently.

.. _sec-run-20251220-data-analysis:

Data Analysis
=============

.. _sec-run-20251220-data-analysis-generating-pointing-file:

Generating Pointing File
------------------------

The first stage in the process is to generate the pointing file that will later be used with tpoint to obtain the pointing model.
This file contains the "raw" and the "on sky" (az/el) position of telescope.
We also include the rotator physical position, which allows us to measure the offset between the telescope and camera boresight, and also allow us to measure any rotation dependency coefficients.

It is important to highlight that the data is taken by simply tracking the position and taking an exposure, and no attempt is made to center the field.
In order to build the pointing model file we need to get the "on sky" position of the telescope, retrieving the WCS fit of the exposure.
Ideally, we would retrieve this information from ConsDB however, this data is currently not available there.
Instead we rely on the butler to retrieve this information.
In the future, we might want to review this procedure and migrate to a more permanent/stable source (e.g. ConsDB).

.. toctree::
   :maxdepth: 1

   meta2tpoint_lsstcam_template


.. _sec-run-20251220-data-analysis-generating-pointing-model:

Generating Pointing Model
-------------------------

