Image_Analysis_core is called from run_Image_Analysis. This is the base MATLAB function for analyzing image data. Parallel processing is often used to speed-up this step. The choice to use parallel processing is made in the call to run_Image_Analysis. 

The purpose of this step is to calculate parameters about OAP images and to then use those parameters to filter out artifacts before they are counted in size distributions. All information calculated in this step is stored in a new NETCDF file that is named: 'PROC._date and time_._prbtype_.cdf'.

All parameter calculations and artifact rejections take place in the Image_Analysis_Classification_level's. The classification levels are called in order, starting with 1, from Image_Analysis_core. If the image fits the criteria for being an artifact, then it gets returned to Image_Analysis_core and nothing else is calculated about it. This is to save time because if the image is flagged as an artifact, then it is assumed to not be a real image, and thus any calculations about it would be meaningless. Reject_status is the variable that contains information about whether or not an image was flagged as an artifact. If the image was not flagged, then reject_status = 0. If the image is flagged, then the reject_status = the level at which it was flagged.


  **Inputs:**
* **infile:** full directory listing of the image file created during the OAP_to_NETCDF step.
* **outfile:** infilename with '.proc.cdf' at the end of the file name
* **probetype:** the shorthand name of the probe (ex. '2DS', 'CIPG', etc...)
* **n:** the starting point to start processing
* **nEvery:** the size of the data to be processed
* **threshold:** shaded cip-gray threshold percentage (defaults to 50 if not provided)