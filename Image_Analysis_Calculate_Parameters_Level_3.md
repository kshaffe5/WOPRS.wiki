This is the third, and final, level that images are sent to from Image_Analysis_core. As with level 2, only images that are not rejected reach this function. This function is designed to calculate useful parameters about each image. Many parameters can be calculated using the built-in MATLAB function 'regionprops'. I recommend consulting the [regionprops help page](https://www.mathworks.com/help/images/ref/regionprops.html) before writing any new code to calculate something because there is a decent chance that regionprops can do it for you.


**Outputs/Calculated Parameters:**
* **aspect_ratio:** Major axis length / minor axis length. Larger values indicate more linear image shapes
* **diameter:** Diameter of the smallest enclosing circle (max diameter of the image). This value is not calculated for Poisson corrected images because they already have a diameter from level 2.
* **perimeter:** Number of shadowed pixels at the edge of an image.
* **area:** Number of shadowed pixels. This value is not calculated for Poisson corrected images because they already have an area from level 2.
* **area_ratio:** Measured area / area of the smallest enclosing circle. This is a measure of the circularity of the image. 1 = perfect circle, goes to 0 as an image gets less circular. This value is not calculated for Poisson corrected images because they already have an area_ratio from level 2.
* **orientation:** The angle between the x-axis and the major axis.
* **circularity:** Calculated using the formula (4*area*pi) / (perimeter^2). Only calculated for images above 10 pixels in diameter.
