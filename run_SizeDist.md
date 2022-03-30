run_SizeDist is the lead function for the third step of processing, the Size_Distributions step. run_SizeDist is to be called after the Image_Analysis step is complete. run_SizeDist sets up the call to Generate_SizeDist by reading in the aircraft data, finding all of the PROC files to be read, and naming the output files.

**Required User Inputs:**
* **ncfile**: The aircraft data file for a given flight.
       (Example: _'/kingair_data/snowie17/work/123456.c1.nc'_)

* **probetype**: The directory in which the PROC files for a given flight are stored.
       (Example:_'/kingair_data/snowie17/OAP_processed/123456'_)

* **nChucks**: The number of CPU's to have performing parallel processing. The maximum is 8, which is recommended unless the file is very small.

* **threshold**: THIS IS ONLY APPLICABLE TO THE CIPG.FOR ALL OTHER PROBTYPES THIS CAN BE LEFT BLANK. It represents the shading threshold that will be considered 'shaded', by percentage. The default is 50.