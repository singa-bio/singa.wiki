**Vectors** are mathematical constructs that contain multiple values,referenced using their indices.

A vector is a [[Ring|Concepts-(Mathematics)#ring]], [[MultiDimensional|Concepts-(Mathematics)#multidimensional]], [[Divisible|Concepts-(Mathematics)#divisible]], and [[Metrizable|Metrics]].

Each method returns a new Vector object and the original vector is not modified.

The primary implementation for Vectors is RegularVector. Additionally Scalar, Vector2D, and Vector3D handle general properties and operations of one, two and three dimensional vectors. Basically this is an regular vector with the constraint, that it can only contain a certain amount of values. Additionally it is able to perform operations that are solely defined for those special vectors.

### Example:

A basketball and a tennis ball are thrown on a field. They come to a rest and you measure their positions relative to to point where they have been thrown from. The basketball lays at (20,-5) and the tennis ball at (41, 17).

    Vector basketBall = new Vector2D(20,-5);
    Vector tennisBall = new Vector2D(41,17);

You might ask the following questions:

#### What is the distance between** them

Use

    double distanceEuclidean = basketBall.distanceTo(tennisBall);

to get the regular Euclidean distance. Or try another Metric:

    double distanceManhattan = basketBall.distanceTo(tennisBall, VectorMetricProvider.MANHATTAN_METRIC);

#### What is the combined distance (length) thrown?

    double combinedDistance = basketBall.add(tennisBall).getMagnitude();

#### What is the angle between them?

    double angle = Math.toDegrees(basketBall.angleTo(tennisBall));

