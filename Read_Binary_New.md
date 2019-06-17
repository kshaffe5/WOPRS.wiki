Read_Binary_New is the lead function for the Read_Binary step. The user calls Read_Binary_New along with the name of the input file, the name of the desired output file, and the probetype that produced the data file. This function displays an error if either the input file does not exist or the probetype is not supported.

**Required User Inputs:**
  * _infilename_: The full directory listing of the unprocessed data file. 
                  (Example: '/kingair_data/snowie17/2DP/20170304/20170304.2d')
