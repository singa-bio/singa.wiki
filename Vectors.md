**Vectors** are mathematical constructs that contain multiple values,referenced using their indices. 

A vector is a [[Ring|Concepts-(Mathematics)#ring]], [[MultiDimensional|Concepts-(Mathematics)#multidimensional]], [[Divisible|Concepts-(Mathematics)#divisible]], and [[Metrizable|Metrics]].

Each method returns a new Vector object and the original vector is not modified.

The primary implementation for Vectors is RegularVector. Additionally Scalar, Vector2D, and Vector3D handle general properties and operations of one, two and three dimensional vectors. Basically this is an regular vector with the constraint, that it can only contain a certain amount of values. Additionally it is able to perform operations that are solely defined for those special vectors.

