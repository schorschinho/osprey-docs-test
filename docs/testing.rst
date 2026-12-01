Testing Osprey (for developers)
===============================

**Osprey** ships with test suites based on the MATLAB unit-test framework.
They are mainly useful if you change Osprey code or want to verify an
installation. All tests live in the ``ci`` folder of the repository.

Fast unit tests
---------------

The fast unit tests cover the job-file model (JSON/``.m`` round trip,
validation), ``OspreyJob`` parsing, the BIDS scanner and BIDS app, and the
job-builder app. They run in seconds and do not need SPM12:

.. code-block:: matlab

  results = runtests('ci/tests');

The job-builder app test opens a window, so it needs a display.

Example-data tests
------------------

The example-data tests in ``ci/tests/examples`` run the example job files
in the ``exampledata`` folder at three levels:

=========  ==============================================================  =============
Level      What runs                                                       Typical time
=========  ==============================================================  =============
``parse``  ``OspreyJob`` on all example jobs. Jobs without shipped data    seconds
           are parsed against a stub BIDS tree. For jobs with data, the
           file lists must match what ``osp_bids2job`` finds.
``noseg``  ``parse`` + the full pipeline without segmentation (Load,       ~30-40 min
           Process, Fit, Coreg, Quantify, Overview) on every example
           with data. Coreg needs SPM12.
``full``   ``parse`` + the full pipeline including ``OspreySeg``.          long
           Needs SPM12.
=========  ==============================================================  =============

.. code-block:: matlab

  addpath ci/tests/examples
  runExampleTests('parse')
  runExampleTests('noseg')
  runExampleTests('noseg', 'Examples', {'sdat_UnEdited', 'sdat_MEGA'})
  runExampleTests('full',  'Examples', {'sdat_UnEdited'})

Each test copies its job file to a temporary folder and redirects the
output there, so nothing is written into ``exampledata``. The available
examples (``sdat_UnEdited``, ``sdat_MEGA``, ``twix_UnEdited``, ...) are
listed in ``ci/tests/examples/exampleRegistry.m``.

Regression references
~~~~~~~~~~~~~~~~~~~~~

The pipeline tests can compare key results with stored reference values:
SNR and linewidths from ``QM_processed_spectra.tsv``, and key metabolite
estimates from the ``QuantifyResults`` TSV files. References are stored
as ``ci/tests/examples/references/<example>_<level>.json``, with a
relative and/or absolute tolerance per metric. If no reference file
exists, only sanity checks are performed. To create or refresh the
references deliberately (e.g. after an intended change of results):

.. code-block:: matlab

  updateExampleReferences('noseg')                                 % all examples with data
  updateExampleReferences('noseg', {'sdat_UnEdited'}, 'RelTol', 0.02)

Review the changes to the reference files before committing them. See
``ci/tests/examples/README.md`` for details.

Full CI pipeline tests
----------------------

``ci/UnitTest.m`` runs the long pipeline tests on the CI data in
``ci/rawdata_CI`` (used by the Azure pipelines). These take a long time and
need SPM12.
