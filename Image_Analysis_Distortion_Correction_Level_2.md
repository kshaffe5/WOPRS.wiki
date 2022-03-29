This is the second level that images are sent to from Image_Analysis_core. Only images that do have an artifact_status of 1 (aka not rejected) reach this function. This function is designed to catch holes that are caused by Poisson spots, and correct for them.

Poisson spots occur in spherical particles and they manifest as holes in the center of the image, such that the images look like donuts. In order for an image to be considered for Poisson spot correction it must have only 1 hole and be somewhat circular. Because of the resolution of the probes the smaller the image, the less circular a spherical image will appear. Therefore the criteria for an image to be Poisson spot corrected has to be size-dependent. 

* **For particles with a filled area greater than 150 pixels:** The filled area must be at least 70% of the area of the smallest enclosing circle 
* **For particles with a filled area between 50 and 150 pixels:** The filled area must be at least 60% of the area of the smallest enclosing circle
* **For particles with a filled area smaller than 50 pixels:** All images with 1 hole are Poisson corrected because the resolution is too low to differentiate particle shapes.

Images that are corrected for Poisson spots are corrected using the method proposed in Korolev 2007.

**Outputs:**
* **corrected_diameter:** The diameter of the image after it has been corrected for having a Poisson spot.
* **poisson_corrected:** '0' = not poisson corrected, '1' = poisson corrected
* **num_holes:** The total number of holes in the image.
* **num_pieces:** The total number of separate pieces in a single image. 
* **filled_area:** The total area of the image with all holes filled in (larger the true area of the image because Poisson spots make the image expand).