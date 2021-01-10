## Graph Agorithms

For to use in the class you need to init the class with specific graph and after that you can operate all the akgorithms on the graph.
The class contain some algorithms:


```
def load_from_json(self, file_name: str) -> bool:
```

The function get the name of the file and create path to the file that must be in the project file, for to read the json we create desrializeble function that know how to read Json object and to load the class in this graph. The function will distinguish if the graph is null or not, it the graph is null the function won't update the file in the class.

```
def save_to_json(self, file_name: str) -> bool:
```

The function generate Json file from the graph that in the class, the function will export the .txt new file to the project file, the json will contain all the edges in array and after that all the nodes in array.

```
def shortest_path(self, id1: int, id2: int) -> (float, list):
```

The algoritm using at dijkstra algorithm, but we add him hashmap that keep all the parents of the cuurent node the hashmap composed of <Integer , Node>, the integer represent the best way to come from (e.g. the best node ID) to this current node and recursively until that he reach to the dest, it's add O(n) time to move on all the hashmap after that dikjstra move on.

The run Time of the algorithm is O(|E|+|V|log|V|).


```
def connected_component(self, id1: int) -> list:
```

use at connected_components function at move in iter on the list of list of all the scc and return the specify that contain the id1.

```
def connected_components(self) -> List[list]:
```

The algoritm using at dfs algorithm. for two check if the graph is connected he do twice dfs,  the fןrst time on original grpah and at the second time he operate the dfs on the invesre graph, after that he finish that he can know if have almost single scc, if have there he return true, else he returen false, the akgorithm not waste time to count all the scc becauste that the goal of the function is only to check if have there more than single scc.

The run Time of the algorithm is O(|E||V|).

```
def plot_graph(self) -> None:
```

use at matplotlib and plot the graph, with the nodes id and the arrows from nodes to nodes. 