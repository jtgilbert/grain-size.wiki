# Introduction

The grain size tool uses a single or multiple measurements of grain size distribution (e.g., Wolman (1954) pebble count) to extrapolate estimates of $D_{16}$, $D_{50}$, and $D_{84} along with an uncertainty range for each to every segment or reach of a drainage network GIS layer. Additionally, the tool produces a .json file where full grain size distribution information is stored for each reach (i.e., the fraction of each size class in the bed). The steps are outlined below, followed by a more in-depth description of each.

# Algorithm Steps

1. Calculate D16, D50 and D84 and their uncertainty from grain size distribution measurements.
2. Find Dmax for measurements and parameterize a linear equation or scalar for estimating Dmax.
3. Find the flow depth required to transport the D16, D50, and D84 at measurement reaches.
4. Find hydraulic geometry coefficients associated with the critical depths.
5. Extrapolate critical depths to each drainage network segment based on parameterized hydraulic geometry relationship.
6. Estimate D16, D50, D84 at each segment using the Shields equation and the Gilbert (2022) method for estimate critical Shields stress. Estimate Dmax using the relationship developed in step 2.
7. Take the square root of the measurement data to normalize the original distributions and fit normal distribution parameters for each measurement. Take the average of each for the final parameters.
8. For each drainage network segment, fit new normal distribution parameters using the parameters from the measurement reaches as a starting point. These parameters are adjusted until the error between D16, D50, and D84 found from generating a new distribution is minimized compared against the actual D16, D50, and D84 values attributed to the segment in step 6.
9. Generate a distribution using the solved parameters, remove fractions finer than sand and coarser than the predicted Dmax for the segment. Calculate the fraction of the resulting distribution within each half-phi size interval and store the data in the output .json file.

## Calculating D16, D50, and D84 for measurements and quantifying uncertainty

For each measurement, the data is bootstrapped with replacement 100 times. For each bootstrap, values are selected until the number of values is 80% of the total number of measurement values. For each bootstrap, the 16th, 50th, and 84th percentile of the data is recorded, generating a distribution of each consisting of 100 values. The values for D16, D50, and D84 are then set as the mean of these distributions with the uncertainty being characterized as plus or minus two standard deviations. Additionally, the reach slope and contributing drainage area is recorded (from the drainage network attributes).

## D max

for each measurement, the Dmax (i.e., the largest grain size measured) is also recorded in order to parameterize a function for estimating Dmax at each reach. If there is more than one measurement, a linear equation relating reach slope to Dmax is parameterized, which can then be used at each segment. If there is a single measurement, The Dmax is divided by the D84 value to record a factor by which D84 can be multiplied to estimate Dmax.

## Critical Depth

For each measurement reach, after the D16, D50, and D84 are calculated the depth required to mobilize each of these sizes (critical depth) is estimated using the Gilbert (2022) method for calculating critical Shields stress, along with the Shields function. Critical Shields stress for a given grain size is calculated as $a\left ( \frac{D_{i}}{D_{50}} \right )^{-0.68}$ 






Wolman, M. G. (1954). A method of sampling coarse river‐bed material. EOS, Transactions American Geophysical Union, 35(6), 951-956.