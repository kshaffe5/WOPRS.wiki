Image_Analysis_core is called from run_Image_Analysis. This is the base MATLAB function for analyzing image data. Parallel processing is often used to speed-up this step. The choice to use parallel processing is made in the call to run_Image_Analysis. 

The purpose of this step is to calculate parameters about OAP images and to then use those parameters to filter out artifacts before they are counted in size distributions. All information calculated in this step is stored in a new NETCDF file that is named: 'PROC._date and time_._prbtype_.cdf'.


  **Inputs:**
* **infile:** full directory listing of the image file created during the OAP_to_NETCDF step.
* **outfile:** infilename with '.proc.cdf' at the end of the file name
* **probetype:** the shorthand name of the probe (ex. '2DS', 'CIPG', etc...)
* **n:** the starting point to start processing
* **nEvery:** the size of the data to be processed
* **threshold:** shaded cip-gray threshold percentage (defaults to 50 if not provided)