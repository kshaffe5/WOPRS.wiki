This is the third, and final, level that images are sent to from Image_Analysis_core. Only images that are not flagged at levels 1 and 2 reach this function. This function is designed to catch all other artifacts that are not caught by levels 1 and 2. This function is designed to be subject to change indefinitely. Any user who wants to add new criteria should do so in this function. At this time, there are 2 criteria that the images have to meet to not be flagged at this level:

**This criteria is arbitrary and is subject to change.**

**1)** The largest piece must be larger than half the area of all of the other pieces combined or the largest piece must be larger than 500 pixels in area.

**2)** The total area of all of the pieces combined must be greater than 300 pixels or there are less than 5 pieces.


**Outputs/Calculated Parameters:**
* **eccentricity:** A measure of image circularity. 0 is a circle, 1 is a line segment.
* **circularity:** Another measure of image circularity. Calculated by the equation (4*area*pi)/(perimeter^2). 1 for a perfect circle, less for anything non-circular.
* **orientation:** The angle between the x-axis and the major axis.
* **reject_status:** 0 if meets every criteria, 2 if it doesn't. If reject_status is 2, then the image will be returned to Image_Analysis_core and it will not go through the next level. 