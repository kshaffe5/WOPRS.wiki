Generate_SizeDist is called by run_SizeDist, and is where the actual calculations occur when creating size distribution files. 

The first thing that this function does is it reads in the setup_SizeDist file.

Generate_SizeDist then calculates the sample area for each diameter bin by using the diameter in the middle of the two bin edges. The sample area formula depends on the choice of using only 'all-in' images or both 'all-in' and center-in' images. Sample area is multiplied by the true airspeed from the aircraft data to find the sample volume per second. Images are then sorted on a second-by-second basis into bins based on diameter and artifact_status. These counts are then divided by the sample volume to find the binwise size distributions on a second-by-second basis.