### graph_algorithms (interface): represents the "regular" Graph Theory algorithms including:

 * clone()
 * init(String file_name);
 * save(String file_name);
 * isConnected();
 * double shortestPathDist(int src, int dest);
 * List<Node> shortestPath(int src, int dest);

### Graph_Algo: represents the set of graph-theory algorithms that implement the interface, including the following mathods:
    
    * init(graph g) - Initialize The Given Graph With The Set Of Algorithms.
    * init(String file_name) - Initialize Graph From Given File.
    * save(String file_name) - Save The Current Graph On A Given File.
    * isConnected() - This Function Help By The Function helperIsConnected and return Fales if there is At Least One Node  
    * helperIsConnected()
    * shortestPathDist()
    * helpShortest (node_data src, node_data dest)
    * 