## Node class:

There are two constructor:
* A constructor that accepts parameters,the parameters are key and point.
* Copy constructor of a node

This class represents the vertices, when each vertex has the following properties:
* Key:
An integer representing the "ID" of the vertex. The key must be unique, meaning there must be no more vertex in the graph with the same key.
Note that once the vertex is created, the key field cannot be reset.

  -There is a method getKey.

* Point:
Represents the position on the axes -X, Y, Z.
We are working on a two-dimensional graph and it is therefore best to determine 

  Z = 0 in advance

  -There is a method getLocation

  -There is a method setLocation

* Weight:
An actual number representing the cost of the shortest way to reach to the node, This parameter is designed for programmers to help us with the algorithms.

  -There is a method getWeight

  -There is a method setWeight
 
* Tag:
An integer to indicate that something happened or did not happen
usually on this program, with this parameter, we checked whether or not we "visited" with a vertex.
This parameter is designed for programmers to help us with the algorithms.

  -There is a method getTag

  -There is a method setTag


* Info: 
A string that can indicate more information about the vertex.
Usually in our program we used this field to keep from which vertex the shortest way to get to that vertex.
This parameter is designed for programmers to help us with the algorithms.

  -There is a method getInfo

  -There is a method setInfo

  Another method that a node has is toString, which prints string that have all the data of the node.

  For example:
  key: 3,point: 1.0,2.0,0.0,weight: 0.0,info: ,tag: 0