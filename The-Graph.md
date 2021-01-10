## Graph

The graph is directed weighted (positive weight) graph, it's mean that all the edges are direct and for every 
edge have weight.

For example:

![image](https://user-images.githubusercontent.com/61500507/101994684-d5080680-3ccc-11eb-83d4-8457d5b0299c.png)


The Graph class composed of of Node class and DiGraphInterface:

***
### Node

The node class contains six parameters:
1. key - represent the speical key
2. tag - use for algorithms
3. info - use for algorithms
4. pos - the speical loccation of the node
5. neighbor_objects - dictionary of all the neighbors 
6. neighbor_weight -  dictionary of all weights of the neighbors 
7. connect_to_him -  dictionary of all the neighbors that direct to him    

All the operation on the node need to do from the graph class. 
***
### The Graph

The graph composed of two fields:

1. nodes - keep all the nodes of the graph in hashmap.
2. edges - keep all the edges of the graph in hashmap 

In graph class have some important operations:


```
def v_size(self) -> int:
```

return the number of nodes in the graph.

```
def e_size(self) -> int:
```

return the number of edges.

```
def get_all_v(self) -> dict:
```

return all nodes of the graph.

```
def all_in_edges_of_node(self, id1: int) -> dict:
```

return all the nodes that diect on the current node.

```
def all_out_edges_of_node(self, id1: int) -> dict:
```
return all the nodes that strated from the current node.

```
def get_mc(self) -> int:
```

return the number of mode in the graph.

```
def add_edge(self, id1: int, id2: int, weight: float) -> bool:
```

The fuction allow you to connect between two node, you need to put positive weight to the edge and to determine direct for the edge, the function will create the edge automatically and update every node in their neighbor, the new edge will keep in hashmap <String,edge_data> , the String represent the src of the edge and her destination, it's look like that "src,dest" , and the edge that represent this src and destination.

```
def add_node(self, node_id: int, pos: tuple = None) -> bool:
```

The fuction allow yow to add nodes to the graph, every node with specific ID, they will keep in hashmap according to their key, the class will keep al the nodes in hashmap <Integer,Node>, the integer represent the ID of the key, and the Node that have this key. 

```
def remove_node(self, node_id: int) -> bool:
```

The function allow you to enter node and automatically the function remove all the edges the dependent on her, the function will update the hashmap of the edges and the nodes class, and the function at the end of the proccess will return the node that removed.

```
def remove_edge(self, node_id1: int, node_id2: int) -> bool:
```

remove specific edge and return true if it's succeed, either return false.

