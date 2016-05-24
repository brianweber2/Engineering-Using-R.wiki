# Wave and Current Force Calculation on a Vessel/Barge

I have created a script called wave_current_forces.R that calculates wave and current force based on the particle's fluid velocity. Please refer to DNV-RP-C205 Section 6.1 for the first principle equation utilized, and the Appendices where the added mass and drag coefficients are assumed based on geometry.

**Note: Units are in SI or metric**

## wave_current_forces.R

This script takes in all the inputs listed below and performs an integration of the particle velocity due to waves and current along the draft of the vessel. The particle velocity and acceleration for the wave are dependent upon water depth, or z. 

## Inputs
* _bargeLength_ = barge or vessel length
* _bargeDraft_ = barge or vessel draft
* _subALong_ = barge or vessel submerged area in the longitudinal direction
* _Cd_ = drag coefficient assumed from DNV-RP-C205 or other reference
* _Ca_ = added mass coefficient assumed from DNV-RP-C205 or other reference
* _dmax_ = maximum water depth in meters
* _rhoSW_ = density of seawater in kg/m^3
* _Hs_ = significant wave height in meters
* _Tp_ = peak wave period in seconds
* _Uc_all_ = all analyzed current speeds
* _g_ = acceleration due to gravity in m/s^2
* _c_ = wave velocity in m/s
* _lambda_ = wave length in meters
* _k_ = wave number in 1/meters
* _Uw_z_f_ = wave particle velocity that is a function of z (water depth)
* _Aw_z_f_ = wave particle acceleration that is a function of z (water depth)
* _Fw_ = wave and current force that is a function of water depth
* _Fw_all_ = total force due to wave and current in metric tons; results in a vector of length depending on Uc_all
* _Fwave_ = only wave force in metric tons

## Visualizing the data for a large amount of cases

A series of load cases were performed for different wind speeds, significant wave heights, peak wave periods, headings, barges and water depth. The script below breaks the data up using ggplot2 library to visualize the results.

_The data read in for the results1.R script is labeled "Hedron and Arapaho Forces.csv"_

### Plots generated from results1.R script

![](https://github.com/brianweber2/Engineering-Using-R/blob/master/Wave%20and%20Current%20Force/Arapaho%20Environmental%20Forces%20(Water%20Depth%20%3D%2040ft).png)

![](https://github.com/brianweber2/Engineering-Using-R/blob/master/Wave%20and%20Current%20Force/Arapaho%20Environmental%20Forces%20(Water%20Depth%20%3D%2080ft).png)

![](https://github.com/brianweber2/Engineering-Using-R/blob/master/Wave%20and%20Current%20Force/Hedron%20Environmental%20Forces%20(Water%20Depth%20%3D%2040ft).png)

![](https://github.com/brianweber2/Engineering-Using-R/blob/master/Wave%20and%20Current%20Force/Hedron%20Environmental%20Forces%20(Water%20Depth%20%3D%2080ft).png)