### GUI
The GUI class is designed to represent a graph in a graphical interface and uses the DGRAPH and GRAPH_ALGO classes.

You can initialize an empty GUI or rake by various builders

Running the GUI will open a window that represents the graph and at the close of the window the program will close.

_**The Graph structure -**_

the nodes are represented by a red circle and the key of the yellow node in the center,

The edges are represented by a black line that exits from the source node to the destination node 

and its direction is represented by a pink dot that is close to the destination node, and next to it appears the weight of the edge (the weight is represented in integer and rounded down).

The default window size is 512X512 and the minimum SCALE is set to (-100,100).

when a node position outside this range, the range automatically increases and becomes zoom-out and moves away from the graph to see all nodes in the window (it is recommended not to exceed 300X300 range).

At the top of the page is the __**MENUBAR**__ through which all actions are performed.

It is divided into 4 tabs: FILE, EDIT, ALGO, INFO.

The **_FILE_** tab is built from 3 options: NEW, SAVE, LOAD.

**NEW** - Initializes an empty graph to a new window

**SAVE** - Saves the current graph

**LOAD** - Uploads an existing graph to the window

The _**EDIT**_ tab is made up of 2 elements: NODE, EDGE.

When each has an option to add and delete.

Any insertion or deletion can be done through a data entry **window -**

For _NODE_ enter location (x, y) for insertion and key for deletion 

and for _EDGE-_ source and destination entry and addition weight (must be positive)

Or with **mouse** clicks -

For _NODE_ Add vertices until you press the STOP button in the corner

and identify NODE for deletion by clicking it (single deletion).

And for the _EDGE_, add edge by marking source and destination and tapping the weight in the window 

(there is an option to add edges with weight by real distance) until you press the STOP button in the corner,

 and delete by marking source and target (single deletion).


The _**ALGO**_ tab - consists of 3 algorithms: isconnected, shortest path , TSP.

**ISCONNECTED-** Returns an answer window on whether the graph is related or not.

**SHORTEST PATH​​-** Getting 2 nodes, by entering a window or by clicking a mouse and selecting.

calculates the shortest path between them,

There are 2 elements:

_Finding the distance -_ The minimum distance will appear in the answer window.

_Finding a list of the short route -_ The nodes where you go will appear in the window and in the graph window the path will be highlighted in green.

**TSP -** Selecting a list of nodes by clicking until the STOP button in the corner is pressed,

if there are 2 nodes that cannot be reached from one to the other - the list is not in a strong bind and a window opens which says that the graph does not tie strongly.

Otherwise we will consider the shortest path that everyone is in, we will mark this path in green and return a window describing the route in a list of nodes

The **_INFO_** tab is built from 2 options: **WIKI, DEVELOPERS**
**WIKI** - Link to the WIKI project
**DEVELOPERS** - Opens a window with the developer names.