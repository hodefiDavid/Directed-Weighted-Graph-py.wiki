# DiGraph
This class represent a directed weighted graph, extend the abstract class GraphInterface.
DiGraph contains inner class NodeData that represent the vertices of the graph.
Every DiGraph has a dictionary calls nodes contains all the vertices in the graph.
The keys in this dictionary are the keys of the NodeData id's, that has a unique key to each node.

## Methods
1. `def v_size(self) -> int:` \
Returns the number of vertices in this graph. This size taken from length of the nodes directed.

2. `def e_size(self) -> int:` \
Returns the number of edges in this graph. This size taken from edge_size field.

3. `def get_all_v(self) -> dict:` \
Return nodes dictionary that contains all the nodes in the Graph, each node is represented using a pair (key, NodeData).

4. `def all_in_edges_of_node(self, id1: int) -> dict:` \
Return a dictionary of all the nodes connected to (into) node_id each node is represented using a pair (key, weight). This data is stores in dictionary in each NodeData.

5. `def all_out_edges_of_node(self, id1: int) -> dict:` \
Return a dictionary of all the nodes connected from node_id , each node is represented using a pair (key, weight). This data is stores in dictionary in each NodeData.

6. `def get_mc(self) -> int:` \
Returns the current version of this graph, on every change in the graph state - the MC should be increased.

7. `def add_edge(self, id1: int, id2: int, weight: float) -> bool:` \
Adds an edge to the graph. This connection is adds nodes[id1] into node_in dictionary in nodes[id2], and nodes[id2] into node_out dictionary in nodes[id1]. The value in these dictionaries is the wight of the edge.

8. `def add_node(self, node_id: int, pos: tuple = None) -> bool:` \
Adds a node to the graph. The node's id enter as key in nodes dictionary, and new NodeData as value. This method returns True if the node was added successfully, False o.w.

9. `def remove_node(self, node_id: int) -> bool:` \
Removes a node from the graph. Removes this node from nodes dictionary, and also removes all the edges connected into this node and from this node. This method returns True if the node was removed successfully, False o.w.

10. `def remove_edge(self, node_id1: int, node_id2: int) -> bool:` \
Removes an edge from the graph. Removes the appropriate values in dictionaries of node_id1 and node_id2. This method returns True if the edge was removed successfully, False o.w.

# NodeData
This inner class represent node in directed weighted graph: DiGraph.
### Fields in NodeData:
- id - Unique integer key
- tag - Value for temporal marking an node - for marking by algorithms.
- remark - Temporal data which can be used by algorithms.
- node_out - dictionary of all the nodes connected to this node. \
key: id, value: weight of the edge between this node to key node.
- node_in - dictionary of all the nodes connected from this node. \
key: id, value: weight of the edge between this node to key node.
- position - Tuple of (x, y) 2D position.