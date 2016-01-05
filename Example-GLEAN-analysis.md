### Download
The dataset and example scripts can be downloaded [here](https://www.dropbox.com/s/gcci69z9r4toerd/GLEAN_demo.zip?dl=0).

### Data
The data consist of 2 sessions of 10 minutes of eyes open resting state data recorded from 6 subjects on an Elekta Neuromag system (using the 204 planar gradiometers only). The data were band-pass filtered between 4 and 30 Hz and projected onto a regular 8 mm grid in source space using an LCMV beamformer. The data are saved as SPM12 MEEG objects in sensor space, and the beamformer weights are saved as a virtual montage.

### Analysis scripts
The analysis script for running the hidden Markov model with GLEAN is included in the above download. The example script is "glean_demo_script.m". Below is a more detailed explanation of this script.


#### Setup input data
Specify a list of data files to include in the analysis. This corresponds to the example dataset in /data/.

```matlab
data = {'./data/s01_rest1.mat'
        './data/s01_rest2.mat'
        './data/s02_rest1.mat'
        './data/s02_rest2.mat'
        './data/s03_rest1.mat'
        './data/s03_rest2.mat'
        './data/s04_rest1.mat'
        './data/s04_rest2.mat'
        './data/s05_rest1.mat'
        './data/s05_rest2.mat'
        './data/s06_rest1.mat'
        './data/s06_rest2.mat'};
```

#### Set up the directory in which to save the GLEAN analysis, and give this analysis a name.
The metadata and results will be saved in a .mat file by this name. Any data created by GLEAN will be saved in subfolders within the same directory as filename. Note that it is possible to create multiple GLEANs with different names within the same directory. GLEAN analyses may be run with different settings may be contained in the same directory but the data must NOT change.

##### Note on directory structure
Directories for each stage are specified using the .dir setting. If a full path is provided the files associated with this stage will be stored here. If a single directory name is provided it will place a subdirectory under the parent directory. If left blank it will assign a directory name based on the specified settings. The latter two options are preferred, as this makes it easier to run GLEAN with difference settings for the model or subspace, without having to recompute the envelopes every time, and also keep track of the data.


#### Settings
Below are settings for running a GLEAN analysis using the hidden Markov model. Settings are specified for each of the 3 main stages: envelope, subspace and model. Type "help glean_check" for more details on these settings.

```matlab
% Name for this GLEAN analysis:
glean_name = './glean_demo.mat');
    
% Clear settings
settings = struct;

% Envelope settings:
settings.envelope.overwrite = 0;
settings.envelope.log       = 0;
settings.envelope.fsample   = 20;
settings.envelope.mask      = './masks/MNI152_T1_8mm_brain.nii.gz';

% Subspace settings:
settings.subspace.overwrite                         = 0;
settings.subspace.normalisation                     = 'none';
settings.subspace.parcellation.file                 = './masks/fMRI_parcellation_ds8mm.nii.gz';
settings.subspace.parcellation.orthogonalisation    = 'symmetric';
settings.subspace.parcellation.method               = 'spatialBasis';

% Model settings:
settings.model.overwrite   = 0;
settings.model.hmm.nstates = 8;
settings.model.hmm.nreps   = 1;
```


#### Setting up the GLEAN analysis
Setting up the GLEAN analysis is achieved by calling "glean_setup". This takes the GLEAN name, the data and the settings and parses these inputs to create the GLEAN structure with its associated metadata and data/directory structure.

```matlab
GLEAN = glean_setup(glean_name,data,settings);
```

This returns a GLEAN structure containing all information necessary to run the analysis:
```
GLEAN = 

        name: './glean_demo.mat'
        data: {12x1 cell}
    envelope: [1x1 struct]
    subspace: [1x1 struct]
       model: [1x1 struct]
     results: [1x1 struct] 
```

#### Running the GLEAN analysis
Finally, the GLEAN analysis may be run:

```matlab
glean_run(GLEAN)
```

#### Producing results and outputs
Once the model has been inferred, GLEAN offers a number of options for generating post-hoc results (e.g. spatial and temporal properties of HMM states). See [[this page|Example-GLEAN-results]] for examples of how to generate these results.



