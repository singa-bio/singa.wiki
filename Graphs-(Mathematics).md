In general a **Graph** is a data structure that contains objects in which some or all of the objects are in some way 
related to each other. The objects in this structure are called **node**s and the relationships between them are 
referred to as **edge**s. 

In SiNGA all nodes and edges in a graph are accessed through **identifier**s. Here a graph acts like a HashMap, 
where adding of an additional node object with an identifier that is already present in the graph results in the 
replacement of the previous node. Generally, the graph handles choosing the identifier for the next node. Edges are 
stored in the same way and connect nodes by referencing their identifiers. Additionally each node holds a reference 
to its neighbouring node. Further each node can be assigned a [[Vector|Vectors-(Mathematics)]] that represents its 
position.

Each graph is characterized by
 * **NodeType** - any object that extends **Node**.
 * **EdgeType** - any **Edge** that is able to reference between **NodeTypes**
 * **IdentifierType** - any object that can be used to identify a **Node**.
 * **VectorType** - The kind of vector that describes the position of a **Node** in the graph.

The **GenericGraph** class is an implementation of this concept where some content can be assigned to each node. 

    GenericGraph<String> genericGraph = new GenericGraph<>();
    genericGraph.addNode("N1");
    genericGraph.addNode("N2");
    genericGraph.addNode("N3");
    genericGraph.addEdgeBetween("N1", "N3");

The documentation details the available methods and usability.

## Implementations

### MoleculeGraph

**MoleculeGraph**s can be parsed from
[SMILES](https://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system) Strings using the 
**SmilesParser**.

    String smilesString = "[H]C(=O)[C@H](O)[C@@H](O)[C@H](O)[C@H](O)COS([O-])(=O)=O";
    MoleculeGraph moleculeGraph = SmilesParser.parse(smilesString);

This is the graph representation of the two-dimensional molecular structure of chemical species, allowing to apply 
graph algorithms.

### Structure

*Main Article [[Structure model|Structure-model-(Chemistry)]]*

A **Structure** represents chemical objects in a three dimensional space. Substructures are used to partition a 
structure into smaller branchSubstructures that can be connected with edges.

### AutomatonGraph

The **AutomatonGraph** is the underlying structure of **Cellular Graph Automata** as used for simulations in the 
**singa-simulation** package. Each node represents a container of chemical entities that are assigned a concentration.
The neighbourhood relation is used to define the interactions between the nodes during simulation.

## Algorithms

Extract all disconnected subgraphs.

    List<UndirectedGraph> disconnectedSubgraphs = DisconnectedSubgraphFinder.findDisconnectedSubgraphs(graph);

Extract neighbourhoods.

    UndirectedGraph neighborhood = NeighbourhoodExtractor.extractNeighborhood(undirectedGraph, referencenode, depth);
    
Find and track shortest paths.

    LinkedList<RegularNode> shortestPath = ShortestPathFinder.findBasedOnPredicate(sourceNode, targetNode -> targetNode.getIdentifier() == 1);
    
Create different types of graphs.

    Graphs graph = Graphs.buildRandomGraph(numberOfNodes, edgeProbability, boundingBox);
    
## Visualization

The **singa-javafx** package allows for visualization of any graph that implements the graph interface and whose 
nodes are represented with two-dimensional coordinates. The graph arrangement can be optimized using a force directed 
layout algorithm.

Setting the graph in the **GraphDisplayApplication** and launching the application opens a JavaFX application with 
the graph.

    GraphDisplayApplication.graph = Graphs.buildTreeGraph(3, new Rectangle(400, 400));
    Application.launch(GraphDisplayApplication.class);

[[images/graph_tree.png]]

Additionally **renderer**s can be used and defined to refine display of any graph.

    GraphDisplayApplication.graph = SmilesParser.parse("[H]C(=O)[C@H](O)[C@@H](O)[C@H](O)[C@H](O)COS([O-])(=O)=O");
    GraphDisplayApplication.renderer = new MoleculeGraphRenderer();
    Application.launch(GraphDisplayApplication.class);

[[images/graph_molecule.png]]

Using renderers you are also able so draw additional features on the same canvas.

        GraphDisplayApplication.graph = Graphs.buildRandomGraph(30, 0.03, new Rectangle(200, 200));
        GraphRenderer<RegularNode, UndirectedEdge, Integer, UndirectedGraph> renderer = new GraphRenderer<>();
        GraphDisplayApplication.renderer = renderer;

        renderer.setRenderBefore((currentGraph) -> {
            renderer.getGraphicsContext().setStroke(Color.DARKBLUE);
            List<Vector2D> vectors = currentGraph.getNodes().stream()
                .map(Node::getPosition)
                .collect(Collectors.toList());
            ConvexHull convexHull = ConvexHull.calculateHullFor(vectors);
            renderer.connectPoints(convexHull.getHull());
        });

        Application.launch(GraphDisplayApplication.class);

[[images/graph_hull.png]]