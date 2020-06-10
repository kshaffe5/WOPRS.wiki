This is the first level that images are sent to from Image_Analysis_core. This function is designed to catch streakers and stuck-bits. There are 3 criteria that the images have to meet to not be flagged at this level:

**This criteria is arbitrary and is subject to change.**

**1)** The image must have at least 1 shadowed pixel. (This should never happen but in the event of any errors they should be caught here)

**2)** The image must be less than 500 pixels in length. Any image longer than this is almost certainly a streaker or stuck bit.

**3)** The image cannot be 5x wider than it is tall, or vice-versa. This is supposed to catch egregiously stretched or squished images that occur as a result of an incorrect true airspeed being used by the probe. 


**Outputs/Calculated Parameters:**
* **slicecount:** The width of the image in terms of pixels.
* **height:** The height of the image in terms of pixels.
* **equiv_diam:** The maximum diameter of the image. Calculated by drawing the smallest possible enclosing circle around the image and then taking the diameter of that circle. 
* **area:** The area of the image in terms of the total number of shadowed pixels. 
* **reject_status:** 0 if meets every criteria, 1 if it doesn't. If reject_status is 1, then the image will be returned to Image_Analysis_core and it will not go through the next two levels. 