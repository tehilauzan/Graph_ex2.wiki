# Data Structure package
this package contains six class that represent the Data Structure of the Directed Graph. 

## DGraph: 
represents the implement of graph class, including function on node and edge. we choose Hash Table to be the
Data Structure of the Directed Graph.
### variable of the class:
 * Hashtable<Integer,node_data> node - key represent the key of the node and value represent all the Features Of The Node).
 * Hashtable<Integer , Hashtable <Integer,edge_data>> edge - the key represent the source of the node and the value is Hash Table too in this Hase The key will be the Destination of the Node And the Value will be all the Features Of The edge.
 * int mc - represent all the change that been in the Graph.
 * int edgeSize; - represent the edge size.
### constructors:
 * DGraph() - Default Constructor.
 * DGraph(graph graph) 
### Functions:
 * getNode(int key) - return node_data by Given Key.
 * getEdge(int src, int dest) - return edge_data by Given source and Destination node.
 * addNode(node_data n) - add the given node to the hash table node.
 * connect(int src, int dest, double w) - connect edge by source and Destination node and set the weight of the edge.
 * getV() - return collections of all the nodes.
 * getE(int node_id) - return collections of all the edge that there source node is the given node.
 * removeNode(int key) - remove Node from the hash table.
 * removeEdge(int src, int dest)- remove Edge from the hash table.
 * nodeSize() - return the number of the node.
 * functions that return the class's varieble - edgeSize(), getMC(), getNodeHash(), getEdgeHash().
 * functions that set the class's varieble - setEdgeHash, setHashnodes, setEdgeSize.

## graph (interface) - This interface represents a directional weighted graph.
 * getNode(int key)
 * getEdge(int src, int dest)
 * addNode(node_data n)
 * connect(int src, int dest, double w)
 * getV()
 * getE(int node_id)
 * removeNode(int key)
 * removeEdge(int src, int dest)
 * nodeSize()
 * edgeSize()
 * getMC()

## edgeData - that implement the interface edge_data.

### variable of the class:
 * int src - represent the source node of the edge.
 * int dest - represent the Destination node of the edge.
 * double weight - represent the weight of the edge.
 * String info
 * int tag

### constructors:
 * edgeData () - Default Constructor.
 * edgeData (int src,int dest,double weight) 
 * edgeData(nodeData src, nodeData dest, double weight, int tag)
 * edgeData (edgeData edgeT)

### Functions:
 * Functions that get the class's variables - getSrc, getDest, getWeight, getInfo , getTag
 * Functions that set the class's Variables - setInfo, setTag, setWeight

## edge_data (interface) - This interface represents the set of operations applicable on a directional edge(src,dest) in a (directional) weighted graph.
 * getSrc()
 * getDest()
 * getWeight()
 * getInfo()
 * setInfo(String s)
 * getTag()
 * setTag(int t)

## nodeData - that implement the interface node_data.

### variable of the class:
 * int key - represent the id of the node.
 * Point3D location - represent the location of the node (x,y,z).
 * double weight - represent the weight of the node.
 * String info
 * int tag

### constructors:
 * nodeData () - Default Constructor.
 * nodeData (int key,double weight,int tag,Point3D p,String info)
 * nodeData(int key,double weight,Point3D p,int tag)
 * nodeData(nodeData node)

### Functions:
 * Functions that get the class's variables - getKey, getLocation, getWeight, getInfo , getTag
 * Functions that set the class's Variables - setLocation, setTag, setWeight, setInfo

## node_data (interface) - This interface represents the set of operations applicable on a node (vertex) in a (directional) weighted graph.
 * getKey()
 * getLocation()
 * setLocation(Point3D p)
 * getWeight()
 * setWeight(double w)
 * getInfo()
 * setInfo(String s)
 * getTag()
 * setTag(int t)