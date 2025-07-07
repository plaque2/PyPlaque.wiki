# [PyPlaque.phenotypes](PyPlaque_phenotypes.md).crystal_violet_plaque


## CrystalVioletPlaque(Plaque)

**CrystalVioletPlaque Class**
This class contains a plaque obtained from crystal violet image. Class inherits from Plaque class 
and is also designed to hold a single virological plaque phenotype.

Args:
  mask (2D numpy array, required): A binary mask representing a single virological plaque 
                                  object.

  image (numpy array, required): A numpy array containing either an RGB or grayscale image of 
                                a single virological plaque object. The array should have 
                                dimensions between 2 and 3 inclusive.

  centroid (float tuple, optional): A tuple containing the x and y coordinates of the centroid 
                                  of the plaque.

  bbox (float tuple, optional): A tuple containing the minr, minc, maxr, maxc limits of the 
                              bounding box surrounding the plaque.

Raises:
  TypeError: If the mask is not a 2D numpy array, if image is not a 2D or 3D numpy array with 
  dimensions between 2 and 3 inclusive, if centroid is not a tuple of coordinates, or if bbox 
  is not a tuple of limits.




