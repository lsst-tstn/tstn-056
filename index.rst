################################
Simonyi Telescope Pointing Model
################################

.. abstract::

   This document describe the process to build the pointing model for the Simonyi Telescope.


.. _sec-introduction:

Introduction
============

:cite:`TSTN-014` describes the process to build the pointing model for the Auxiliary Telescope.
The majority of the principles described there are applied here and will not be repeated.

One key difference between the process used to obtain a pointing model for the Auxiliary Telescope and Simonyi Telescope is how the data was collected.
With the small Field-of-View of the Auxiliary Telescope the process generally involved pointing to a bright start (Vmav ~ 8), measuring its position in the FoV and offseting the telescope to center the star in the detector and registering the position with the pointing model.

With its large Field-of-View, both ComCam and LSSTCam detect enough sources per exposure to allow fitting the WCS for each exposure.
So, to expedite the process of obtaining a pointing model we collected the data by simply pointing and exposing at each position in the grid, skipping the centering and registration procedure.
Later, during the analyis stage, we collect the WCS solution and calculate the pointing offsets to build the pointing model data.
We will go into more details about this procedure later.

We will start with a summary of the :ref:`initial pointing models <sec-initial-pointing-model>` built with the star tracker cameras, in the early days of commissioning, prior to having ComCam or LSSTCam installed in the telescope.
We follow with the pointing models built in the :ref:`ComCam era <sec-comcam-pointing-model>`, followed by the ones build with :ref:`LSSTCam <sec-lsstcam-pointing-model>`.
This is a living document and will be updated as new and updated models are obtained.

.. _sec-hexapod-lut-and-ptg-model:

Hexapod Lookup Table and the Pointing Model
===========================================

TBD

.. _sec-ptg-models:

Pointing Models
===============

We separate the different stages of building the pointing model on their own spaces.
You can find details on the following pages:

.. toctree::

   initial-pointing-model/index
   comcam-pointing-model/index
   lsstcam-pointing-model/index

.. _sec-references:

References
==========

.. bibliography::
