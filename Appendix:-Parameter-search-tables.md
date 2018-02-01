To run the DHSVM optimization, we have two important references I added to the References on our wiki:
Kelleher, Christa & Mcglynn, Brian & Wagener, Thorsten. (2017). Characterizing and reducing equifinality by constraining a distributed catchment model with regional signatures, local observations, and process understanding. Hydrology and Earth System Sciences. 21. 3325-3352. 10.5194/hess-21-3325-2017.
Kelleher, C., Wagener, T., and McGlynn, B.: Model-based analysis of the influence of catchment properties on hydrologic partitioning across five mountain headwater
subcatchments, Water Resour. Res., 51, 4109–4136,
https://doi.org/10.1002/2014WR016147, 2015.

In the 2017, they generated 10000 parameter sets and only found 27 that had a good performance. They admit that their study did not explore the global parameter space, but their design was to search 53 parameters within a uniform distribution.  This approach is silly (in my opinion).  The relationships between parameters as they are spatially distributed and sourced from spatial data can not be logically assigned by 53 random values, maybe with millions of runs they could get lucky and have physically reasonable guesses at the values.   

Here's what we can learn from their work: "While ranges remained wide for many parameters, ranges were greatly narrowed for several of the 53 model parameters. Narrowed ranges were observed especially for lateral conductivity (7) and its exponential decrease with depth (8), maximum (26) and minimum (27) understory stomatal resistance, and a scalar on overstory leaf area index (LAI) (50)" and "We found that all but five parameters exhibited statistically significant differences between their original and final value distributions. However, ranges were still wide for many parameter values." 

If most parameter ranges remain wide, we can use their work to assert that most DHSVM parameters are NOT that sensitive, and focus our study on those that are.  Further, their 53 do not include climate lapse rates in the analysis.  For Shiv's test runs, I propose four possible searches based on physical processes: climate, soils, vegetation, and ALL.

1. Explore only climate sensitivity with 3 parameters
| ParamID | parameter name             | Benchmark | Min      | Max     |
|---------|----------------------------|-----------|----------|---------|
| 1       | Temperature Lapse Rate     | -0.0048   | -0.0025  | -0.008  |
| 2       | Precipitation Lapse Rate   | 0.0006    | 0.0001   | 0.001   |
| 3       | Precipitation Multiplier   | 0.00001   | 0.000005 | 0.00003 |

2. Explore only soil sensitivity with two soil types that cover most of the area - Loam (61) and Sandy Loam (62) with 4 parameters and deriving related parameters from the values for Lateral conductivity as follows: 
| ParamID | parameter name           | Benchmark | Min     | Max  |
|---------|--------------------------|-----------|---------|------|
| 1       | Lateral Conductivity 61  | 0.0017    | 0.00001 | 0.01 |
| 2       | Exponential Decrease 61  | 0.5       | 0.25    | 2.5  |
| 3       | Lateral Conductivity 62  | 0.00017   | 0.00001 | 0.01 |
| 4       | Exponential Decrease 62  | 0.5       | 0.25    | 2.5  |

Related variables
Maximum Infiltration 61=Lateral Conductivity 61*10
Vertical Conductivity 61=Lateral Conductivity 61/10 (for three layers, same value)
Maximum Infiltration 62=Lateral Conductivity 62*10
Vertical Conductivity 62=Lateral Conductivity 62/10 (for three layers, same value)

3.  Explore only vegetation sensitivity
with three sensitive parameters (from Kelleher) and related variable links to the optimized parameters as follows: 
| ParamID | parameter name             | Benchmark | Min | Max  |
|---------|----------------------------|-----------|-----|------|
| 1       | Maximum Resistance 9       | 3000      | 500 | 3000 |
| 2       | Minimum Resistance 9       | 250       | 150 | 300  |
| 3       | Overstory Monthly LAI    9 | 0.5       | 0.5 | 6    |
Related variables
Maximum Resistance 9	
There are two variables, DREAM selects the first, the second is 0.75 the value of the first value
Minimum Resistance 9	
There are two variables, DREAM selects the first, the second is 0.75 the value of the first value
Overstory has 12 monthly values - #9 is evergreen forest, so just repeat the same parameter 12 times in the row. 

4.  Optimize all 10 parameters from 1-3 above with same relationship rules as given above.
| ParamID | parameter name             | Benchmark | Min      | Max     |
|---------|----------------------------|-----------|----------|---------|
| 1       | Temperature Lapse Rate     | -0.0048   | -0.0025  | -0.008  |
| 2       | Precipitation Lapse Rate   | 0.0006    | 0.0001   | 0.001   |
| 3       | Precipitation Multiplier   | 0.00001   | 0.000005 | 0.00003 |
| 4       | Lateral Conductivity 61    | 0.0017    | 0.00001  | 0.01    |
| 5       | Exponential Decrease 61    | 0.5       | 0.25     | 2.5     |
| 6       | Lateral Conductivity 62    | 0.00017   | 0.00001  | 0.01    |
| 7       | Exponential Decrease 62    | 0.5       | 0.25     | 2.5     |
| 8       | Maximum Resistance 9       | 3000      | 500      | 3000    |
| 9       | Minimum Resistance 9       | 250       | 150      | 300     |
| 10      | Overstory Monthly LAI    9 | 0.5       | 0.5      | 6       |
