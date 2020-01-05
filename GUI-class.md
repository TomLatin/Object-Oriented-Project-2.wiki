### GUI
The GUI class is designed to represent a graph in a graphical interface and uses the DGRAPH and GRAPH_ALGO classes.

You can initialize an empty GUI or rake by various builders

Running the GUI will open a window that represents the graph and at the close of the window the program will close.

_**The Graph structure -**_

the nodes are represented by a red circle and the key of the yellow node in the center,

The edges are represented by a black line that exits from the source node to the destination node 

and its direction is represented by a pink dot that is close to the destination node, and next to it appears the weight of the edge (the weight is represented in integer and rounded down).

<img width="384" alt="simpleGraph" src="https://user-images.githubusercontent.com/57872024/71786394-a17c2100-3013-11ea-820b-3f672a0435f9.png">

The default window size is 512X512 and the minimum SCALE is set to (-100,100).

when a node position outside this range, the range automatically increases and becomes zoom-out and moves away from the graph to see all nodes in the window (it is recommended not to exceed 300X300 range).

<img width="384" alt="scale" src="https://user-images.githubusercontent.com/57872024/71786393-a17c2100-3013-11ea-81fa-dccbcde49a92.png">

At the top of the page is the __**MENUBAR**__ through which all actions are performed.

It is divided into 4 tabs: FILE, EDIT, ALGO, INFO.

<img width="384" alt="menubar" src="https://user-images.githubusercontent.com/57872024/71786406-a3de7b00-3013-11ea-9c27-836eb2f07df8.png">

The **_FILE_** tab is built from 3 options: NEW, SAVE, LOAD.

**NEW** - Initializes an empty graph to a new window

**SAVE** - Saves the current graph

**LOAD** - Uploads an existing graph to the window

<img width="158" alt="file" src="https://user-images.githubusercontent.com/57872024/71786403-a345e480-3013-11ea-94f6-94bccf97f6e5.png">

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

<img width="324" alt="node" src="https://user-images.githubusercontent.com/57872024/71786408-a3de7b00-3013-11ea-9fca-2d0148fd9e26.png">

<img width="338" alt="edge" src="https://user-images.githubusercontent.com/57872024/71786402-a345e480-3013-11ea-8b72-d056164a424a.png">

<img width="166" alt="stop" src="https://user-images.githubusercontent.com/57872024/71786397-a214b780-3013-11ea-8992-da2d7079875b.png">

The _**ALGO**_ tab - consists of 3 algorithms: isconnected, shortest path , TSP.

<img width="225" alt="algo" src="https://user-images.githubusercontent.com/57872024/71786400-a2ad4e00-3013-11ea-8834-c3e414855afa.png">

**ISCONNECTED-** Returns an answer window on whether the graph is related or not.

<img width="385" alt="isconnected" src="https://user-images.githubusercontent.com/57872024/71786405-a3de7b00-3013-11ea-86e6-5e7a0f7aa8f7.png">

<img width="387" alt="notconnect" src="https://user-images.githubusercontent.com/57872024/71786392-a17c2100-3013-11ea-8f2e-80745f23f1eb.png">

**SHORTEST PATH​​-** Getting 2 nodes, by entering a window or by clicking a mouse and selecting.

calculates the shortest path between them,

There are 2 elements:

_Finding the distance -_ The minimum distance will appear in the answer window.

<img width="384" alt="spd" src="https://user-images.githubusercontent.com/57872024/71786395-a17c2100-3013-11ea-8424-b9f4e5969bb0.png">

_Finding a list of the short route -_ The nodes where you go will appear in the window and in the graph window the path will be highlighted in green.

<img width="386" alt="spl" src="https://user-images.githubusercontent.com/57872024/71786396-a214b780-3013-11ea-9add-e83cd3522f9b.png">

**TSP -** Selecting a list of nodes by clicking until the STOP button in the corner is pressed,

if there are 2 nodes that cannot be reached from one to the other - the list is not in a strong bind and a window opens which says that the graph does not tie strongly.

Otherwise we will consider the shortest path that everyone is in, we will mark this path in green and return a window describing the route in a list of nodes

<img width="383" alt="tsp1" src="https://user-images.githubusercontent.com/57872024/71786398-a214b780-3013-11ea-9cc3-13bc106af1cf.png">
<img width="956" alt="tsp2" src="https://user-images.githubusercontent.com/57872024/71786399-a2ad4e00-3013-11ea-8179-686a49d2d5f8.png">

The **_INFO_** tab is built from 2 options: **WIKI, DEVELOPERS**

<img width="105" alt="info" src="https://user-images.githubusercontent.com/57872024/71786404-a345e480-3013-11ea-8703-031c7819ed11.png">

**WIKI** - Link to the WIKI project
**DEVELOPERS** - Opens a window with the developer names.


<img width="202" alt="dev" src="https://user-images.githubusercontent.com/57872024/71786401-a345e480-3013-11ea-9aff-cfa896b19c49.png">
