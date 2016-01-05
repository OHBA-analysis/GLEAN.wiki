### Overview
The main three stages of GLEAN run the envelope, subspace and model inference stages. GLEAN also has various functions for generating results from the inferred model. Each function takes as an input an existing GLEAN structure and a list of settings, and outputs an updated GLEAN structure with the results saved as a new field in GLEAN.results. Examples of some HMM results are described below. For a more comprehensive list, type "help glean"


#### Computing temporal properties the state time courses
```matlab
settings = struct('plot',1)
GLEAN = glean_temporal_stats(GLEAN,settings)
```

GLEAN now contains a new field "temporal_stats" within GLEAN.results:
```
>> GLEAN.results

ans = 

          settings: [1x1 struct]
               dir: './envelope_L0_R20_F0-Inf/fMRI_parcellation_ds8mm_Ms_Nn/...'
    temporal_stats: [1x1 struct]
```


This results field contains the stats and plots for each of the temporal statistic, e.g. "Fractional Occupancy":

```
>> GLEAN.results.temporal_stats.FractionalOccupancy

ans = 

    label: 'Fractional occupancy'
    units: '%'
    stats: [12x8 double]
    plots: [1x1 struct]
```

To open the plots for this statistic:
```matlab
>> open(GLEAN.results.temporal_stats.FractionalOccupancy.plots.stats)
```



#### Creating spatial maps for each state

#### Plotting the state time courses

```matlab
glean_plot_timecourse(GLEAN)
```