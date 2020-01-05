## DGraph class:
There is a just one constructor a Default constructor
This class is designed to build a graph that is both directed and weighted, by adding nodes and edges. when each graph has the following properties:

Nodes count: Count the number of vertices in the graph.
 -getNode

Edges count: Count the number of edges in the graph.
 -getEdge

Node graph: The field contains a data structure called HashMap that stores all the vertices of the graph.

Edge graph:The field contains a data structure called HashMap and within HashMap another HashMap, to save all the edges in the graph.

main function:
* addNode:
 We add the Node to the graph, if this node already exists in the 
 graph we will replace him with the new node.
 we advance nodesCount and modeCount
* connect: 
 The function connects a new edge to the graph

* removeNode:
Deleting a node from the graph,
note that When the node is deleted, all the edge containing the node are also deleted.

* removeEdge

* findNextKey:
Proper use of the function will be done by immediate adding the node to the graph after it is created,
otherwise a situation where double use of the function without instant adding will return the same value to 2 different nodes that override each other which can cause the entire graph to be disrupted