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

The function generate Json file from the graph that in the class, the function will export the .txt new file to the project file, the json will contain all the edges in array and after that all the nodes in array.

![image](https://user-images.githubusercontent.com/61500507/102007855-1c29e200-3d35-11eb-8bfe-c62a02b4a6d5.png)


```
load
```

The function get the name of the file and create path to the file that must be in the project file, for to read the json we create desrializeble function that know how to read Json object and to load the class in this graph. The function will distinguish if the graph is null or not, it the graph is null the function won't update the file in the class.