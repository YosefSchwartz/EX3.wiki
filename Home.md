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
we have made compares on the running time of the algorithms in our project:  





