# algorithms package
## graph_algorithms (interface): represents the "regular" Graph Theory algorithms including:

 * clone()
 * init(String file_name)
 * save(String file_name)
 * isConnected()
 * double shortestPathDist(int src, int dest)
 * List<Node> shortestPath(int src, int dest)

## Graph_Algo: represents the set of graph-theory algorithms that implement the interface.
### variable of the class:
 * DGraph graph
### constructors:
 * Graph_Algo() - default constructor witch coll to the default constructor of DGraph.
 * Graph_Algo(DGraph x) - init the graph to be the given DGraph (x).
 * Graph_Algo(graph _graph) - init the graph to be the given graph (x).
### Functions:
 * init(graph g) - Initialize The Given Graph With The Set Of Algorithms.
 * init(String file_name) - Initialize Graph From Given File.
 * save(String file_name) - Save The Current Graph On A Given File.
 * isConnected() - This Function check if there is a valid path from EVREY node to each other node. This Function aided By The Function helperIsConnected and return False if there is At Least One Node with tag = 0 (Mean there is a node that we cant get to him) 
 * helperIsConnected() 
 * shortestPathDist()
 * helpShortest (node_data src, node_data dest)
 * shortestPath(int src, int dest) 
 * reverse(ArrayList<node_data> array)
 * TSP(List<Integer> targets) 
 * graph copy() 
 * chackIfTargetsExist(List<Integer> targets) 
 * vertexToInfinity() 
 * setTags()
 * getGraph()
 * 