# [PyPlaque.phenotypes](PyPlaque_phenotypes.md).fluorescence_plaque


## FluorescencePlaque(Plaque)

**FluorescencePlaque Class** 
This class contains a plaque obtained from fluorescence image. Class inherits from Plaque class 
and is also designed to hold a single virological plaque phenotype.

Args:
  mask (2D numpy array, required): A binary mask representing a single virological plaque 
                                  object.

  image (2D numpy array, required): A grayscale numpy array containing the image of a single 
                                  virological plaque object.

  centroid (float tuple, optional): A tuple containing the x and y coordinates of the centroid 
                                  of the plaque.

  bbox (float tuple, optional): A tuple containing the minr, minc, maxr, maxc limits of the 
                                bounding box surrounding the plaque.

Raises:
  TypeError: If the mask is not a 2D numpy array, if image is not a 2D numpy array, if centroid 
  is not a tuple of coordinates, or if bbox is not a tuple of limits.




