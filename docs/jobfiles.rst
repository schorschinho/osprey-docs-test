The Osprey job file
===================

Every **Osprey** analysis requires the user to provide a job file. The
**Osprey** job file is the only direct point of contact between the user
and the analysis. It contains paths to MRS data files and structural
images, defines processing and modeling options, and determines whether
(and where) output files are being saved.

The job file system ensures that all processing, modeling, and
quantification steps are performed in an operator-independent,
reproducible way.

Example job file
----------------

The following box contains the `example job file
``jobSDAT.m`` <https://github.com/schorschinho/osprey/blob/develop/exampledata/sdat/UnEdited/jobSDAT.m>`__,
defining a batched analysis of the two Philips PRESS (TE = 35 ms)
datasets that are included in the ``exampledata/sdat/UnEdited/`` directory of the
`Osprey repository <https://github.com/schorschinho/osprey>`__. Take a look
through the file, and then read on for a detailed description of each job
file item.

.. tip::

   You don't have to write job files by hand: the job builder app
   (``CreateOspreyJob``, see :ref:`job-builder`) creates them
   interactively, and BIDS datasets can be turned into job files
   automatically (see :ref:`bids-datasets`). Besides MATLAB ``.m`` scripts,
   **Osprey** also reads job files in JSON format (see :ref:`json-jobs`).

Example job file ``jobSDAT.m``

.. code-block:: matlab

  %% jobSDAT.m
  %   This function describes an Osprey job defined in a MATLAB script.
  %
  %   A valid Osprey job contains four distinct classes of items:
  %       1. basic information on the MRS sequence used
  %       2. several settings for data handling and modeling
  %       3. a list of MRS (and, optionally, structural imaging) data files
  %          to be loaded
  %       4. an output folder to store the results and exported files
  %
  %   The list of MRS and structural imaging files is provided in the form of
  %   cell arrays. They can simply be provided explicitly, or from a more
  %   complex script that automatically determines file names from a given
  %   folder structure.
  %
  %   Osprey distinguishes between four sets of data:
  %       - metabolite (water-suppressed) data
  %           (MANDATORY)
  %           Defined in cell array "files"
  %       - water reference data acquired with the SAME sequence as the
  %           metabolite data, just without water suppression RF pulses. This
  %           data is used to determine complex coil combination
  %           coefficients, and perform eddy current correction.
  %           (OPTIONAL)
  %           Defined in cell array "files_ref"
  %       - additional water data used for water-scaled quantification,
  %           usually from short-TE acquisitions due to reduced T2-weighting
  %           (OPTIONAL)
  %           Defined in cell array "files_w"
  %       - Structural image data used for co-registration and tissue class
  %           segmentation (usually a T1 MPRAGE). These files need to be
  %           provided in the NIfTI format (*.nii or *.nii.gz) or, for GE data, as a
  %           folder containing DICOM Files (*.dcm).
  %           (OPTIONAL)
  %           Defined in cell array "files_nii"
  %       - External segmentation results. These files need to be
  %           provided in the NIfTI format (*.nii or *.nii.gz).
  %           (OPTIONAL)
  %           Defined in cell array "files_seg" with 1 x 3 cell for each
  %           subject or 1 x 1 cell if a single 4D NIfTI is supplied.
  %
  %   Files in the formats
  %       - .7 (GE)
  %       - .SDAT, .DATA/.LIST, .RAW/.SIN/.LAB (Philips)
  %       - .DAT (Siemens)
  %       - .nii, .nii.gz (NIfTI-MRS)
  %   usually contain all of the acquired data in a single file per scan. GE
  %   systems store water reference data in the same .7 file, so there is no
  %   need to specify it separately under files_ref.
  %
  %   Files in the formats
  %       - .DCM (any)
  %       - .IMA, .RDA (Siemens)
  %   may contain separate files for each average. Instead of providing
  %   individual file names, please specify folders. Metabolite data, water
  %   reference data, and water data need to be located in separate folders.
  %
  %   In the example script at hand the MATLAB functions strrep and which are
  %   used to generate a relative path, which allows you to run the examples
  %   on your machine directly. To set up your own Osprey job supply the
  %   specific locations as described above.
  %
  %   AUTHOR:
  %       Dr. Georg Oeltzschner (Johns Hopkins University, 2019-07-15)
  %       goeltzs1@jhmi.edu
  %
  %   HISTORY:
  %       2019-07-15: First version of the code.



  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  %%% 1. SPECIFY SEQUENCE INFORMATION %%%

  % Specify sequence type
  seqType = 'unedited';           % OPTIONS:    - 'unedited' (default)
                                  %             - 'MEGA'
                                  %             - 'HERMES'
                                  %             - 'HERCULES'

  % Specify editing targets
  editTarget = {'none'};           % OPTIONS:    - {'none'} (default if 'unedited')
                                  %             - {'GABA'}, {'GSH'}, {'Lac'}, {'PE322'}, {'PE398'}  (for 'MEGA')
                                  %             - {'GABA', 'GSH'}, {'GABA', 'Lac'}, {'NAA', 'NAAG'} (for 'HERMES'and 'HERCULES')


                                  % Specify data scenario
  dataScenario = 'invivo';        % OPTIONS:    - 'invivo' (default)
                                  %             - 'phantom'
                                  %             - 'PRIAM'
                                  %             - 'MRSI'
  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%



  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  %%% 2. SPECIFY DATA HANDLING AND MODELING OPTIONS %%%
  % Which spectral registration method should be used? Robust spectral
  % registration is default, a frequency restricted spectral registration
  % method is also availaible and is linked to the fit range.
  opts.SpecReg = 'RobSpecReg';                  % OPTIONS:    - 'RobSpecReg' (default) Spectral aligment with Water/Lipid removal, using simialrity meric, and weighted averaging
                                                %             - 'ProbSpecReg' Probabilistic spectral aligment to median target and weighted averaging
                                                %             - 'RestrSpecReg' Frequency restricted (fit range) spectral aligment, using simialrity meric, and weighted averaging
                                                %             - 'none'

  % Which algorithm do you want to align the sub spectra? L2 norm
  % optimization is the default. This is only used for edited MRS!
  % Perform correction on the metabolite data (raw) or metabolite
  %-nulled data (mm).
  opts.SubSpecAlignment.mets = 'L2Norm';          % OPTIONS:    - 'L2Norm' (default)
                                                  %             - 'L1Norm'
                                                  %             - 'none'

  %Perform eddy-current correction on the metabolite data (raw) or metabolite
  %-nulled data (mm). This can either be done similar for all data sets by
  %supplying a single value or specified for each dataset individually by supplying
  % multiple entries (number has to match the number of datasets) e.g. to perform ECC
  % for the second dataset only:
  % opts.ECC.raw              = [0 1];
  % opts.ECC.mm               = [0 1];
  opts.ECC.raw                = 1;                % OPTIONS:    - '1' (default)
  opts.ECC.mm                 = 1;                %             - '0' (no)
                                                  %             - [] array


  % Save LCModel-exportable files for each spectrum?
  opts.saveLCM                = 1;                % OPTIONS:    - 0 (no, default)
                                                  %             - 1 (yes)
  % Save jMRUI-exportable files for each spectrum?
  opts.savejMRUI              = 1;                % OPTIONS:    - 0 (no, default)
                                                  %             - 1 (yes)

  % Save processed spectra in vendor-specific format (SDAT/SPAR, RDA, P)?
  opts.saveVendor             = 1;                % OPTIONS:    - 0 (no, default)
                                                  %             - 1 (yes)

  % Save processed spectra in NIfTI-MRS format?
  opts.saveNII                = 1;                % OPTIONS:    - 0 (no)
                                                  %             - 1 (yes, default)

  % Save PDF output for all Osprey modules and subjects?
  opts.savePDF                = 0;                % OPTIONS:    - 0 (no, default)
                                                  %             - 1 (yes)

  % Save mat file of the compiled fitting parameters?
  opts.exportParams.flag      = 0;                % Options:    - 0 (no, default)
                                                  %             - 1 (yes)
  opts.exportParams.path      = '';               % Replace with string for the path 
                                                  % to the save directory

  % Choose the fitting algorithm
  % If you are using Osprey_gLCM please cite the following paper in addition
  % to the original Osprey paper:
  %   Zöllner HJ, Davies-Jenkins C, Simicic D, Tal A, Sulam J, Oeltzschner G. 
  %   Simultaneous multi-transient linear-combination modeling of MRS data improves uncertainty estimation. 
  %   Magn Reson Med. 2024 Sep;92(3):916-925. doi: 10.1002/mrm.30110
  opts.fit.method             = 'Osprey_gLCM';    % OPTIONS:    - 'Osprey_gLCM' (default)
                                                  %             - 'LCModel'
                                                  
  %%% ----- Osprey gLCM FITTING OPTIONS ----
  % The gLCM algorithm uses model procedure json files for modeling. If no file is specified
  % the default file is used (osprey/libraries/FID-A/fitTools/fitModels/Osprey_gLCM/fitClass/model-procedures/defaults/3Step_Spline_invivo_Reg_Optim_Full_soft_constraint.json).
  % This also overwrites the Osprey fitting settings described in the
  % section above! For multiple sub-spectra include the matching model
  % procedure json files for each spectrum.
  opts.fit.ModelProcedure.metab   = {which(fullfile('Osprey_gLCM','fitClass','model-procedures','defaults','3Step_Spline_invivo_Reg_Optim_Full_soft_constraint.json'))};
  opts.fit.ModelProcedure.ref     = {which(fullfile('Osprey_gLCM','fitClass','model-procedures','defaults','1Step_water.json'))};


  % Optional: In case the automatic basisset picker is not working you can manually
  % select the path to the basis set in the osprey/fit/basis, i.e.:
  % opts.fit.basisSetFile = 'osprey/fit/basissets/3T/philips/unedited/press/35/basis_philips_press35.mat';

  % Optional: Deface the strucutral images in the Coreg/Seg figures for HIPAA
  % compliance 
  opts.img.deface             = 1;
  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%



  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  %%% 3. SPECIFY MRS DATA AND STRUCTURAL IMAGING FILES %%
  % When using single-average Siemens RDA or DICOM files, specify their
  % folders instead of single files!

  % Clear existing files
  clear files files_ref files_w files_nii files_mm

  % Data folder in BIDS format
  % The filparts(which()) comment is needed to find the data on your machine. If you set
  % up the jobFile for your own data you can set a direct path to your data
  % folder e.g., data_folder = /Volumes/MyProject/data/'

  data_folder = fileparts(which(fullfile('exampledata','sdat','UnEdited','jobSDAT.m')));

  % The following lines perform an automated set-up of the jobFile which
  % takes advatage of the BIDS foramt. If you are not using BIDS (highly
  % recommended) you can look at the definitions below the loop to see how to
  % set up direct path links to your data.

  subs       = dir(data_folder);
  subs(1:2)  = [];
  subs       = subs([subs.isdir]);
  subs       = subs(contains({subs.name},'sub'));
  counter    = 1;

  for kk = 1:length(subs)
      % Loop over sessions
      sess        = dir([subs(kk).folder filesep subs(kk).name]);
      sess(1:2)   = [];
      sess        = sess([sess.isdir]);
      sess        = sess(contains({sess.name},'ses'));
      for ll = 1:length(sess)
          % BIDS folders and file-name prefix of this subject/session
          mrs_dir  = fullfile(sess(ll).folder, sess(ll).name, 'mrs');
          anat_dir = fullfile(sess(ll).folder, sess(ll).name, 'anat');
          prefix   = [subs(kk).name '_' sess(ll).name];   % e.g. 'sub-01_ses-01'

          % Specify metabolite data
          % (MANDATORY)
          files(counter)      = {fullfile(mrs_dir, [prefix '_acq-press_svs.sdat'])};

          % Specify water reference data for eddy-current correction (same sequence as metabolite data!)
          % (OPTIONAL)
          % Leave empty for GE P-files (.7) - these include water reference data by
          % default.
          files_ref(counter)  = {fullfile(mrs_dir, [prefix '_acq-press_mrsref.sdat'])};

          % Specify water data for quantification (e.g. short-TE water scan)
          % (OPTIONAL)
          files_w     = {};

          % Specify metabolite-nulled data for quantification
          % (OPTIONAL)
          files_mm     = {};

         % Specify T1-weighted structural imaging data
          % (OPTIONAL)
          % Link to single NIfTI (*.nii) files for Siemens and Philips data
          % Link to DICOM (*.dcm) folders for GE data
          files_nii(counter)  = {fullfile(anat_dir, [prefix '_T1w.nii.gz'])};

          % External segmentation results
          % (OPTIONAL)
          % Link to NIfTI (*.nii or *.nii.gz) files with segmentation results
          % Add supply gray matter, white matter, and CSF as 1 x 3 cell within a
          % cell array  or a single 4D file in the same order supplied as 1 x 1 cell;
  %         files_seg(counter)   = {{fullfile(anat_dir, ['c1' prefix '_T1w.nii.gz']),...
  %                                  fullfile(anat_dir, ['c2' prefix '_T1w.nii.gz']),...
  %                                  fullfile(anat_dir, ['c3' prefix '_T1w.nii.gz'])}};

  %         files_seg(counter)   = {{fullfile(anat_dir, ['4D' prefix '_T1w.nii.gz'])}};

          counter             = counter + 1;
      end
  end

  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  % Definitions without using BIDS

  % You can always supply direct path to each of the files within
  % the cell array. For example:

  % Specify metabolite data
  % (MANDATORY)
  % files(counter)      = {'/Volumes/MyProject/data/sub-01/mrs/PRESS_act.SDAT',...
  %                        '/Volumes/MyProject/data/sub-02/mrs/PRESS_act.SDAT'};

  % Specify water reference data for eddy-current correction (same sequence as metabolite data!)
  % (OPTIONAL)
  % Leave empty for GE P-files (.7) - these include water reference data by
  % default.
  % files_ref(counter)      = {'/Volumes/MyProject/data/sub-01/mrs/PRESS_ref.SDAT',...
  %                            '/Volumes/MyProject/data/sub-02/mrs/PRESS_ref.SDAT'};

  % Specify water data for quantification (e.g. short-TE water scan)
  % (OPTIONAL)
  % files_w     = {};

  % Specify metabolite-nulled data for quantification
  % (OPTIONAL)
  % files_mm     = {};

  % Specify T1-weighted structural imaging data
  % (OPTIONAL)
  % Link to single NIfTI (*.nii.gz or #.nii) files for GE, Siemens and Philips data
  % files_nii  = {'/Volumes/MyProject/data/sub-01/anat/T1w.nii.gz',...
  %               '/Volumes/MyProject/data/sub-02/anat/T1w.nii.gz'};

  % External segmentation results
  % (OPTIONAL)
  % Link to NIfTI (*.nii or *.nii.gz) files with segmentation results
  % Add supply gray matter, white matter, and CSF as 1 x 3 cell within a
  % cell array  or a single 4D file in the same order supplied as 1 x 1 cell;
  %         files_seg(counter)   = {{'/Volumes/MyProject/data/sub-01/anat/c1T1w.nii.gz',...
  %                                  '/Volumes/MyProject/data/sub-01/anat/c2T1w.nii.gz',...
  %                                  '/Volumes/MyProject/data/sub-01/anat/c3T1w.nii.gz'},...
  %                                   {'/Volumes/MyProject/data/sub-02/anat/c1T1w.nii.gz',...
  %                                  '/Volumes/MyProject/data/sub-02/anat/c2T1w.nii.gz',...
  %                                  '/Volumes/MyProject/data/sub-02/anat/c3T1w.nii.gz'}};
  %         files_seg(counter)   = {{'/Volumes/MyProject/data/sub-01/anat/4DT1w.nii.gz'},...
  %                                   {'/Volumes/MyProject/data/sub-02/anat/4DT1w.nii.gz'}};

  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  %%% 4. SPECIFY STAT FILE %%%
  % Supply location of a csv file, which contains possible correlation
  % measures and group variables. Each column must start with the name of the
  % measure. For the grouping variable use 'group' and numbers between 1 and
  % the number of included groups. If no group is supplied the data will be
  % treated as one group. (You can always use the direct path)

  % file_stat = fullfile(data_folder, 'stat.csv');
  file_stat = '';

  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  %%% 5. SPECIFY OUTPUT FOLDER %%
  % The Osprey data container will be saved as a *.mat file in the output
  % folder that you specify below. In addition, any exported files (for use
  % with jMRUI, TARQUIN, or LCModel) will be saved in sub-folders.

  % Specify output folder (you can always use the direct path)
  % (MANDATORY)
  outputFolder = fullfile(data_folder, 'derivatives');

  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

Specifying Sequence Information
-------------------------------

In this section of the job file, some basic acquisition information is
specified. These options inform data processing and modeling throughout
the **Osprey** pipeline.

Sequence Type
~~~~~~~~~~~~~

The ``seqType`` variable describes the type of sequence used and is a
required input in the form of a string.\ ``seqType`` determines whether
the supplied datasets have been acquired with spectral editing
experiments.

.. code-block:: matlab

  % Specify sequence type
    seqType = 'unedited';           % OPTIONS:    - 'unedited' (default)
                                    %             - 'MEGA'
                                    %             - 'HERMES'
                                    %             - 'HERCULES'

Editing Targets
~~~~~~~~~~~~~~~

The ``editTarget`` variable describes the sequence type and is a
required input in the form of a cell array. ``editTarget`` determines
the target spin system(s) of spectral editing experiments. If no
spectral editing has been performed, enter ``{'none'}``.

.. code-block:: matlab

  % Specify editing targets
    editTarget = {'none'};          % OPTIONS:    - {'none'} (default if 'unedited')
                                    %             - {'GABA'}, {'GSH'}, {'Lac'}, {'PE322'}, {'PE398'}  (for 'MEGA')
                                    %             - {'GABA', 'GSH'}, {'GABA', 'Lac'}, {'NAA', 'NAAG'} (for 'HERMES'and 'HERCULES')

Data Scenario
~~~~~~~~~~~~~

The ``dataScenario`` variable specifies the conditions in which the data
were acquired.For in-vivo single-voxel MRS, select ``invivo``. Further
options are available for data acquired in a phantom, or multi-voxel
data acquired with PRIAM or MRSI.

.. code-block:: matlab

  % Specify data scenario
    dataScenario = 'invivo';        % OPTIONS:    - 'invivo' (default)
                                    %             - 'phantom'
                                    %             - 'PRIAM'
                                    %             - 'MRSI'

Data handling and modeling options
----------------------------------

In this section of the job file, you provide information on whether you would like to save the processed data in externally usable file formats (for example, if you want to interface your analysis with LCModel), and specify options for the modeling.

Spectral registration options
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``opts.SpecReg`` option allows the specification of the desired
spectral registration method.

By setting ``opts.SpecReg`` to ``RobSpecReg``, alignment is performed
with lipid/water removal using simialrity meric, and weighted averaging. By setting ``opts.SpecReg`` to ``ProbSpecReg``, Probabilistic spectral alignment is performed, registering to a median target with weighted averaging. By setting ``opts.SpecReg`` to ``RestrSpecReg``, spectral alignment using similarity metric and weighted average is performed over a restricted fit range. By setting ``opts.SpecReg`` to ``XCorrSpecReg``, sub-sample, zero-filled cross-correlation alignment is performed, followed by the same similarity-metric weighted averaging used by ``RobSpecReg``. By setting ``opts.SpecReg`` to ``SingletXCorrAlign``, alignment is instead driven by cross-correlation of a single reference singlet (e.g. tCr or tCho) at integer sample resolution. By setting ``opts.SpecReg`` to ``none``, no spectral registration is performed. This may help in cases where severe out-of-voxel artefacts interfere with the spectral registration process, but is not recommended in general.

.. code-block:: matlab

  opts.SpecReg = 'RobSpecReg';                  % OPTIONS:    - 'RobSpecReg' (default) Spectral aligment with Water/Lipid removal, using similarity metric, and weighted averaging
                                                %             - 'ProbSpecReg' Probabilistic spectral aligment to median target and weighted averaging
                                                %             - 'RestrSpecReg' Frequency restricted (fit range) spectral aligment, using similarity metric, and weighted averaging
                                                %             - 'XCorrSpecReg' Spectral cross-correlation alignment (sub-sample, zero-filled), with weighted averaging
                                                %             - 'SingletXCorrAlign' Singlet (e.g. tCr/tCho) cross-correlation alignment (integer-sample), with weighted averaging
                                                %             - 'none'

``RestrSpecReg``, ``XCorrSpecReg``, and ``SingletXCorrAlign`` are all frequency-domain-based registration methods: they estimate the alignment (and, for ``XCorrSpecReg``/``SingletXCorrAlign``, phase) offsets by comparing transients only within a specific ppm range, rather than over the full time-domain FID. ``ProbSpecReg`` and ``RobSpecReg`` act on the time-domain signal directly and therefore do not accept (or need) a frequency range.

The ppm range used by all three frequency-domain methods can be provided with the ``opts.SpecRegRange`` variable, which includes two values (lower and upper bounds). If this variable is not provided, the fit range specified in ``opts.fit.range`` will be used instead.

If you choose to set ``opts.SpecRegRange`` explicitly, make sure that the range you specify includes sufficient signal for robust alignment (and, for ``SingletXCorrAlign``, still contains the singlet resonance, e.g. tCr/tCho near 3.0 ppm, you intend to align on).

.. code-block:: matlab

  % Example of providing a range for frequency-domain spectral registration
  opts.SpecRegRange = [1.3 3.3];                  % [ppm] 

.. note::
  ``opts.SpecRegRange`` is shared by ``RestrSpecReg``, ``XCorrSpecReg``, and ``SingletXCorrAlign``. For ``XCorrSpecReg`` it is forwarded as the cross-correlation ``ppmRange``; for ``SingletXCorrAlign`` it is forwarded as the ``singletRange`` window.

Cross-correlation alignment and multi-sub-spectrum data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``XCorrSpecReg`` and ``SingletXCorrAlign`` methods are built on top of the generic FID-A alignment functions ``op_xcorrSpecReg`` and ``op_singletXCorrAlign``, which align individual transients to each other by maximizing their cross-correlation (in the frequency domain for ``XCorrSpecReg``, or around a user-specified singlet resonance for ``SingletXCorrAlign``).

For spectral-editing experiments with multiple sub-spectra (MEGA-PRESS, HERMES, HERCULES), the ``opts.SpecRegSubSpecAlignment`` option controls whether alignment is performed jointly across all sub-spectra, or independently for each one:

.. code-block:: matlab

  opts.SpecRegSubSpecAlignment = 'separate';    % OPTIONS:    - 'separate' (default) Align each sub-spectrum independently
                                                %             - 'together' Pool and align all sub-spectra jointly

With ``separate`` (the default), the transients of each sub-spectrum (e.g. the ``A`` and ``B`` edit conditions of a MEGA-PRESS experiment) are aligned only to other transients of the same sub-spectrum. With ``together``, all transients across all sub-spectra are pooled and aligned jointly to a single common target, which can be beneficial when sub-spectra are very similar to one another and additional averaging improves the robustness of the alignment target.

``opts.SpecRegSubSpecAlignment`` is only used by the ``XCorrSpecReg`` and ``SingletXCorrAlign`` methods, and has no effect for unedited data or for the other ``opts.SpecReg`` options.

.. note::
  Do not confuse ``opts.SpecRegSubSpecAlignment`` (which controls the *scope* of the cross-correlation alignment across sub-spectra) with ``opts.SubSpecAlignment`` below, which controls the *polarity/edit-direction harmonization metric* applied to sub-spectra after alignment. The two options address unrelated steps of the processing pipeline.

Sub-spectral alignment
~~~~~~~~~~~~~~~~~~~~~~

``opts.SubSpecAlignment`` allows specification of the metric used to
optimize sub-spectral alignment for spectral-editing experiments (MEGA-PRESS, HERMES, HERCULES, etc.). ``L2Norm`` is the default, with
``L1Norm`` as an alternative option. Choosing ``none`` will circumvent sub-spectral alignment altogether.

.. code-block:: matlab

  opts.SubSpecAlignment.mets = 'L2Norm';          % OPTIONS:    - 'L2Norm' (default)
                                                  %             - 'L1Norm'
                                                  %             - 'none'

Eddy-current correction
~~~~~~~~~~~~~~~~~~~~~~~

``opts.ECC`` specifies the data to be eddy-current corrected using a
corresponding water-unsuppressed reference scan (Klose, Magn Reson Med
14:26-30 (1990)). The sub-structures ``opts.ECC.raw`` and
``opts.ECC.mm`` correspond to the raw metabolite and macromolecule
spectra, respectively. ``opts.ECC.raw`` and ``opts.ECC.mm`` may be
specified as 1 to apply ECC to all data, 0 to not apply ECC at all, or
as a vector to apply ECC to a sub-set of the data.

.. code-block:: matlab

  % Perform eddy-current correction on the metabolite data (raw) or metabolite
  %-nulled data (mm). This can either be done similar for all data sets by
  % supplying a single value or specified for each dataset individually by 
  % supplying multiple entries (number has to match the number of datasets).
  % e.g. to perform ECC for the second dataset only:
  % opts.ECC.raw               = [0 1];
  % opts.ECC.mm                = [0 1];

  opts.ECC.raw                = 1;                % OPTIONS:    - '1' (default)
  opts.ECC.mm                 = 1;                %             - '0' (no)
                                                  %             - [] array

Saving data to external formats
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``opts.save`` variable set determines whether **Osprey** saves the
processed data in formats that can be interfaced with external analysis
software.

- By setting ``opts.saveLCM`` to ``1``, LCModel-readable ``.RAW`` files
  are produced.
- By setting ``opts.saveJMRUI`` to ``1``, jMRUI/Tarquin-readable
  ``.TXT`` files are produced.
- By setting ``opts.saveVendor`` to ``1``, single vendor-specific files
  are created, i.e. ``.SDAT/.SPAR`` files for Philips data, and ``.RDA``
  files for Siemens data, regardless of the raw data format.
- By setting ``opts.saveNII`` to ``1``, processed spectra are produced
  in the NIfTI-MRS format.
- By setting ``opts.savePDF`` to ``1``, PDF summaries are produced for
  all subjects after running each module.

.. code-block:: matlab

  % Save LCModel-exportable files for each spectrum?
  opts.saveLCM                = 1;                % OPTIONS:    - 0 (no, default)
                                                  %             - 1 (yes)

  % Save jMRUI-exportable files for each spectrum?
  opts.savejMRUI              = 1;                % OPTIONS:    - 0 (no, default)
                                                  %             - 1 (yes)

  % Save processed spectra in vendor-specific format (SDAT/SPAR, RDA, P)?
  opts.saveVendor             = 1;                % OPTIONS:    - 0 (no, default)
                                                  %             - 1 (yes)

  % Save processed spectra in NIfTI-MRS format?
  opts.saveNII                = 1;                % OPTIONS:    - 0 (no, default)
                                                  %             - 1 (yes)
                                                  
  % Save PDF output for all Osprey modules and subjects?
  opts.savePDF                = 1;                % OPTIONS:    - 0 (no, default)
                                                  %             - 1 (yes)

LCModel ``.RAW`` files can be loaded via the ``Other`` option in the
LCModel file type selection menu.

Please be aware that LCModel may prompt you to enter the number of FID
data points (a positive integer number, e.g. ``2048``), dwell time (in
seconds, e.g. ``0.0005``), and the static magnetic field strength in MHz
(e.g. ``123.26`` for a Siemens 2.89 T magnet).

In addition to the ``.RAW`` files, Osprey also creates the corresponding
``.CONTROL`` files. These files can be used for LCModel batch
processing.

.. code:: bash

   for file in /storage/LCModelControlFiles/*;
   do /usr/local/.lcmodel/bin/lcmodel < $file;
   done 

.. important::

   To create working ``.CONTROL`` files you have to specify the
   following mandatory variables in the ``osp_lcmcontrol_params()``
   function located in the process folder: ``key``, ``FILBAS``,
   ``FOLDER``, and ``DOECC``.

.. code:: bash

   key = 0; %Your LCM key goes here
   FILBAS = '/storage/myBasisSet_30ms_PRESS.BASIS'; % Location of .BASIS file used in LCModel
   FOLDER = '/storage/LCMoutput'; %Output folder (Create this on your linux machine first)
   DOECC= 'F'; % No eddy current correction in LCModel as this is already performed in Osprey.

.. note::

   The other parameters are optional and are described in the
   ``osp_lcmcontrol_params()`` function.

When loading ``.TXT`` files with Tarquin, you will probably need to
enter the echo time in seconds (e.g. ``0.03`` for a ``TE = 30 ms``
acquisition).

The ``opts.saveVendor`` switch has been introduced to sidestep these
problems with ``.RAW`` and ``.TXT`` files. LCModel, TARQUIN and jMRUI
accept the ``.SDAT/.SPAR`` and ``.RDA`` file formats, and should be able
to read the header information correctly.

All exported third-party format files are stored in sub-directories of
the output folder specified further down in the job file.

Metabolites included in the basis-set
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``opts.fit.includeMetabs`` can be used to specify a custom set of
metabolites to be included in the fitting. By default, all of the
metabolites listed below are included, but a subset may be specified as
a cell array of strings:
``opts.fit.includeMetabs = {Cr, CrCH2, GABA, PCr,...}``

.. code-block:: matlab

  % Select the metabolites to be included in the basis set as a cell array,
  % with entries separates by commas.
  %
  % With default Osprey basis sets, you can select the following metabolites:
  % Ala, Asc, Asp, bHB, bHG, Cit, Cr, Cystat, CrCH2, EtOH, GABA, GPC, GSH, Glc, 
  % Gln, Glu, Gly, H2O, mI, Lac, NAA, NAAG, PCh, PCr, PE, Phenyl, sI, Ser,
  % Tau, Tyros, MM09, MM12, MM14, MM17, MM20, Lip09, Lip13, Lip20.
  %
  % If you enter 'default', the basis set will include all of the above
  % except for Ala, bHB, bHG, Cit, Cystat, EtOH, Glc, Gly, Phenyl, Ser, and Tyros.

  opts.fit.includeMetabs      = {'default'};      % OPTIONS:    - {'default'}
                                                  %             - {custom}

``opts.fit.basisSetFile`` may be manually specified to bypass the Osprey
automatic selction, or to specify an alternative.
``opts.fit.basisSetFile`` is a string specifying the path to the basis
set stored in FID-A format.

.. code-block:: matlab

  % Optional: In case the automatic basisset picker is not working you can 
  % manually select the path to the basis set in the osprey/fit/basis, i.e.:
  % opts.fit.basisSetFile = 'osprey/fit/basis/3T/philips/mega/press/gaba68/basis_philips_megapress_gaba68.mat';

  
Specifying modelling algorithm
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``opts.fit.method`` variable determines the modeling algorithm
used to fit the processed spectra. The default is ``Osprey_gLCM``, the
generalized linear-combination model described in `Zöllner et al., MRM
2024 <https://doi.org/10.1002/mrm.30110>`__. Osprey can also use LCModel
for fitting.

If ``LCModel`` is specified, Osprey will generate .RAW files of the processed spectra, populate minimal control files, and read the outputs back into the
Matlab container.

.. code-block:: matlab

 % Choose the fitting algorithm
 opts.fit.method             = 'Osprey_gLCM';    % OPTIONS:    - 'Osprey_gLCM' (default)
                                                 %             - 'LCModel'

.. note::

   The legacy Osprey model (``opts.fit.method = 'Osprey'``) is no longer
   supported in Osprey 3.0. Job files that request it are rejected with an
   error. Please switch to ``'Osprey_gLCM'`` or ``'LCModel'``.

Model procedures (Osprey_gLCM)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``Osprey_gLCM`` is configured through *model-procedure* JSON files, which
define the model (basis functions, baseline, lineshape, constraints, and
the sequence of optimization steps). One model procedure is given per
modeled spectrum in ``opts.fit.ModelProcedure``, separately for the
metabolite spectra (``metab``), the water reference (``ref``), the
short-TE water (``w``) and the metabolite-nulled spectra (``mm``):

.. code-block:: matlab

  opts.fit.ModelProcedure.metab = {which(fullfile('Osprey_gLCM','fitClass','model-procedures','defaults','3Step_Spline_invivo_Reg_Optim_Full_soft_constraint.json'))};
  opts.fit.ModelProcedure.ref   = {which(fullfile('Osprey_gLCM','fitClass','model-procedures','defaults','1Step_water.json'))};

The default model procedures are stored in
``libraries/FID-A/fitTools/fitModels/Osprey_gLCM/fitClass/model-procedures/defaults``.
Model procedures can be given as full paths or as file names only; file
names are looked up in this folder. If no model procedures are given,
**Osprey** uses the defaults for the sequence type:

==================  ===============================================================================
Sequence            Default metabolite model procedures (``metab``)
==================  ===============================================================================
unedited            ``3Step_Spline_invivo_Reg_Optim_Full_soft_constraint.json``
unedited + MM data  as above, plus two ``..._MMexp.json`` entries; ``mm``:
                    ``4Step_Spline_invivo_MM_invivo_Reg_Optim_Full.json``
MEGA (GABA)         ``3Step_Spline_invivo_MEGA-PRESS-GABA-off_...json``, ``...-GABA-diff1_...json``
MEGA (Lac)          ``3Step_Spline_invivo_MEGA-PRESS-Lac-off_...json``, ``...-Lac-diff1_...json``
HERMES / HERCULES   ``..._HERMES-sum/diff1/diff2_...json`` / ``..._HERCULES-sum/diff1/diff2_...json``
==================  ===============================================================================

The water spectra (``ref``, ``w``) use ``1Step_water.json`` by default.
If a model procedure in the job file cannot be found (for example because
of a typo in the file name), ``OspreyJob`` stops with an error that names
the missing file.

LCModel-specific options
~~~~~~~~~~~~~~~~~~~~~~~~

If LCModel is used as a method, further options may be specified in the job file.

``opts.fit.basisSetFile`` is a string specifying the path to a basis
file.

.. code-block:: matlab

  %%% ----- LCMODEL FITTING OPTIONS -----
  % Specify LCModel-format basis set (.BASIS)
  % If no basis set file is provided Osprey will generate the .BASIS file
  % from Osprey's database
  % opts.fit.basisSetFile       = {which('3T_press_Philips_35ms_noMM.BASIS')};

``opts.fit.controlFile`` is a string specifying the path to a control file template. Osprey will take over these parameters to conduct the LCModel fitting. The dataset-specific entries of the control file (e.g., `FILBAS`, `FILH2O`, paths to the output files, etc.) will be automatically populated by Osprey.

If you do not provide a control file template, Osprey will generate a minimal control file for you, which will be populated with the minimum necessary parameters for LCModel to run.

Note that all parameters that pertain to water-scaled quantification (such as `ATTH2O`, `ATTMET`, `WCONC`, etc.) are automatically set by Osprey, and any values provided in the control file template will be overwritten by Osprey. This is to ensure that the water-scaled tissue- and relaxation-corrected quantification is entirely carried out in the subsequent Osprey analysis steps (OspreyCoreg, OspreySeg, OspreyQuant), and that the water reference data are correctly accounted for in the quantification.

.. code-block:: matlab

  % Specify LCModel-type control file (.CONTROL)
  % This is optional: If you leave this field blank, Osprey will create a
  % minimum control file for you.
  % opts.fit.controlFile        = '';

``opts.fit.customLCModelBinary`` is a string specifying the path to a custom-compiled LCModel binary. If left empty, Osprey will try to guess the correct path to one of the pre-compiled binaries it is shipped with. 

Note that the pre-compiled binaries are only compatible with certain operating systems. If you are using a different operating system, you will need to provide a custom-compiled LCModel binary for your system.

You can find a library of pre-compiled LCModel binaries for different operating systems at https://github.com/schorschinho/lcmodel, including instructions for how to compile LCModel on your own system if a compatible binary is not available. If you compile an LCModel binary for a system that is not listed in the library, please consider sharing it with the community by submitting a pull request to the repository.  

.. code-block:: matlab

  % Specify custom LCModel binary path
  % You can set the path to a custom-compiled LCModel binary here. If left
  % empty, Osprey will try to use one of the pre-compiled binaries it is
  % shipped with.
  % opts.fit.customLCModelBinary = '/path/to/my/LCModel';

  %%% ----- END LCMODEL FITTING OPTIONS -----

Fitting range
~~~~~~~~~~~~~

The ``opts.fit.range`` and ``opts.fit.rangeWater`` variables determine
the fitting range (in ppm) of the metabolite and water spectra,
respectively.

.. code-block:: matlab

 % Determine fitting range (in ppm) for the metabolite and water spectra
   opts.fit.range              = [0.5 4];          % [ppm] Default: [0.5 4]
   opts.fit.rangeWater         = [2.0 7.4];        % [ppm] Default: [2.0 7.4]

Fitting gap 
~~~~~~~~~~~

The ``opts.fit.GAP`` option specifies a range (in ppm) to be excluded
from the fitting of specified sub-spectra. The input is a vector
specifying the upper and lower bounds of the range.

.. code-block:: matlab

  % Specify the range (in ppm) to be excluded from the fitting
  opts.fit.GAP.A              = [];                % [ppm] Default: [] (no gap)

  % For MEGA-PRESS data, you can also specify a separate gap for the difference 
  % spectrum, which may be useful to exclude lipid contamination and other
  % artefacts. For example, to exclude the range between 1.2 and 1.95 ppm, you 
  % would enter:  
  opts.fit.GAP.diff1          = [1.2 1.95];        % [ppm] Default: [] (no gap)


Baseline knot spacing
~~~~~~~~~~~~~~~~~~~~~

The ``opts.fit.bLineKnotSpace`` variable determines the spacing (in ppm)
between two adjacent knots of the cubic B-spline baseline. This
parameter is equivalent to the ``DKNTMN`` parameter in LCModel.

Higher values correspond to a stiffer baseline, while lower values will
produce a larger number of spline knots, allowing for greater
flexibility of the baseline.

.. code-block:: matlab

  % Determine the baseline knot spacing (in ppm) for the metabolite spectra
  opts.fit.bLineKnotSpace     = 0.4;              % [ppm] Default: 0.4.

Choosing lower values for the ``bLineKnotSpace`` variable will improve
the fit quality at the expense of overparametrization of the model.
LCModel uses a default knot spacing of ``DKNTMN = 0.15``, i.e., 0.15 ppm,
which likely allows too much flexibility. In the absence of baseline
regularization in the current stage of the **Osprey** model development,
we chose to restrict baseline flexibility by opting for a default value
of 0.4 ppm.

Macromolecule and lipid signals
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``opts.fit.fitMM`` variable determines whether simulated Gaussian
signals representing broad macromolecular and lipid signals are included
in the basis set.

By default, **Osprey** includes these basis functions. If you want to
use an experimentally measured MM/lipid basis function, or operate at
long echo times where the MM and lipid resonances have decayed, you can
set ``opts.fit.fitMM = 0`` to exclude them.

.. code-block:: matlab

 % Add macromolecule and lipid basis functions to the fit?
 opts.fit.fitMM              = 1;                % OPTIONS:    - 0 (no)
                                                 %             - 1 (yes, default)

Co-edited macromolecules in difference-edited spectra
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. note::

   The options in this and the preceding sections (fitting range, baseline
   knot spacing, MM/lipid signals, co-edited MM) are used by the LCModel
   wrapper. With ``Osprey_gLCM``, these aspects of the model are defined
   in the model-procedure files instead. The former ``opts.fit.style``
   option no longer has any effect in Osprey 3.0.

``opts.fit.coMM3`` specifies the approach to modeling the co-edited
macromolecule resonance at 3ppm for GABA-edited MRS experiments. By
default a 14 Hz Gaussian peak is used as basis function. the options are
as follows: 1. ``3to2MM`` - uses a fixed 3 to 2 amplitude ratio between
the 0.93-ppm-MM peak and the co-edited 3.0-ppm-MM peak by generating a
single composite basis function 2. ``3to2MMsoft`` - uses a soft
constraints during the modeling to enforce 3 to 2 amplitude ratio
between the 0.93-ppm-MM peak and the co-edited 3.0-ppm-MM peak 3.
``1to1GABA``. - uses a fixed 1 to 1 amplitude ratio between the GABA and
the co-edited 3.0-ppm-MM peak by generating a single composite basis
function 4. ``1to1GABAsoft`` - uses a soft constraints during the
modeling to enforce 1 to 1 amplitude ratio between the GABA and the
co-edited 3.0-ppm-MM peak 5. ``freeGauss`` - uses a separate basis
function for the co-edited 3.0-ppm-MM peak with an initial 14 Hz FWHM of
the Gaussian basis function 6. ``fixedGauss`` - uses a separate basis
function for the co-edited 3.0-ppm-MM peak, however, the FWHM of the
Gaussian basis function is optimized during the modeling process 7.
``none`` - uses no MM basis function for the co-edited 3.0-ppm MM in the
difference spectrum.

.. code-block:: matlab

 % How do you want to model the co-edited macromolecules at 3 ppm for 
 % GABA-edited MRS?
 opts.fit.coMM3              = 'freeGauss';      % OPTIONS:    - {'3to2MM'} (default)
                                                 %             - {'3to2MMsoft'}
                                                 %             - {'1to1GABA'}
                                                 %             - {'1to1GABAsoft'}
                                                 %             - {'freeGauss'}
                                                 %             - {'fixedGauss'}
                                                 %             - {'none'}

Defacing anatomical images
--------------------------

.. code-block:: matlab

  % Optional: Deface the structural images in the Coreg/Seg figures for HIPAA
  % compliance 
  opts.img.deface             = 0;               % OPTIONS:    - 0 (no, default)
                                                 %             - 1 (yes)

If you have set the job file option ``opts.img.defaceNII`` to ``1`` (by default, this is set to ``0``), Osprey will generate defaced NIfTI files for all anatomical images specified in the job file. The defacing is performed using the ``spm_deface`` function in SPM12.

The defaced NIfTI files are stored in the ``DefacedNII`` folder within your output folder. 

Specifying MRS data and structural imaging files
------------------------------------------------

In this section of the job file, you specify the full paths to your MRS
data and structural imaging files.

**Osprey** is designed for the batch analysis of multiple datasets in
one session. Each dataset corresponds to an element of a cell array. The
cell arrays for metabolite data, water reference data, short-TE water
data, and structural imaging files need to have the same number of
elements. For example, if you have MRS data from two voxels in the same
subject, you need to enter the path to the ``.NII`` structural twice
into the ``files_nii`` cell array.

At the current stage of implementation, you can only analyze one type of
sequence per job file, i.e. if you have MEGA-PRESS and PRESS data for
each subject, you will have to design two separate job files for
MEGA-PRESS and PRESS data.

.. important::

   Files can be specified as explicit paths in the job file, or
   programmatically using Matlab .m job files. Both approaches are shown
   in the example job file, with the loop structure designed to pick
   appropriately named files from a BIDS-compliant data set.

Metabolite data
~~~~~~~~~~~~~~~

The ``files`` variable is defined as a cell array of full paths to the
raw MRS data files containing your metabolite (water-suppressed) data.

.. code-block:: matlab

 % Specify metabolite data
 % (MANDATORY)
 files       = {which('exampledata/sdat/UnEdited/sub-01/ses-01/mrs/sub-01_ses-01_acq-press_svs.sdat'),...
                which('exampledata/sdat/UnEdited/sub-02/ses-01/mrs/sub-02_ses-01_acq-press_svs.sdat')};


.. warning ::

  Note that in the job files in the ``exampledata`` folder of the **Osprey**
  repository, the ``which`` function ensures that the data are found and picked up regardless of where you put your **Osprey** folder. This is merely to ensure that the example job files can be run from scratch without modifying the paths, and is not recommended for your own job files.

When designing your own job file, it is strongly recommended to provide the full paths to your raw data, e.g.:

.. code-block:: matlab

 % Specify metabolite data
 % (MANDATORY)
 files       = {'/Users/Georg/Documents/MRSData/study-01/sub-01/mrs/sub-01_acq-press_svs.sdat', ...
                '/Users/Georg/Documents/MRSData/study-01/sub-02/mrs/sub-02_acq-press_svs.sdat',};

Instead of writing out the full paths explicitly, you can also create a
procedure that is tailored to your local file organization, as long as
you end up with a ``files`` cell array containing an element for each
file you want to analyze.

.. warning::

   MRS raw data can be exported in DICOM and Siemens RDA format, where
   each average is saved as a separate ``.DCM`` or ``.RDA`` file. In
   this case, you have to enter the full path to the **folder**
   containing all single-average files that belong to **one acquisition**.

   If you acquire water reference data, you will have to **place the respective water reference files** into a separate folder that you will then reference in a separate cell array (``files_ref``) as described in the next section.

   Please refer to the data organization chapter of this documentation
   for best practices on creating a useful folder structure for your raw
   data.

Lineshape reference data
~~~~~~~~~~~~~~~~~~~~~~~~

The ``files_ref`` variable is defined as a cell array of full paths to
the raw MRS data files to your lineshape (water-unsuppressed) reference
data.

These are an optional input, acquired with the same sequence as the
metabolite data, but without water suppression, and used to perform
eddy-current correction of the metabolite data.

.. code-block:: matlab

 % Specify water reference data for eddy-current correction (same sequence 
 % as metabolite data!)
 % (OPTIONAL)
 % Leave empty for GE P-files (.7) - these include water reference data by
 % default.
 files_ref   = {which('exampledata/sdat/UnEdited/sub-01/ses-01/mrs/sub-01_ses-01_acq-press_mrsref.sdat'),...
                which('exampledata/sdat/UnEdited/sub-02/ses-01/mrs/sub-02_ses-01_acq-press_mrsref.sdat')};

If only lineshape reference data are provided, this signal is also used
to calculate water-scaled concentration estimates. Note that, especially for medium- or long-TE acquisitions, the T2-weighting of the water reference signal can lead to errors in the quantification. For this reason, it is recommended to acquire an additional short-TE water reference data just for quantification purposes, as described in the next section.

Short-TE water data
~~~~~~~~~~~~~~~~~~~

The ``files_w`` variable is defined as a cell array of full paths to the
raw MRS data files to short-TE water data.

These are another optional input, and can be used to derive water-scaled
concentration estimates (while lineshape reference data are only used
for eddy-current correction). Using short-TE water as the concentration
reference standard reduces T2-weighting of the water reference signal
(and associated correction errors) compared to long-TE water data.

.. code-block:: matlab

 % Specify water data for quantification (e.g. short-TE water scan)
 % (OPTIONAL)
 files_w     = {which('exampledata/sdat/MEGA/sub-01/ses-01/mrs/sub-01_ses-01_acq-shortTE_mrsref.sdat'),...
                which('exampledata/sdat/MEGA/sub-02/ses-01/mrs/sub-02_ses-01_acq-shortTE_mrsref.sdat')};

Structural images
~~~~~~~~~~~~~~~~~

The ``files_nii`` variable is defined as a cell array of full paths to
T1-weighted structural images used for co-registration and segmentation
purposes.

**Osprey** requires NIfTI (``.nii``) files to be provided in ``files_nii``.

.. note ::
  We strongly recommend converting your structural image data to NIfTI format with the `gold standard tool dcm2niix <https://github.com/rordenlab/dcm2niix>`__. Using `dcm2niix` ensures that the NIfTI files are properly formatted and contain all necessary header information for use with SPM12 and Osprey.

  Do not use Philips-generated NIfTI files. If you structural imaging data have been acquired on a Philips scanner and exported in PAR/REC format, convert them to NIfTI format with dcm2niix, which can handle Philips PAR/REC files.

.. code-block:: matlab

  % Specify T1-weighted structural imaging data
   % (OPTIONAL)
   % Link to single NIfTI (.nii or .nii.gz) files for Siemens and Philips data
   % Link to DICOM (.dcm) folders for GE data
   files_nii   = {which('exampledata/sdat/UnEdited/sub-01/ses-01/anat/sub-01_ses-01_T1w.nii.gz'),...
                  which('exampledata/sdat/UnEdited/sub-02/ses-01/anat/sub-02_ses-01_T1w.nii.gz')};

**Osprey** uses **SPM12** functions to load and process structural
images. Please refer to the `installation
instructions </01-getting-started/02-installing-osprey/>`__ for
information on how to set up SPM12.

Pre-segmented images
~~~~~~~~~~~~~~~~~~~~

It is now also possible to provide Osprey with externally segmented
images, bypassing SPM12 segmentation. This is useful, if you are using a custom segmentation pipeline, e.g., for data acquired in a population with atypical brain anatomy, pediatric populations, or if you want to use an alternative segmentation tool. If you provide externally segmented images, they need to be in NIfTI format and specified in the ``files_seg`` variable as described below.

As an example, Osprey has leveraged `BIBSnet segmentation <https://www.sciencedirect.com/science/article/pii/S1878929326000411>`__ for baby brains in the `HBCD study <https://hbcdstudy.org/>`__.

.. code-block:: matlab

  % External segmentation results
  % (OPTIONAL)
  % Link to NIfTI (*.nii or *.nii.gz) files with segmentation results
  % Provide gray matter, white matter, and CSF as 1 x 3 cell within a
  % cell array  ...
  %         files_seg(counter)   = {{fullfile(anat_dir, ['c1' prefix '_T1w.nii.gz']),...
  %                                  fullfile(anat_dir, ['c2' prefix '_T1w.nii.gz']),...
  %                                  fullfile(anat_dir, ['c3' prefix '_T1w.nii.gz'])}};

  % ... or provide a single 4D file in the same order supplied as 1 x 1 cell;
  %         files_seg(counter)   = {{fullfile(anat_dir, ['4D' prefix '_T1w.nii.gz'])}};


Specifying a stat file
~~~~~~~~~~~~~~~~~~~~~~

In this section of the job it is possible to specify the location of a
csv file containing group variables, and possible correlation measures. This information will be used to group the data and perform correlation analyses in the OspreyQuant module. If no csv file is supplied, the data will be treated as one group, and no correlation analyses will be performed.

.. code-block:: matlab

  % Supply location of a csv file, which contains possible correlation
  % measures and group variables. Each column must start with the name of the
  % measure. For the grouping variable use 'group' and numbers between 1 and
  % the number of included groups. If no group is supplied the data will be
  % treated as one group. (You can always use the direct path)
  % (OPTIONAL)

  % file_stat = fullfile(data_folder, 'stat.csv');

For BIDS datasets, the stat file can be generated from ``participants.tsv``
(numeric columns plus a ``group`` column) with
``osp_bids2job(bidsDir, 'statFile', 'stat.csv')``,
``OspreyBIDSApp(..., 'statFile', 'on')`` or the *Create stat.csv* option
of the app's BIDS import (see :ref:`bids-datasets`). It is never created
automatically.

Specifying the output folder
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In this section of the job file, you specify the full paths to an output
folder where the **Osprey** data container is saved in ``.mat`` format.
In addition, any exported files (for use with jMRUI, TARQUIN, or
LCModel) will be saved in separate sub-folders of the output folder.

The ``outputFolder`` variable specifies a full path to the output folder.

If the output folder does not exist yet, it will be created. Note that **Osprey** detects if the output folder already exists and contains data from a previous analysis. In this case, you will be prompted whether you would like to overwrite the existing output.

.. code-block:: matlab

 % Specify output folder
 % (MANDATORY)
 outputFolder = fullfile(data_folder, 'derivatives');

.. note ::

  In the job files in the ``exampledata`` folder of the **Osprey** repository,
  the ``which`` and ``strrep`` functions ensure that an output folder
  ``derivatives`` in the folder where the job file resides. When designing your own job file, you will have to provide the full path to your desired output folder.

.. _job-builder:

Creating job files with the CreateOspreyJob app
-----------------------------------------------

Instead of writing a job file by hand, you can build it interactively.
Type ``CreateOspreyJob`` in the MATLAB command window, or click **Create
Job** in the **Osprey** start screen. The app walks you through all job
options in seven steps (*Study*, *Datasets*, *Processing*, *Fitting*,
*Quantification*, *Output*, *Review*). A colored dot next to each step
shows whether that part of the job is complete.

-  **Datasets** are added one at a time with the **+ Add dataset**
   button. Each dataset card holds every file that belongs to one
   acquisition: metabolite data, water reference, short-TE water,
   metabolite-nulled data, MM water reference, T1-weighted image,
   external segmentation and SENSE reference. The *File types* check
   boxes choose which files the cards show. **Add multiple…** creates one
   dataset per selected metabolite file.
-  **Import BIDS…** scans a BIDS directory and fills in the dataset cards
   (see :ref:`bids-datasets`).
-  **Open job…** loads an existing ``.json`` or ``.m`` job file for
   editing.
-  The **Review** step lists all problems found (missing files,
   inconsistent file lists, missing model procedures, ...) and shows a
   live preview of the JSON job file.
-  **Save JSON** writes the job as a ``.json`` file. **Export .m…** writes
   an equivalent, commented ``.m`` job script. **Save & open in Osprey**
   saves the job and loads it in the **Osprey** GUI. **Run headless** runs
   the whole pipeline (``RunOspreyJob``).

The app can also be scripted:

.. code-block:: matlab

  app = CreateOspreyJob('myJob.json');   % open an existing job
  app.addDataset();                      % add an empty dataset card
  app.setDatasetFile(1, 'metab', '/data/sub-01/ses-01/mrs/sub-01_ses-01_svs.nii.gz');
  app.saveJSON('/data/derivatives/myJob.json');

.. _json-jobs:

JSON job files
--------------

Osprey accepts job files in two formats: MATLAB scripts (``.m``) and
JSON (``.json``). The CSV job format of earlier versions is no longer
supported. Please convert CSV jobs to JSON, for example by re-creating
them in the CreateOspreyJob app.

JSON job files contain the same information as ``.m`` job files. They are
read by ``OspreyJob`` and run by the compiled version of **Osprey**.
Values can be written with native JSON types; the string values (``"1"``,
``"0.5"``) used by older versions of **Osprey** are still accepted. A
minimal MEGA-PRESS job looks like this:

.. code-block:: json

  {
    "seqType": "MEGA",
    "editTarget": ["GABA"],
    "method": "Osprey_gLCM",
    "ModelProcedure": {
      "metab": ["3Step_Spline_invivo_MEGA-PRESS-GABA-off_Reg_Optim_Full_soft_constraint.json",
                "3Step_Spline_invivo_MEGA-PRESS-GABA-diff1_Reg_Optim_Full_soft_constraint.json"],
      "ref":   ["1Step_water.json"]
    },
    "lolim_range": 0.5, "uplim_range": 4.0,
    "savePDF": 1,
    "files":     ["/data/sub-01/ses-01/mrs/sub-01_ses-01_acq-megapress_svs.nii.gz",
                  "/data/sub-02/ses-01/mrs/sub-02_ses-01_acq-megapress_svs.nii.gz"],
    "files_ref": ["/data/sub-01/ses-01/mrs/sub-01_ses-01_acq-megapress_mrsref.nii.gz",
                  "/data/sub-02/ses-01/mrs/sub-02_ses-01_acq-megapress_mrsref.nii.gz"],
    "files_nii": ["/data/sub-01/ses-01/anat/sub-01_ses-01_T1w.nii.gz",
                  "/data/sub-02/ses-01/anat/sub-02_ses-01_T1w.nii.gz"],
    "outputFolder": "/data/derivatives/osprey"
  }

JSON keys map to the ``.m`` job options as follows:

.. list-table::
   :header-rows: 1
   :widths: 45 55

   * - JSON key
     - ``.m`` job option
   * - ``seqType``, ``editTarget``, ``dataScenario``, ``MultiVoxel``
     - same name
   * - ``SpecReg``, ``UnstableWater``, ``saveLCM``, ``savejMRUI``, ``saveVendor``, ``saveNII``, ``savePDF``
     - ``opts.<key>``
   * - ``SubSpecAlignment`` (string, or object with ``mets``/``mm``)
     - ``opts.SubSpecAlignment``
   * - ``SubSpecOrder``
     - ``opts.Order``
   * - ``ECCmetab``, ``ECCmm``
     - ``opts.ECC.raw``, ``opts.ECC.mm``
   * - ``undoPhaseCycle``
     - ``opts.load.undoPhaseCycle``
   * - ``method``, ``includeMetabs``, ``bLineKnotSpace``, ``fitMM``, ``controlFile``, ``customLCModelBinary``, ``GAP``
     - ``opts.fit.<key>``
   * - ``ModelProcedure`` (object with ``metab``, ``ref``, ``w``, ``mm``)
     - ``opts.fit.ModelProcedure``
   * - ``lolim_range``/``uplim_range`` (or ``range``)
     - ``opts.fit.range``
   * - ``lolim_rangew``/``uplim_rangew`` (or ``rangeWater``)
     - ``opts.fit.rangeWater``
   * - ``MM3coModel``, ``FWHMMM3co``
     - ``opts.fit.coMM3``, ``opts.fit.FWHMcoMM3``
   * - ``basisSetFile`` (file) / ``basisSet`` (file or folder)
     - ``opts.fit.basisSetFile`` / ``opts.fit.basissetFolder``
   * - ``RelaxationAtlas``, ``RelaxationAtlasAge``
     - ``opts.quantify.<key>``
   * - ``deface``
     - ``opts.img.deface``
   * - ``exportParams`` (folder)
     - ``opts.exportParams.flag = 1``, ``opts.exportParams.path``
   * - ``cosmetics`` (object with ``LB``, ``Zoom``), ``MoCo``
     - ``opts.cosmetics``, ``opts.MoCo``
   * - ``files``, ``files_ref``, ``files_w``, ``files_mm``, ``files_mm_ref``, ``files_nii``, ``files_seg``, ``files_sense``
     - same name; one entry per dataset. ``files_seg`` entries are arrays (``["c1.nii", "c2.nii", "c3.nii"]`` or ``["4D.nii"]``)
   * - ``file_stat``, ``outputFolder``
     - same name

Model procedures can be given as full paths or just as file names. File
names are looked up in the default model procedures shipped with
**Osprey**. If ``method`` is ``Osprey_gLCM`` and no model procedures are
given, **Osprey** uses the defaults for the sequence type.

.. _bids-datasets:

BIDS datasets
-------------

If your data are organized in `BIDS <https://bids.neuroimaging.io>`__
format (see *How to organize your raw data* in the Getting started
chapter), **Osprey** can create the job for you:

::

  myStudy/
    participants.tsv
    sub-01/ses-01/mrs/sub-01_ses-01_acq-press_svs.nii.gz
    sub-01/ses-01/mrs/sub-01_ses-01_acq-press_mrsref.nii.gz
    sub-01/ses-01/mrs/sub-01_ses-01_acq-shortTE_mrsref.nii.gz
    sub-01/ses-01/anat/sub-01_ses-01_T1w.nii.gz
    ...

``osp_bids2job`` scans the ``mrs`` and ``anat`` folders of each subject
and session and assigns every file a role:

-  ``_svs``/``_mrsi``/``_act`` files are metabolite data.
-  ``_mrsref``/``_ref`` files are water references.
-  ``_w``, ``_water`` and ``acq-shortTE`` files are short-TE water.
-  ``_mm``, ``_metnull`` and ``inv-`` files are metabolite-nulled data.
-  ``anat/*_T1w.nii[.gz]`` is the structural image.

Vendor formats (``.sdat``/``.spar``, ``.dat``, ``.7``, ``.rda``, ...)
named this way are recognized just like NIfTI-MRS files. Data stored in
sub-folders, such as ``mrs/sub-01_press/`` with an ``.sdat`` file, or
DICOM folders, are supported too.

**Datasets and jobs.** Every metabolite scan becomes one dataset. Water
references, short-TE water and MM scans are attached to the metabolite
scans whose BIDS entities they match. An entity that a reference does
not set matches any value. For example:

-  ``voi-pcc_echo-2_mrsref`` belongs to ``voi-pcc_echo-2_svs``.
-  ``voi-pcc_mrsref`` belongs to both echoes of ``voi-pcc``.
-  ``acq-shortTE_mrsref`` belongs to every scan of the session.

``OspreyBIDSApp`` creates one job per acquisition. Different ``acq-``
labels (such as PRESS and MEGA-PRESS) and different echo times
(``echo-1``, ``echo-2``) are never mixed in one job, because they need
different basis sets. Different regions (``voi-``) and runs (``run-``)
of one acquisition are datasets of the same job. For example, a study
with two echo times in four regions per session gives two jobs, each
with four datasets per session that share the session's T1w image.
``OspreyBIDSApp`` warns if the ``EchoTime`` values in the JSON sidecars
of one job differ.

**Short-TE water.** If no file is marked as short-TE water, the matching
water reference with the shortest ``EchoTime`` in its JSON sidecar is
used as short-TE water (``files_w``). It can also come from another
``echo-`` of the same region, and it is only used if its echo time is
shorter than that of the scan's own water reference. In the example
above, the ``echo-2`` datasets get the ``echo-1`` water reference as
short-TE water, and the ``echo-1`` datasets get none. To switch this
off, pass ``'shortTEWater', 'off'`` to ``osp_bids2job`` or
``OspreyBIDSApp``.

**Statistics file.** If ``participants.tsv`` exists, a statistics file
for ``file_stat`` can be generated from it. This file is not part of
BIDS, so it is only created on request: tick *Create stat.csv from
participants.tsv* in the import dialog, or pass ``'statFile', 'on'`` to
``OspreyBIDSApp``.

In the app, use **Import BIDS…** and select the datasets you want to use.
On the command line, or in a compiled or containerized setting, use the
BIDS-App style entry point:

.. code-block:: matlab

  % one job for all participants with MEGA-PRESS data, written to <bids>/derivatives/osprey
  OspreyBIDSApp('/data/myStudy', '', 'group', 'acq', 'mega');

  % one job per participant, custom options from a (partial) JSON job file, and run Osprey
  OspreyBIDSApp('/data/myStudy', '/data/myStudy/derivatives/osprey', 'participant', ...
                'participant_label', {'01', '02'}, 'config', 'myOptions.json', 'run', true);

  % one job per echo time, with a statistics file from participants.tsv
  OspreyBIDSApp('/data/myStudy', '', 'group', 'statFile', 'on');

All example datasets in the ``exampledata`` folder of the **Osprey**
repository with shipped data (``nifti-mrs``, ``sdat/UnEdited``,
``sdat/MEGA``, ``sdat/UnEdited_with_MM_data``, ``twix/UnEdited``) are
organized this way and can be used to try out the BIDS tools.