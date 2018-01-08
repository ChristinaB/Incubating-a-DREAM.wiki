
# Objectives
In our improved process, any researcher with Python coding skills will be able to efficiently generate updating hydrometeorology forcings using local datasets, locally validated assumptions, anywhere in the world, for any time period of interest. We propose a 4-step research plan:

Aim 1 will be to conduct the data wrangling for observed and modeled hydrometeorology time series. Long term climate stations and WRF gridded hydrometeology (Salathe et al., 2014) will be used to assess the lapse rates between the low elevation observations and the long term physics based monthly averages at high elevations.

Aim 2 will be to develop a Landlab component that can flexibly reproduce a grid of interpolated hydrometeorology variables. This will include using empirical and theoretical relationships to derive high elevation correlations between precipitation, temperature and radiation using observations at lower elevations.

Aim 3 will use DREAM multiobjective optimization in Dakota to calibrate empirical parameters.  This will generate a gridded time series of hydromet variables that match WRF long term averages, updated to near real time, and with correlations that can be used to generate long time series (1915-2099) based on corrections to existing gridded datasets (Livneh et al., 2013;  MACA: Abatzoglou and Brown, 2012). 

Aim 4 will be to execute the process in a cloud environment.  The Consortium of Universities Allied for Hydrologic Science (CUAHSI) has a docker image of the software environment needed for us to use the proposed tools. We propose to work with UW Cloud Computing to launch the process from HydroShare, using a dockerized image on a commercial cloud platform to compare the costs and benefits between using CyberGIS (currently used), Azure and Amazon Web Services.

This project establishes a process to overcome current limitations in continental and global scale hydrometeorology datasets to provide greater control over the use of local datasets and microclimatology to improve interpolation of hydrometeorology across data sparse mountain watersheds. The open source Landlab component and use of multi-objective optimization will provide a valuable resource for the wider scientific community struggling to select which climate forcing dataset is best for representing local watershed scale processes - from high mountain Asia, to South America cordillera, and to the North Cascades in the Pacific Northwest.	

# Success Criteria

Reduce Q residuals using DREAM
Test lapse rate sensitivity and optimization

Completed experimental design for a target audience and focused study

# Deliverable Timeline

Week 1-2 Refine Narrative and Milestone Diagram

Week 2-4 Build Landlab Component, Run DREAM for existing DHSVM in Skagit watershed

Week 5-6 Refine code and strategize around obstacles

Week 7-8  DREAM with more experiments

Week 9-10 Draft Paper, Prepare Code and Data for Publication
