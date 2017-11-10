The **Simulation package** implements a strategy to model and simulate natural processes with spatial and temporal resolution. Based on the neighbourhood relations in [[graphs|Graphs-(Mathematics)]] graphs and complex interactions in [cellular automata](https://en.wikipedia.org/wiki/Cellular_automaton), the strategy uses [reccurence relations](https://en.wikipedia.org/wiki/Recurrence_relation) to simulate models of cellular scale. Natural phenomena such as [[diffusion|Diffusion-(Phenomenon)]], [[Chemical reactions|Reactions-(Phenomenon)]] and [[Membrane Transport|Membrane-Transport-(Phenomenon)]] are encapsulated into **modules** that apply updates to the system. This bottom-up approach aims to entangle mechanistic models of basic phenomena to produce emergent behaviour observable on a higher scale.

## Introduction to Cellular Graph Automata
The basis of Cellular Graph Automata (CGA) are classical cellular automata (CA). In CA the simulation space is subdivided into cells, by a static [regular tiling](https://en.wikipedia.org/wiki/Euclidean_tilings_by_convex_regular_polygons#Regular_Tilings) and each of the cells is assigned a state. Depending on the definition of the neighbourhood, a transition function is applied in each time step. Depending on the states of the adjacent cells, the new state of a cell devised.

[[images/ca_state_transition.png]]

The first step to get from cellular automata to graph automata is to replace the tiling based neighbourhood relation with a graph based one.

[[images/ca_to_graph_neighbourhood.png]]

Now the neighbourhood is defined by the edges between nodes and the tiling can be delineated by [Voronoi](https://en.wikipedia.org/wiki/Voronoi_diagram) cells. This definition allows for a flexible definition of neighbourhood. Further the voronoi cells can be used to calculate the area of simulation space each node is responsible for.

The next addition to CA, in order to arrive at CGA is to add a set of continuous values to each node, that represent the concentration of chemical entities in the voronoi region of the node. 

## Time step and parameter scaling

TODO

## Modeling

TODO

## Simulation 

TODO