This is the second level that images are sent to from Image_Analysis_core. Only images that do have an artifact_status of 1 (aka not rejected) reach this function. This function is designed to catch holes that are caused by Poisson spots, and correct for them.



**Outputs:**
* **corrected_diameter:** The diameter of the image after it has been corrected for having a Poisson spot.
* **poisson_corrected:** '0' = not poisson corrected, '1' = poisson corrected
* **num_holes:** The total number of holes in the image.
* **num_pieces:** The total number of separate pieces in a single image. 
* **filled_area:** The total area of the image with all holes filled in (larger the true area of the image because Poisson spots make the image expand).