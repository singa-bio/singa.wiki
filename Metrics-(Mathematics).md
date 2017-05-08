The **Metrics** part of the [[Mathematics|Mathematics-(Package)]] package handles functions that define 
distances between pairs of elements of the same kind.

The **Metric** interface defines a method that returns the distance between two elements. The implementation of this
method is used in convenience methods. The different implementations of Metrics are located in the implementations
package and ready to use Metrics are provided in the static `VectorMetricProvider` class.

The **Metrizable** interface is used to assign the ability to calculate the distance between two instances of the 
object. The `MetrizableType` defines the kind of attribute that is used to calculate the distance. For example Atoms are
compared using their coordinates in the form of [[Vectors|Vectors-(Mathematics)]].

Given a set of vectors:

    List<Vector3D> vectors = new ArrayList<>();
    vectors.add(new Vector3D(0.0, 0.0, 0.0));
    vectors.add(new Vector3D(1.0, 0.0, 0.0));
    vectors.add(new Vector3D(0.0, 1.0, 0.0));
    vectors.add(new Vector3D(0.0, 0.0, 1.0));

Their pairwise distance can be calculated using the Euclidean metric from `VectorMetricProvider`.

    SymmetricMatrix distances = EUCLIDEAN_METRIC.calculateDistancesPairwise(vectors);
    
Or find the the vector closest to a reference (and its distance):

    Vectro3D reference = new Vector3D(0.3, 0.1, 0.4);
    Map.Entry<Vector3D, Double> entry = MANHATTAN_METRIC.calculateClosestDistance(vectors, reference);
    
Using the Jaccard metric you can calculate the distance between two collections of Strings.

    Metric<Collection<String>> jaccard = new JaccardMetric<>();

    Set<String> first = new HashSet<>();
    first.add("Apple");
    first.add("Pear");
    first.add("Banana");

    Set<String> second = new HashSet<>();
    second.add("Pear");
    second.add("Cucumber");
    second.add("Tomato");

    double jaccardDistance = jaccard.calculateDistance(first, second);
    
