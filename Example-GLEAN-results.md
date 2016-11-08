#### Overview
The main three stages of GLEAN run the envelope, subspace and model inference stages. GLEAN also has various functions for generating results from the inferred model. Each function takes as an input an existing GLEAN structure and a list of settings, and outputs an updated GLEAN structure with the results saved as a new field in GLEAN.results. Examples of some HMM results are described below. For a more comprehensive list, type "help glean"

#### Plotting the state time courses

The inferred HMM state time courses may be displayed as follows:

```matlab
glean.plot_timecourse(GLEAN)
```

#### Computing temporal properties the state time courses
The function "glean.temporal_stats" will generate summary statistic of these state time courses, and append these results to the GLEAN structure:

```matlab
settings = struct('plot',1)
GLEAN = glean.temporal_stats(GLEAN,settings)
```

GLEAN now contains a new field "temporal_stats" within GLEAN.results:

```matlab
>> GLEAN.results.temporal_stats

ans = 

           nOccurrences: [1x1 struct]
    FractionalOccupancy: [1x1 struct]
           MeanLifeTime: [1x1 struct]
     MeanIntervalLength: [1x1 struct]
                Entropy: [1x1 struct]
               settings: [1x1 struct]

```


This results field contains the settings, as well as the stats and plots for each of the temporal statistic, e.g. "Fractional Occupancy":

```matlab
>> GLEAN.results.temporal_stats.FractionalOccupancy

ans = 

    label: 'Fractional occupancy'
    units: '%'
    stats: [12x8 double]
    plots: [1x1 struct]
```

To open the plots for this statistic:
```matlab
open(GLEAN.results.temporal_stats.FractionalOccupancy.plots.stats)
```

#### Creating spatial maps for each state
The function "glean.pcorr" will create spatial maps for each state, by computing the partial correlation between each session's state time courses and the envelope data at each voxel. These maps may be output as .nii files (or alternatively as .mat files), and may be computed using the voxelwise or parcelwise data:

```matlab
settings            = [];
settings.format     = 'nii';
settings.space      = {'parcel'};
GLEAN = glean.pcorr(GLEAN,settings);
```

GLEAN now contains a new field "temporal_stats" within GLEAN.results:

```matlab
>> GLEAN.results.pcorr

ans = 

       voxel: [1x1 struct]
      parcel: [1x1 struct]
    settings: [1x1 struct]

```

This results field contains the settings, as well as spatial maps in each subspace (voxel/parcel) for each session and the group average:

```matlab
>> GLEAN.results.pcorr.voxel

ans = 

    sessionmaps: {12x1 cell}
      groupmaps: {'.../results/pcorr/voxel/group_pcorr_0-InfHz.nii'}
```

These .nii maps may be opened for viewing, for example in fslview e.g.

```matlab
fslview(GLEAN.results.pcorr.parcel.sessionmaps{1},[])
```

(using the `fslview` wrapper function in OSL)

