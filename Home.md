Welcome to the eddies-R2 wiki!

This is an eddy detection algorithm that uses netCDF data for the PIE017 at ISAE-SUPAERO.

This is an eddy detection python open code to be used in research and student projects. It uses a simple method to detect eddies using oceanic currents data by: 
- Calculating the Okubo-Weiss parameter and the local minima to find candidate eddies.
- Calculating the R2 of certain characteristics of the possible eddies compared to an ideal Gaussian eddy. 
- To be chosen as an eddy, the R2 has to be within a set confidence level.

Based on the Matlab code provided by: 
2013, M. R. Petersen et al., "A three-dimensional eddy census of a high-resolution global ocean simulation".
