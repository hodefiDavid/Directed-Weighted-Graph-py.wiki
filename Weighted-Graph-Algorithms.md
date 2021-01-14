##  This wiki explain the Directed (positive) Weighted Graph Theory Algorithms that we used in our project



#### def __init__ Initilaize the graph on which this set of algorithms operates on.
```
    def __init__(self, g: DiGraph = None):
    self.graph = g
```
        
#### def get_graph return: the directed graph on which the algorithm works on
```
   def get_graph(self) -> GraphInterface:    
        return self.graph
```

#### def load_from_json Loads a graph from a json file.

```
        def load_from_json(self, file_name: str) -> bool:
        param: file_name: The path to the json file.
        :return: True if the loading was successful, False o.w.
```

#### def save_to_json Saves the graph in JSON format to a file
```
       def save_to_json(self, file_name: str) -> bool:
        :param self: getting the self of this class
        :param file_name: The path to the out file
        :return: True if the save was successful, False o.w.
```

#### def shortest_path Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm, using the function set_tag_dist
```
      def shortest_path(self, id1: int, id2: int) -> (float, list):
        :param self: getting the self of this class
        :param id1: The start node id
        :param id2: The end node id
        :return: The distance of the path, the path as a list
```
Dijkstra's Algorithm
in our shortest_path we used one of the versions of Dijkstra's Algorithm 
so here some  information about the Algorithm 
-   Dijkstra's Algorithm basically starts at the node that you choose (the source node) and it analyzes the graph to find the shortest path between that node and all the other nodes in the graph.
-   The algorithm keeps track of the currently known shortest distance from each node to the source node and it updates these values if it finds a shorter path.
-   Once the algorithm has found the shortest path between the source node and another node, that node is marked as "visited" and added to the path.
-   The process continues until all the nodes in the graph have been added to the path. This way, we have a path that connects the source node to all other nodes following the shortest path possible to reach each node.
(for more explanation about Dijkstra's Algorithm check out the source that I  based on https://www.freecodecamp.org/news/dijkstras-shortest-path-algorithm-visual-introduction/)


#### def set_tag_dist set the distance from id to all the nodes that can be reached from id1 until we reach id2
```
   def set_tag_dist(self, id1, id2):
        :param self: getting the self of this class
        :param id1: the source id
        :param id2: the destination id
```

#### def transpose_graph 

        Transpose of a directed graph G is another directed graph
        on the same set of vertices with all of the edges reversed
        compared to the orientation of the corresponding edges in G.
        That is, if G contains an edge (u, v) then the converse/transpose/reverse
        of G contains an edge (v, u) and vice versa.
        for more information visit https://www.geeksforgeeks.org/transpose-graph/
```
def transpose_graph(self) -> DiGraph:
return:Transpose graph
```

#### def init_remark and def init_tags
        init_remark - Initialize all the remark's nodes in the graph to 0 (node.remark = 0).
        init_tags - Initialize all the tag's nodes in the graph to -1 (node.tag = -1).

#### def m_t and def m_t_init
        def m_t  - changing GraphAlgo.mark_tag to GraphAlgo.mark_tag+ 1
        we used the variable mark_tag to mark the tags every time with a different number (o(1) instead of o(n) to initialize the tags in the graph) 
``` 
def m_t(self) -> int:
return: GraphAlgo.mark_tag+ 1
```
 
```
def m_t_init(self) -> int:
return: GraphAlgo.mark_tag (0)
```

#### def list_equals
this function checks if all the objects in one list contains in the other list
```
    def list_equals(lst1, lst2):
        :param lst1: list 1
        :param lst2: list 2
        :return: True iff the list are equals
```

#### def plot_graph
        Plots the graph.
        If the nodes have a position, the nodes will be placed there.
        Otherwise, they will be placed in a random but elegant manner.
        the function used the class Gui 
```   
 def plot_graph(self) -> None:
   :param self: getting the self of this class
   :return: None
```


 #### def connected_component and def connected_components 
        connected_components Finds all the Strongly Connected Component(SCC) in the graph.
        connected_component Finds the Strongly Connected Component(SCC) that node id1 is a part of.
        To find the well-linked component that contains the vertex v, we need to construct a group of
        vertices accessible from vertex v lets call this group A. Then a new graph G-transpose** is built
        then we will find all the vertices accessible from vertex v in the graph G-transpose lets call this group B
        Group B ∩ A is a group of vertices that consist the well-linked component of Graph G containing the
        Vertex v. The complexity of an algorithm in the worst case is (| V | * | E |)  because each vertex passes
        On all sides of the graph.
        ** instead of creating a new graph G-transpose we use DFS to the IN_NODE vertices

we mark the nodes tags with the function dfs_mark 
        
        def dfs_mark(self, src_id, tag):
        using DFS we mark every node that can be reached from the src node
        we mark the nodes by changing their tag (node.tag) to the given tag
        :param self: getting the self of this class
        :return: The list all SCC

        using DFS we collect every node that marked by the function dfs_cc with the function dfs_collect
        we use reverse DFS that mean instead of going throw the OUT_NODE vertices we going throw IN_NODE vertices
        we treat the graph as a transpose graph
        :param src_id:
        :param tag:
        :param self: getting the self of this class
        :param id1: The node id
        :return: The list of nodes in the SCC

in the function connected_components after we find each SCC we delete the nodes that are in the SSC that we found (in order to minimize the next DFSs)
the nodes dosent erase from the graph itself only from the deep copy that we created by calling the function transpose_graph 



 
