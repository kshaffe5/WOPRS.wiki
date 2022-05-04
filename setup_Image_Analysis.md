This function contains the interarrival time threshold for flagging via the interarrival_reject variable, and all of the probe-specific information necessary for generating the PROC and SD files. Users don't have to edit this file, and are encouraged not to unless they have a good reason to do so. 

**Inputs**:
* **probename** - '2DS','HVPS','2DC','2DP', or 'CIP'

**Outputs**:
* **boundary**
* **boundarytime**
* **diodesize**
* **diodenum**
* **armdist**
* **wavelength**
* **clockfactor**