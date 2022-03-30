run_SizeDist is the lead function for the third step of processing, the Size_Distributions step. run_SizeDist is to be called after the Image_Analysis step is complete. run_SizeDist sets up the call to Generate_SizeDist by reading in the aircraft data, finding all of the PROC files to be read, and naming the output files.

**Required User Inputs:**
* **ncfile**: The aircraft data file for a given flight.
       (Example: _'/kingair_data/snowie17/work/123456.c1.nc'_)

* **PROC_directory**: The directory in which the PROC files for a given flight are stored.
       (Example:_'/kingair_data/snowie17/OAP_processed/123456'_)

* **probe**: The probetype to be used for generating size distributions.
       (Example:_'2DS'_)

* **setupfile**: The file that includes all of the setup information to be used for generating size distributions. If the user hasn't changed the default name of this file then it should be something like:  _'/username/WOPRS/Size_Distributions/setup_SizeDist.txt'_