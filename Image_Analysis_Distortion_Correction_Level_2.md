This is the second level that images are sent to from Image_Analysis_core. Only images that are not flagged at level 1 reach this function. This function is designed to catch large holes that are caused by Poisson spots. There are 2 criteria that the images have to meet to not be flagged at this level:

**This criteria is arbitrary and is subject to change.**

**1)** If the image has 1 hole, then the area of the hole cannot be larger than the area of the shadowed image.

**2)** If the image has more than 1 hole (which often happens with larger ice particles), the total area of the holes cannot exceed 2x the shadowed area. 


**Outputs/Calculated Parameters:**
* **num_holes:** The total number of holes in the image.
* **hole_area:** The total area of any hole(s) found in the image, in terms of number of pixels.
* **reject_status:** 0 if meets every criteria, 2 if it doesn't. If reject_status is 2, then the image will be returned to Image_Analysis_core and it will not go through the next level. 