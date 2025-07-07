# [PyPlaque.specimen](PyPlaque_specimen.md).plaques_image_gray


## PlaquesImageGray(PlaquesMask)

**PlaqueImageGray Class** 
This class is designed to hold grayscale image data containing multiple plaque phenotypes with a 
respective binary mask. The class inherits from PlaquesMask.

Args:
  name (str, required): A string representing the name or identifier for the image sample. 

  image (np.ndarray,  required): A 2D numpy array containing grayscale image data of a 
                                virological plaque object, corresponding to the mask. 

  plaques_mask (np.ndarray, optional): A 2D numpy array representing the binary mask of all 
                                      virological plaque objects. Defaults to None.

  threshold (float, optional): A float between 0 and 1 representing a fixed threshold value for 
                            creating the binary mask. Defaults to None.

  sigma (int, optional): An integer representing the Gaussian blur sigma in pixels used by the 
                      fixed thresholding approach. Defaults to 5.

  use_picks (bool, optional): Indicates whether to use pick-based area calculation. 
                            Defaults to False.

Raises:
  TypeError: If `name` is not a string, if `image` is not a 2D numpy array, or if `plaques_mask` 
  is not provided and neither `threshold` nor `sigma` are specified.
  ValueError: If both `plaques_mask` and either `threshold` or `sigma` are not provided.




