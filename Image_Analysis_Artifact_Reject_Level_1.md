This is the first level that images are sent to from Image_Analysis_core. This function is designed to catch streakers and stuck-bits. There are several criteria that the images have to meet to not be flagged at this level. The following describes what the artifact_status values mean (as of 3/29/2021):

**1)** The image is not rejected.

**2)** 'Zero image' The image does not have at least 1 shadowed pixel.

**3)** 'Shattered particle'. This artifact status is not currently in use as interarrival times appear to be unusable.

**4)** 'Streaker'. The image is 10x longer than it is wide.

**5)** 'Stuck bit'. The image is 4 or more pixels long, but only 1 pixel wide.

**6)** 'Sliced image'. At least 10% of the first slice in an image is shadowed.

**7)** 'Multiple particle' or 'Broken images'. There is more than 1 'particle' in a single image AND the total area of the image is smaller than 300 pixels, the largest piece is smaller than 75 pixelss, and the largest piece is less than 80% of the total area of the image OR the largest piece is less than 75% of the total area of the image, there are more than 5 pieces, and the largest piece is less than 200 pixels.


**Outputs/Calculated Parameters:**
* **slicecount:** The width of the image in terms of pixels.
* **in_status:** How much of the particle is visible in the image. 'A' means that the entire particle was imaged, 'I' means that the center of the particle is in the image, and 'O' means that the center of the particle is not in the image.
* **reject_status:** Described above