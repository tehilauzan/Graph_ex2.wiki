# gui package 
this package contains one class that represent the GUI of this project.

## Graph_GUI:
### variable of the class:
graph currGraph - tha graph hat we been working on.
int mcUpdate

### constructors:
* Graph_GUI() - Default Constructor.
* Graph_GUI(DGraph gra)
* Graph_GUI(graph gra)

### functions:
* run() 
* init(graph g) - init the window of the class, contains manu bar with items (one to file - save/load and one to algo)
* paint(Graphics graph) - paint the given graph with JFrame.
* actionPerformed (ActionEvent event) - this functions has case to each event that will be, each case send to another functions.
* isConnected() - pop up a window with message that write if the graph connected or not.
* tsp() - pop up window that get the input from the user (how mach node and witch nodes) and return the way you need to deo to visit all the given node.
* shortestPathDist - pop up a window that get the input from user (the src and dest of node) and return the long of the shortest path from the src node to the dist node.
* shortestPath - pop up a window that get the input from user (the src and dest of node) and return graph with the shortest path from the src node to the dist node.
* printPath- print the path of the shortest way.
* loadGraph - load graph from file.
* saveGraph - save graph form file.
