## Edge class:
There are two constructor:

* A constructor that accepts parameters,the parameters are key source and key destination and weight.
* Copy constructor of a edge

This class represents the edges, when each edge has the following properties:

* Src:
An integer that represents the source vertex key

 -There is a method getSrc.

* Dest:
An integer representing the key of the destination vertex

 -There is a method getDest.

* Weight:
Actual number representing the cost of moving from one vertex of the edge to the other vertex of the edge.
The only way to reset the weight is by an connect function in class DGraph, where if the edge we received is already exists we delete it and instead determine the new edge -the edge we received, so it is the only way to update the edge's weight because there is no set in the weight field
Note that the weight of the edges can only be greater than 0

 -There is a method getWeight

* Tag:
An integer to indicate that something happened or did not happen.
usually on this program, with this parameter, we checked whether or not we "visited" with a edge.
This parameter is designed for programmers to help us with the algorithms.

 -There is a method getTag

 -There is a method setTag

* Info: 
A string that can indicate more information about the edge.
This parameter is designed for programmers to help us with the algorithms.

 -There is a method getInfo

 -There is a method setInfo


Another method that a edge has is toString, which prints string that have all the data of the edge .

src: 4,dest: 2,weight: 1.0,info: ,tag: 0