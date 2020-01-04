Welcome to the Graph_ex2 wiki!

# overview on our project:
this project represent data structure for directed graph. including data structure how fit to graphs, numbers of algorithms on graphs and also provides GUI to user to see the graphs.
@ outers DZand And tehilsuzan

the project divide to five package:

## 1. algorithms package:
   contains some algorithms on graph like: the shortest way from one node to another, check if graph is connected.
   to extend about the function in algorithms package, enter to algorithms page.
### graph_algorithms (interface): represents the "regular" Graph Theory algorithms including:

 * clone()
 * init(String file_name);
 * save(String file_name);
 * isConnected();
 * double shortestPathDist(int src, int dest);
 * List<Node> shortestPath(int src, int dest);

### Graph_Algo: represents the set of graph-theory algorithms that implement the interface, including the following mathods:
    
    * init(graph g)
    * init(String file_name)
    * save(String file_name)
    * isConnected()
    * helperIsConnected()
    * shortestPathDist()
    * helpShortest (node_data src, node_data dest)
    * 
     

## 2. dataStructure contains:
  ### DGraph:
  ### edge_data:
  ### edgeData:
  ### node_data:
  ### nodeData:
  ### graph:
## 3. gui contains:
  ### Graph_GUI:
## 4.utils.

