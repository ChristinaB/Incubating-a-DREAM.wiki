
# Methods
In our improved process, any researcher with Python coding skills will be able to efficiently generate updating hydrometeorology forcings using local datasets, locally validated assumptions, anywhere in the world, for any time period of interest. We propose a 4-step research plan:

# Observed and modeled data
The first step was to download, store, and format available observed and modeled hydrometeorology time series. Long term climate stations and WRF gridded hydrometeology (Salathe et al., 2014) will be used to assess the lapse rates between the low elevation observations and the long term physics based monthly averages at high elevations.  

Explain using Livneh code to handle spatial interpolation and wind. 

Explain using existing DHSVM model for the Skagit

# Build physics-based lapse rate component
The second step was to develop a Landlab component that can flexibly reproduce a grid of interpolated hydrometeorology variables. This included using empirical and theoretical relationships to derive high elevation correlations between precipitation, temperature and radiation using observations at lower elevations.

# Optimize model parameters
We used DREAM multiobjective optimization in Dakota to calibrate empirical parameters.  This will generate a gridded time series of hydromet variables that match WRF long term averages, updated to near real time, and with correlations that can be used to generate long time series (1915-2099) based on corrections to existing gridded datasets (Livneh et al., 2013;  MACA: Abatzoglou and Brown, 2012). 

# Cloud environment
Steps 1-3 were executed in a cloud environment.  The Consortium of Universities Allied for Hydrologic Science (CUAHSI) has a docker image of the software environment needed for us to use the proposed tools. We propose to work with UW Cloud Computing to launch the process from HydroShare, using a dockerized image on a commercial cloud platform to compare the costs and benefits between using CyberGIS (currently used), Azure and Amazon Web Services.


# Experimental Design

Reduce streamflow (Q) residuals using DREAM
Test lapse rate (T, P) sensitivity and optimization
Target audience - flood and sediment modelers working in mountain watersheds for disaster prediction
Focused study - peak events, 3hrly model timestep

Test 1: Use DREAM to optimize model with constant lapse rates within range [3-7 C] + 7 other parameters

Test 2: Use DREAM optimized 7 parameters with daily spatially variable lapse rates

Test 3: Use DREAM to optimize model with 7 parameters and daily spatially variable lapse rates

