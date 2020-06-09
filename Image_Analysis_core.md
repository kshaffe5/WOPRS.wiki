Image_Analysis_core is called from run_Image_Analysis. This is the base MATLAB function for analyzing image data. 


  **Inputs:**
* **infile:** full directory listing of the image file created during the OAP_to_NETCDF step.
* **outfile:** infilename with '.proc.cdf' at the end of the file name
* **probetype:** the shorthand name of the probe (ex. '2DS', 'CIPG', etc...)
* **n:** the starting point to start processing
* **nEvery:** the size of the data to be processed
* **threshold:** shaded cip-gray threshold percentage (defaults to 50 if not provided)