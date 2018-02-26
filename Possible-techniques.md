Preprocessing:
- Edges can be deleted if there is a cycle where the sum over the remaining edge-weights < edge-weight of current edge.
- Any degree-1 node which is not a terminal will never be picked, hence can be removed from the graph.
- Any edge connected to a degree-1 terminal will always be picked.

Techniques:
- Bridges can be used to split trees. It is possible to create trees starting from the vertices where the bridge edge is connected to, given we know that each side of the bridge contains at least one terminal node.
