## NetworkX

### Nodes

+ Nodes can be any **hashable** object.

  >  a text string, an image, an XML object, another Graph, a customized node object, etc

+ Add one or a list of nodes.

+ Add iterable container nodes of nodes.

+ Add nodes with attributes, which should yield 2-tuples.

  > (node, node_attribute_dict)

+ Add nodes from an existing graph.

+ Add existing graph `H` to another graph `G` as its node, hence graph in graph.

+ Graphs of graphs, graphs of files, graphs of functions and much more.

+ :no_entry: Node object cannot be changed if the hash depends on its contents.

### Edge

+ Add one or a list of edges.

+ Add iterable container of edge-tuples, yielding 2-tuples or 3-tuples with an additional attributes dictionary.

  > (2, 3)
  >
  > (2, 3, {'weight': 3.1415})

+ No complaints when,

  + Adding an existing node/edge
  + Adding an edge, nodes of which is nonexistent

+ A read view on the whole graph: degrees, edges, adjacencies, degree.

+ Specify to report edges and degree of a subset of all nodes.

+ Remove nodes and edges.

+ Create a new graph (might be a different type of graph) using the connections from an existing graph.

  > eg. creating a directed graph using the connections from an undirected graph

### What to use as nodes and edges

+ Nodes and edges are **NOT** specified as NetworkX objects, so users can freely use meaningful items as nodes and edges.

+ While adding a new edge, an additional object `x` can be attached, which can be meaningful in practice.

  > G.add_edge(n1, n2, object=x)

+ Optional function: converting node labels to integers, hence adding id for nodes, to avoid chaos.

### Accessing edges and neighbors

+ Access to node and edges.

+ Access to attributes of an edge.

+ Fast examination of all pairs.

+ Access to all edges is achieved with the edges property.

  ```python
  for (u, v, wt) in FG.edges.data('weight'):
  	if wt < 0.5: print('(%d, %d, %.3f)' % (u, v, wt))
  ```



### Adding attributes to graphs, nodes, and edges

#### Graph attributes

+ Assign graph attributes when creating a new graph.
+ Change existing attributes

#### Node attributes

+ Add and change node attributes

#### Edge attributes

+ Add and change node attributes



### Directed graphs

+ Additional properties of `DiGraph` :
  + out edges
  + in degree
  + predecessors
  + successors

### Multigraphs

+ Class `MultiGraph` and `MultiDiGraph`.

+ :no_entry: Many algorithms are **NOT** well defined on such graphs, for more details: 

  https://networkx.github.io/documentation/latest/reference/classes/multigraph.html

  https://networkx.github.io/documentation/latest/reference/classes/multidigraph.html

### Graph generators and graph operations

Other methods to construct graphs:

1. Applying classic graph operations
   + subgraph
   + graph union
   + graph union assuming all nodes are different
   + Cartesian product graph
   + combine graphs identifying nodes common to both
   + graph complement
   + an empty copy of the same graph class
   + an undirected representation of `G`
   + a directed representation of `G`
   
2. Using a call to one of the classic small graphs
   + petersen_graph
   + tutte_graph
   + sedgewick_maze_graph
   + tetrahedral_graph
   
3. Using a (constructive) generator for a classic graph

   ```python
   K_5 = nx.complete_graph(5)
   K_3_5 = nx.complete_bipartite_graph(3, 5)
   barbell = nx.barbell_graph(10, 10)
   lollipop = nx.lollipop_graph(10, 20)
   ```

4. Using a stochastic graph generator

   ```python
   er = nx.erdos_renyi_graph(100, 0.15)
   ws = nx.watts_strogatz_graph(30, 3, 0.1)
   ba = nx.barabasi_albert_graph(100, 5)
   red = nx.random_lobster(100, 0.9, 0.9)
   ```

5. Reading a graph stored in a file using common graph formats, such as edge lists, adjacency lists, GML, GraphML, pickle, LEDA and others

   ```python
   nx.write_gml(red, "path.to.file")
   mygraph = nx.read_gml("path.to.file")
   ```

+ Details on graph formats: https://networkx.github.io/documentation/latest/reference/readwrite/index.html
+ Details on graph generators: https://networkx.github.io/documentation/latest/reference/generators.html

### Linear Matrix

+ Graph Matrix

+ Laplacian Matrix

+ Bethe Hessian Matrix

+ Algebraic Connectivity

+ Attribute Matrices

+ Modularity Matrices

+ Spectrum


### Converting to and from other data formats

The following data formats can convert to NetworkX, and vice versa.

+ Dictionaries
+ Lists
+ Numpy
+ Scipy
+ Pandas

### Randomness

https://networkx.github.io/documentation/latest/reference/randomness.html

### Exceptions

https://networkx.github.io/documentation/latest/reference/exceptions.html

### Analyzing graphs (Algorithms)

More details in https://networkx.github.io/documentation/latest/reference/algorithms/index.html

+ [Approximations and Heuristics](https://networkx.github.io/documentation/latest/reference/algorithms/approximation.html)
+ [Assortativity](https://networkx.github.io/documentation/latest/reference/algorithms/assortativity.html)
+ [Asteroidal](https://networkx.github.io/documentation/latest/reference/algorithms/asteroidal.html)
+ [Bipartite](https://networkx.github.io/documentation/latest/reference/algorithms/bipartite.html)
+ [Boundary](https://networkx.github.io/documentation/latest/reference/algorithms/boundary.html)
+ [Bridges](https://networkx.github.io/documentation/latest/reference/algorithms/bridges.html)
+ [Centrality](https://networkx.github.io/documentation/latest/reference/algorithms/centrality.html)
+ [Chains](https://networkx.github.io/documentation/latest/reference/algorithms/chains.html)
+ [Chordal](https://networkx.github.io/documentation/latest/reference/algorithms/chordal.html)
+ [Clique](https://networkx.github.io/documentation/latest/reference/algorithms/clique.html)
+ [Clustering](https://networkx.github.io/documentation/latest/reference/algorithms/clustering.html)
+ [Coloring](https://networkx.github.io/documentation/latest/reference/algorithms/coloring.html)
+ [Communicability](https://networkx.github.io/documentation/latest/reference/algorithms/communicability_alg.html)
+ [Communities](https://networkx.github.io/documentation/latest/reference/algorithms/community.html)
+ [Components](https://networkx.github.io/documentation/latest/reference/algorithms/component.html)
+ [Connectivity](https://networkx.github.io/documentation/latest/reference/algorithms/connectivity.html)
+ [Cores](https://networkx.github.io/documentation/latest/reference/algorithms/core.html)
+ [Covering](https://networkx.github.io/documentation/latest/reference/algorithms/covering.html)
+ [Cycles](https://networkx.github.io/documentation/latest/reference/algorithms/cycles.html)
+ [Cuts](https://networkx.github.io/documentation/latest/reference/algorithms/cuts.html)
+ [Directed Acyclic Graphs](https://networkx.github.io/documentation/latest/reference/algorithms/dag.html)
+ [Distance Measures](https://networkx.github.io/documentation/latest/reference/algorithms/distance_measures.html)
+ [Distance-Regular Graphs](https://networkx.github.io/documentation/latest/reference/algorithms/distance_regular.html)
+ [Dominance](https://networkx.github.io/documentation/latest/reference/algorithms/dominance.html)
+ [Dominating Sets](https://networkx.github.io/documentation/latest/reference/algorithms/dominating.html)
+ [Efficiency](https://networkx.github.io/documentation/latest/reference/algorithms/efficiency_measures.html)
+ [Eulerian](https://networkx.github.io/documentation/latest/reference/algorithms/euler.html)
+ [Flows](https://networkx.github.io/documentation/latest/reference/algorithms/flow.html)
+ [Graphical degree sequence](https://networkx.github.io/documentation/latest/reference/algorithms/graphical.html)
+ [Hierarchy](https://networkx.github.io/documentation/latest/reference/algorithms/hierarchy.html)
+ [Hybrid](https://networkx.github.io/documentation/latest/reference/algorithms/hybrid.html)
+ [Isolates](https://networkx.github.io/documentation/latest/reference/algorithms/isolates.html)
+ [Isomorphism](https://networkx.github.io/documentation/latest/reference/algorithms/isomorphism.html)
+ [Link Analysis](https://networkx.github.io/documentation/latest/reference/algorithms/link_analysis.html)
+ [Link Prediction](https://networkx.github.io/documentation/latest/reference/algorithms/link_prediction.html)
+ [Lowest Common Ancestor](https://networkx.github.io/documentation/latest/reference/algorithms/lowest_common_ancestors.html)
+ [Matching](https://networkx.github.io/documentation/latest/reference/algorithms/matching.html)
+ [Minors](https://networkx.github.io/documentation/latest/reference/algorithms/minors.html)
+ [Maximal independent set](https://networkx.github.io/documentation/latest/reference/algorithms/mis.html)
+ [non-randomness](https://networkx.github.io/documentation/latest/reference/algorithms/non_randomness.html)
+ [Moral](https://networkx.github.io/documentation/latest/reference/algorithms/moral.html)
+ [Node Classification](https://networkx.github.io/documentation/latest/reference/algorithms/node_classification.html)
+ [Operators](https://networkx.github.io/documentation/latest/reference/algorithms/operators.html)
+ [Planarity](https://networkx.github.io/documentation/latest/reference/algorithms/planarity.html)
+ [Planar Drawing](https://networkx.github.io/documentation/latest/reference/algorithms/planar_drawing.html)
+ [Reciprocity](https://networkx.github.io/documentation/latest/reference/algorithms/reciprocity.html)
+ [Rich Club](https://networkx.github.io/documentation/latest/reference/algorithms/rich_club.html)
+ [Shortest Paths](https://networkx.github.io/documentation/latest/reference/algorithms/shortest_paths.html)
+ [Similarity Measures](https://networkx.github.io/documentation/latest/reference/algorithms/similarity.html)
+ [Simple Paths](https://networkx.github.io/documentation/latest/reference/algorithms/simple_paths.html)
+ [Small-world](https://networkx.github.io/documentation/latest/reference/algorithms/smallworld.html)
+ [s metric](https://networkx.github.io/documentation/latest/reference/algorithms/smetric.html)
+ [Sparsifiers](https://networkx.github.io/documentation/latest/reference/algorithms/sparsifiers.html)
+ [Structural holes](https://networkx.github.io/documentation/latest/reference/algorithms/structuralholes.html)
+ [Swap](https://networkx.github.io/documentation/latest/reference/algorithms/swap.html)
+ [Tournament](https://networkx.github.io/documentation/latest/reference/algorithms/tournament.html)
+ [Traversal](https://networkx.github.io/documentation/latest/reference/algorithms/traversal.html)
+ [Tree](https://networkx.github.io/documentation/latest/reference/algorithms/tree.html)
+ [Triads](https://networkx.github.io/documentation/latest/reference/algorithms/triads.html)
+ [Vitality](https://networkx.github.io/documentation/latest/reference/algorithms/vitality.html)
+ [Voronoi cells](https://networkx.github.io/documentation/latest/reference/algorithms/voronoi.html)
+ [Wiener index](https://networkx.github.io/documentation/latest/reference/algorithms/wiener.html)

### Drawing graphs

**Basic** drawing with **Matplotlib** as well as an interface to use the open source **Graphviz** software package are included.

Its main goal is to **enable graph analysis** rather than perform graph visualization.

Notable examples of dedicated and fully-featured graph visualization tools are [Cytoscape](http://www.cytoscape.org/), [Gephi](https://gephi.org/), [Graphviz](http://www.graphviz.org/) and, for [LaTeX](http://www.latex-project.org/) typesetting, [PGF/TikZ](https://sourceforge.net/projects/pgf/). Need to export NetworkX graph into a format that suits them.

