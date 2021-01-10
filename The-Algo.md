## Graph Agorithms

For to use in the class you need to init the class with specific graph and after that you can operate all the akgorithms on the graph.
The class contain some algorithms:

```
copy
```

the function do deep copy for graph, the new graph will be in other place in the memory of the computer, but the ID and all the rest parameters of the parameters of the node will stay same as the original graph.

The function first move on all the nodes of the graph and create same new node with same parameters, after that the function move on all the edges and do connect on all the edges, and it's automatically update at the new nodes.

The run Time of the function is O(|V|+|E|).

```
Shortest path Distance
```

The algoritm using at dijkstra algorithm. the algorithm using at priority queue to keep all the places that the algorithm visit them and after that finish to move on all the neighbors he poll the next with minimum weight. After that the algorithm move on all the graph (e.g. on all the edges and on all the vertices),the algorithm return the minimum distance to reach the destination. 

The run Time of the algorithm is O(|E|+|V|log|V|).

```
Shortest path
```

The algoritm using at dijkstra algorithm, but we add him hashmap that keep all the parents of the cuurent node the hashmap composed of <Integer , Node>, the integer represent the best way to come from (e.g. the best node ID) to this current node and recursively until that he reach to the dest, it's add O(n) time to move on all the hashmap after that dikjstra move on.

The run Time of the algorithm is O(|V|+|E|).

```
Connected
```

The algoritm using at dfs algorithm. for two check if the graph is connected he do twice dfs,  the forst time on original grpah and at the second time he operate the dfs on the invesre graph, after that he finish that he can know if have almost single scc, if have there he return true, else he returen false, the akgorithm not waste time to count all the scc becauste that the goal of the function is only to check if have there more than single scc.


```
Save
```



```
def get_graph(self) -> GraphInterface:
```

```
def load_from_json(self, file_name: str) -> bool:
```

The function get the name of the file and create path to the file that must be in the project file, for to read the json we create desrializeble function that know how to read Json object and to load the class in this graph. The function will distinguish if the graph is null or not, it the graph is null the function won't update the file in the class.

```
def save_to_json(self, file_name: str) -> bool:
```

```
def shortest_path(self, id1: int, id2: int) -> (float, list):
```

```
def connected_component(self, id1: int) -> list:
```

```
def connected_components(self) -> List[list]:
```

```
def plot_graph(self) -> None:
```