#### Overview
GLEAN offers a number of functions for group analyses. Each function takes as an input an existing GLEAN structure and a list of settings, and outputs an updated GLEAN structure with the results saved as a new field in GLEAN.results. The group design is specified in the settings, using a group design matrix and list of contrasts. For more details type "help glean".

#### Group differences in power (not state specific)

_glean.group_power.m_

1. Loads the envelope data for each session and removes weights weights normalisation. 
2. Computes the variance of the envelope as a measure of signal power. Save to a .nii file.
3. Run FSL randomise to perform permutation testing, read in either the FWE corrected or uncorrected t-stats as the results, and save to new .nii files.
4. Append results structure to GLEAN structure.


#### Group differences in state-specific power

_glean.group_statewise_power.m_

1. Loads the envelope data for each session and removes weights weights normalisation. 
2. Perform multiple linear regression with the state time courses as the regressors and the envelope data as the data. Use the beta parameters for each state as the statistic of interest.
3. Run FSL randomize on these statistics to perform permutation testing, read in either the FWE corrected or uncorrected t-stats as the results, and save to new .nii files.
4. Append results structure to GLEAN structure.


#### Group differences in HMM temporal properties

_glean.group_temporal_stats.m_

1. Compute the temporal properties of each state and session, using each session’s portion of the Viterbi path.
2. Impute missing values (for sessions with no state visits) as the (within-group) mean.
3. Compute group difference t-stats via the GLM, using the group design matrix and contrasts.
4. Repeat steps 2-3 using a randomly permuted design matrix.
5. Compute p-values from the permutation results.
6. Append results structure to GLEAN structure.


#### Group differences in HMM transition probabilities

_glean.group_transitions.m_

1. Compute the state transition probabilities for each session, using each session’s portion of the Viterbi path.
2. Impute missing values (for sessions with no state visits) as the (within-group) mean.
3. Compute group difference t-stats via the GLM, using the group design matrix and contrasts.
4. Repeat steps 2-3 using a randomly permuted design matrix.
5. Compute p-values from the permutation results.
6. Append results structure to GLEAN structure.


#### Group differences in HMM network matrices (version 1)

_glean.group_netmats.m_

1. Concatenate envelope data for all sessions.
2. Compute state specific network matrices for each group and state, by selecting the portion of the concatenated data corresponding to each group.
3. Compute differences between groups using the specified contrast.
4. Repeat steps 2-3 using a randomly permuted design matrix.
5. Compute p-values from the permutation results.
6. Append results structure to GLEAN structure.


#### Group differences in HMM network matrices (version 2)

_glean.group_netmats2.m_

1. Compute state specific network matrices for each session and state, by selecting the portion of the concatenated data corresponding to each session.
2. For each state, exclude sessions with fewer observations than nodes.
3. Run FSL randomize on these network matrices to perform permutation testing, without FWE correction and save the t-stats to new .nii files.
4. Append results structure to GLEAN structure.
