**Vectors** are mathematical constructs that contain multiple values,referenced using their indices. 

A vector is a [[Ring|Concepts-(Mathematics)#ring]], [[MultiDimensional|Concepts-(Mathematics)#multidimensional]], [[Divisible|Concepts-(Mathematics)#divisible]], and [[Metrizable|Metrics]].

Each method returns a new Vector object and the original vector is not modified.

The primary implementation for Vectors is RegularVector. Additionally Scalar, Vector2D, and Vector3D handle general properties and operations of one, two and three dimensional vectors. Basically this is an regular vector with the constraint, that it can only contain a certain amount of values. Additionally it is able to perform operations that are solely defined for those special vectors.

The following operations are supported for all Vectors:

### `public Vector add(Vector summand)`

The addition is an algebraic operation that returns a new vector where each element of this vector is added to the corresponding element in the given vector.

 * **Parameters:** `summand` — Another vector of the same dimension.
 * **Returns:** The addition.
 * **Exceptions:** `IncompatibleDimensionsException` — if this vector has another dimension than the given vector.

### `public Vector additivelyInvert()`

Additively inverts (negates) the whole vector.

 * **Returns:** A new vector where each element is inverted.

### `public Vector multiply(Vector multiplicand)`

The element-wise multiplication is an algebraic operation that returns a new vector where each element of the calling vector is multiplied by the corresponding element of the called vector.

 * **Parameters:** `multiplicand` — Another vector of the same dimension.
 * **Returns:** The element-wise multiplication.
 * **Exceptions:** `IncompatibleDimensionsException` — if this vector has another dimension than the given vector.

### `public Vector divide(Vector divisor)`

The element-wise division is an algebraic operation that returns a new vector where each element of the calling vector is divided by the corresponding element of the called vector.

 * **Parameters:** `divisor` — Another vector of the same dimension.
 * **Returns:** The element-wise division.
 * **Exceptions:** `IncompatibleDimensionsException` — if this vector has another dimension than the given vector.

### `public double distanceTo(Vector another)`

This method calculates the Eucledian distance between this vector and the given vector.

The Euclidean distance is the "ordinary" (i.e. straight-line) distance between two vectors in Euclidean space.

 * **Parameters:** `another` — Another vector of the same dimension.
 * **Returns:** The Euclidean distance.
 * **Exceptions:** `IncompatibleDimensionsException` — if this vector has another dimension than the given vector.
 * **See also:** MinkowskiMetric

### `public double distanceTo(Vector vector, Metric<Vector> metric)`

This method calculates the distance between this vector and the given vector with the given metric.

 * **Parameters:**
   * `vector` — Another vector of the same dimension.
   * `metric` — The metric to calculate the distance with.
 * **Returns:** The distance.
 * **Exceptions:** `IncompatibleDimensionsException` — if this vector has another dimension than the given vector.
 * **See also:** VectorMetricProvider

### `public boolean equals(Object obj)`

Two vectors are equal if all of their coordinates are equal.

### `public String toString()`

Returns the string representation of this Vector. The string consists of the dimensionality and the actual coordinates of the vector.

### `public Vector add(Vector summand)`

The addition is an algebraic operation that returns a new vector where each element of this vector is added to the corresponding element in the given vector.

 * **Parameters:** `summand` — Another vector of the same dimension.
 * **Returns:** The addition.
 * **Exceptions:** `IncompatibleDimensionsException` — if this vector has another dimension than the given vector.

### `public Vector additivelyInvert()`

Additively inverts (negates) the whole vector.

 * **Returns:** A new vector where each element is inverted.

### `public Vector multiply(Vector multiplicand)`

The element-wise multiplication is an algebraic operation that returns a new vector where each element of the calling vector is multiplied by the corresponding element of the called vector.

 * **Parameters:** `multiplicand` — Another vector of the same dimension.
 * **Returns:** The element-wise multiplication.
 * **Exceptions:** `IncompatibleDimensionsException` — if this vector has another dimension than the given vector.

### `public Vector divide(Vector divisor)`

The element-wise division is an algebraic operation that returns a new vector where each element of the calling vector is divided by the corresponding element of the called vector.

 * **Parameters:** `divisor` — Another vector of the same dimension.
 * **Returns:** The element-wise division.
 * **Exceptions:** `IncompatibleDimensionsException` — if this vector has another dimension than the given vector.

### `public double distanceTo(Vector another)`

This method calculates the Eucledian distance between this vector and the given vector.

The Euclidean distance is the "ordinary" (i.e. straight-line) distance between two vectors in Euclidean space.

 * **Parameters:** `another` — Another vector of the same dimension.
 * **Returns:** The Euclidean distance.
 * **Exceptions:** `IncompatibleDimensionsException` — if this vector has another dimension than the given vector.
 * **See also:** MinkowskiMetric

### `public double distanceTo(Vector vector, Metric<Vector> metric)`

This method calculates the distance between this vector and the given vector with the given metric.

 * **Parameters:**
   * `vector` — Another vector of the same dimension.
   * `metric` — The metric to calculate the distance with.
 * **Returns:** The distance.
 * **Exceptions:** `IncompatibleDimensionsException` — if this vector has another dimension than the given vector.
 * **See also:** VectorMetricProvider

### `public String toString()`

Returns the string representation of this Vector. The string consists of the dimensionality and the actual coordinates of the vector.

### `public String getDimensionAsString()`

Returns the string representation of the dimension of this vector.

 * **Returns:** The string representation of the dimension of this vector.

### `public boolean hasSameDimensions(Vector vector)`

Determines whether this vector has the same dimension as the given vector.

 * **Parameters:** `vector` — Another vector.
 * **Returns:** {@code true} if, and only if this vector has the same dimension as the given vector.