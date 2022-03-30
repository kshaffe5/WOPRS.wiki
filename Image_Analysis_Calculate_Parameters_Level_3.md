This is the third, and final, level that images are sent to from Image_Analysis_core. As with level 2, only images that are not rejected reach this function. This function is designed to calculate useful parameters about each image. Many parameters can be calculated using the built-in MATLAB function 'regionprops'. I recommend consulting the [regionprops help page](https://www.mathworks.com/help/images/ref/regionprops.html) before writing any new code to calculate something because there is a decent chance that regionprops can do it for you.


**Outputs/Calculated Parameters:**
* **eccentricity:** A measure of image circularity. 0 is a circle, 1 is a line segment.
* **circularity:** Another measure of image circularity. Calculated by the equation (4*area*pi)/(perimeter^2). 1 for a perfect circle, less for anything non-circular.
* **orientation:** The angle between the x-axis and the major axis.
* **reject_status:** 0 if meets every criteria, 2 if it doesn't. If reject_status is 2, then the image will be returned to Image_Analysis_core and it will not go through the next level. 