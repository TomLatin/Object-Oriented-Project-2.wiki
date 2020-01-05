## Edge class:
This class represents the edges, when each edge has the following properties:

* Src:
An integer that represents the source vertex key

* Dest:
An integer representing the key of the destination vertex

* Weight:
Actual number representing the cost of moving from one vertex of the edge to the other vertex of the edge.
The only way to reset the weight is by an connect function in class DGraph, where if the edge we received is already exists we delete it and instead determine the new edge -the edge we received, so it is the only way to update the edge's weight because there is no set in the weight field
Note that the weight of the edges can only be greater than 0

* Tag:
An integer to indicate that something happened or did not happen.
usually on this program, with this parameter, we checked whether or not we "visited" with a edge.
This parameter is designed for programmers to help us with the algorithms.

* Info: 
A string that can indicate more information about the edge.
This parameter is designed for programmers to help us with the algorithms.

####  DGraph class:
This class is designed to build a graph  that is both directed and weighted, by adding nodes and edges.
 when each graph has the following properties:
 
 * Nodes count: Count the number of vertices in the graph.
 
 * Edges count: Count the number of edges in the graph.
 
 * Node graph: The field contains a data structure called HashMap that stores all the vertices of the graph.
 
 * Edge graph:The field contains a data structure called HashMap and within HashMap another HashMap, to save all the edges in the graph.