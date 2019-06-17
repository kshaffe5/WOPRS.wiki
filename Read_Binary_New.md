Read_Binary_New is the lead function for the Read_Binary step. The user calls Read_Binary_New along with the name of the input file, the name of the desired output file, and the probetype that produced the data file. This function displays an error if either the input file does not exist or the probetype is not supported.

**Required User Inputs:**
  * **infilename**: The full directory listing of the unprocessed input data file. 
       (Example:_'/kingair_data/snowie17/2DP/20170304/20170304.2d'_)
  * **outfilename**: The full directory listing of the desired output file. The user also can just set this to '1' if the 
       desired output file has the same name as the input file.
       (Example:_'/home/kshaffe5/files/DIMG.20170304.2DP'_)
       **or**
       (Example:_'1'_). Using the infilename example, choosing '1' as the outfilename is equivalent to setting the 
       outfilename as:
       _'/kingair_data/snowie17/2DP/20170304/20170304.2d'_