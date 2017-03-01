**Vectors** are mathematical constructs that contain multiple values,referenced using their indices.

A vector is a [[Ring|Concepts-(Mathematics)#ring]], [[MultiDimensional|Concepts-(Mathematics)#multidimensional]], 
[[Divisible|Concepts-(Mathematics)#divisible]], and [[Metrizable|Metrics]].

The primary implementations for Vectors is the **RegularVector**. Additionally **Scalar**, **Vector2D**, and 
**Vector3D** handle general properties and operations of one, two and respectively three dimensional vectors.

Given two Vectors:

    Vector basketBall = new Vector2D(20,-5);
    Vector tennisBall = new Vector2D(41,17);

You can calculate their combined length.

    double combinedDistance = basketBall.add(tennisBall).getMagnitude();

Or the angle between them.

    double angle = Math.toDegrees(basketBall.angleTo(tennisBall));

