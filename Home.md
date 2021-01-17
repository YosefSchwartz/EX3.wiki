This project based on our last projects on graphs, we have created directed weighted graph by two abstract class "GraphInterface" and "GraphAlgoInterface" and implements main algorithms.
Furthermore, we implemented functions to load and save graphs in JSON format. 

  
### node:  
The node class contains a unique key, position, weight, and tag.  
You can create a new node by inserting the key and position, the position can be None, but if the key has been created before, the new node will not be created!  
The position helps us to plot the graph on screen later, and weight is for calculating the shortest path between two nodes (by weights).  
In the tag variable we use for some algorithms, it helps us to mark the node like "visited" or not.  
  
### DiGraph:  
The DiGraph class build by GraphInterface abstract class.  
Each graph contains two dictionaries and three variables.  
**'graph' dictionary** - represent all nodes in graph.  
Every pair contain the unique key for key and the node object for value.  
**'edges' dictionary** - represent all edges in graph divide to "in-edge" and "out-edge" for each node.  
each edge (no matter in or out) represented by pair (key, weight).  
  
> NOTE: If this is an "in-edge", the key of the inner dictionary will be the source, else, if this is an "out-edge" the key will be the destination.  
Every element contains a key of the node, and a list of 2 dictionaries, that the first element in the list is a dictionary that contains all "in-edge", and the second for the "out-edge".  

**nodeSize** - represnet the size of nodes in this graph.  
**edgeSize** - represent the size of edges in this graph.  
**MC** - represent the total acts number that performed on this graph, acts: add or remove node or edge. 

### GraphAlgo  
This class create to run algorithms on graph, its contain DiGraph and performs on this graph the functions below:  
1. **get_graph** - Return ocject that implemented by GraphInterface.
2. **load_from_json** - Get string of path to text file that contains a graph in JSON format, and init the DiGraph of this class to the graph that extracts from the text.  
Return true if succses, false else.  
3. **save_to_json** - Take the graph and insert all main data to text file, return true if succses and false either.  
4. **resetTagTo0** - Reset all tags of each node in the graph to zero.  
5. **Dijkstra** - Dijkstra's algorithms, link in readme.md.  
Use by shortest_path function.  
6. **shortest_path** - Get two keys and return pair of number and list, the number is the total weight of lowest path (by weight) and the list between two nodes (included the source node and destination node.  
If one of the nodes not in the graph or there is an invalid path, will return (infinity, [(Empty list)]).  
These algorithms use Dijkstra's algorithm.  
7. **connected_component** - Get the id of the node and Return the Strongly connected component that this node included. 
This algorithm uses an iterative DFS algorithm.  
You can read more about Strongly Connected Components here: https://en.wikipedia.org/wiki/Strongly_connected_component  
8. **DFS** - Get source node and return a list of all the nodes that reachable from this node by order of end times.
9. **DFS_Opp** - Very similar to DFS function, just pass on the graph in opposite view, all in-edge becomes out-edge, and vice versa.  
10. **connected_components** - return list of lists, each inner list represent Strongly Connected Component (SCC).  
11. **plot_graph** - Void function, plot the graph on the screen.  
Use matplotlib.pyplot library. 
Draw the graph on the screen, use the position to locate the nodes, if none the function chooses a random location.

## python VS java VS NetworkX: 
we have made compares of the running time of the algorithms in our project:  
(The comparison was made on a computer Lenovo Yoga - intel Core i5, 8GB RAM).


### Shortest_path  

|     Graph       |    java     |   Python   |   NetworkX   |
|     :---:       |    :---:    |    :---:   |     :---:    |
|G_10_80_1	  |   0.001	|0.0002	     |5.20E-05|
|G_100_800	  |   0.008	|0.001	     |0.0003|
|G_1000_8000_1	  |   0.036	|0.026	     |0.005|
|G_10000_80000_1  |	0.161	|0.37  	     |0.1|
|G_20000_160000_1 |	0.233	|0.78	     |0.17|
|G_30000_240000_1 |	0.249	|1.42	     |0.46|

<img src="https://user-images.githubusercontent.com/74586829/104567689-bdb79280-5657-11eb-9498-c58f5dfb7f14.png" width="700" height="300">  




### connected_components

|     Graph       |    java     |   Python   |   NetworkX   |
|     :---:       |    :---:    |    :---:   |     :---:    |
|G_10_80_1	  |   0.002	|0.0001	     |  5.19e-06|
|G_100_800	  |   0.009	|0.001	     |4.40e-06 |
|G_1000_8000_1	  |   0.081	|0.017	     |8.10e-06 |
|G_10000_80000_1  |	0.0782	|0.2  	     |1.22e-05 |
|G_20000_160000_1 |	1.83	|0.58	     |1.01e-05 |
|G_30000_240000_1 |	5.817	|0.87	     |1.03e-05 |

<img src="https://user-images.githubusercontent.com/74586829/104567754-d9229d80-5657-11eb-9a3a-946112b405f4.png" width="700" height="300">  




### connected_component

|     Graph       |    java     |   Python   |
|     :---:       |    :---:    |    :---:   |
|G_10_80_1	  |   0.007	| 0.0001     |
|G_100_800	  |   0.005	|0.001	     |
|G_1000_8000_1	  |   0.057	|0.014	     |
|G_10000_80000_1  |	0.711	|0.23  	     |
|G_20000_160000_1 |	2.322	|0.63	     |
|G_30000_240000_1 |	8.053	|0.84	     |


<img src="https://user-images.githubusercontent.com/74586829/104567877-fce5e380-5657-11eb-94cd-a5b5cdecbbec.png" width="700" height="300">  


