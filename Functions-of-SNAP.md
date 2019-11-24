## SNAP

Functions of SNAP.py is sum up from a comparative view from NetworkX package.

### Basic Types

Basic types in SNAP are [`TInt`](http://snap.stanford.edu/snappy/doc/reference/basic.html#TInt), [`TFlt`](http://snap.stanford.edu/snappy/doc/reference/basic.html#TFlt), and [`TStr`](http://snap.stanford.edu/snappy/doc/reference/basic.html#TStr). In Snap.py, these types are converted to Python types `int`, `float`, and `str`.

### Vector Types

Vectors are sequences of values of the same type. Existing vector values can be accessed or changed by their index in the sequence. New values can be added at the end of a vector.

```python
snap.TIntV()
```

### Hash Table Types

Hash tables contain values of the same type. Each value has a user provided key associated with it. All the keys are of the same type.

```python
snap.TIntStrH()
```

### Pair Types

Pairs contain two values. Each value has its own type.

```python
snap.TIntStrPr(1, "one")
```

### SNAP Types in Snap.py

- `PNGraph`, a directed graph;
- `PUNGraph`, an undirected graph;
- `PNEANet`, a directed network;
- `PGraph`, one of `PNGraph`, `PUNGraph`, or `PNEANet`;
- `TCnComV`, a vector of connected components;
- `TFltPrV`, a vector of float pairs;
- `TFltV`, a vector of floats;
- `TGVizLayout`, one of gvlDot, gvlNeato, gvlTwopi, gvlCirco, gvlSfdp;
- `TIntFltH`, a hash table with integer keys and float values;
- `TIntFltKdV`, a vector of (integer, float) values;
- `TIntH`, a hash table with integer keys and values;
- `TIntPrFltH`, a hash table with (integer, integer) pair keys and float values;
- `TIntPrV`, a vector of (integer, integer) pairs;
- `TIntSet`, a hash table with integer keys and no values;
- `TIntStrH`, a hash table with integer keys and string values;
- `TIntTrV`, a vector of (integer, integer, integer) triplets;
- `TIntV`, a vector of integers;
- `TRnd`, a random generator;
- `TStrHash`, a hash table with string keys and integer values;
- `TVec`, a vector of vectors of floats 

### Graph and Network Types

**Graph** only describes topologies.

**Networks** are graphs with data on nodes and/or edges of the network

**Data** types that reside on nodes and edges are simply passed as **template parameters** which provides a very fast and convenient way to implement various kinds of networks with rich data on nodes and edges.

- [`TUNGraph`](http://snap.stanford.edu/snappy/doc/reference/graphs.html#TUNGraph): undirected graphs (single edge between an unordered pair of nodes)
- [`TNGraph`](http://snap.stanford.edu/snappy/doc/reference/graphs.html#TNGraph): directed graphs (single directed edge between an ordered pair of nodes)
- [`TNEANet`](http://snap.stanford.edu/snappy/doc/reference/graphs.html#TNEANet): directed multigraphs (multiple directed edges between an ordered pair of nodes) with attributes for nodes and edges

### Adding Nodes and Edges

- Nodes have **unique integer node ids**. (DIFFERENT from NetworkX)
- In `TUNGraph` and `TNGraph`edges have no explicit ids – edges are identified by **a pair of node ids**.

### Traversing Nodes and Edges

- Nodes and edges are traversed with **iterators**.

### Saving and Loading Graphs

### Graph Manipulation

Apart from functions of NetworkX, SNAP.py has:

- Generate a network using Forest Fire model
- Delete nodes of out-degree 3 and in-degree 2

### Tables

Tables in SNAP are designed to provide **fast** performance at scale, and to effortlessly handle datasets containing hundreds of millions of rows. 

### Table to Graph Conversion Functions

One of the most common operations when processing large datasets in SNAP is to load the dataset into [`TTable`](http://snap.stanford.edu/snappy/doc/reference/table.html#TTable) objects, and then construct graphs out of the tables to run SNAP’s graph algorithms. The conversion functions, defined in namespace `TSnap`, provide the functionality to do this.

### Multimodal Networks

### Sparse  Attributes

(Still under development in python)

### Graph Information

- [IsTree](http://snap.stanford.edu/snappy/doc/reference/IsTree.html)
- [PrintInfo](http://snap.stanford.edu/snappy/doc/reference/PrintInfo.html)

### Plotting and Drawing

- Draws the given *Graph* using a selected GraphViz Layout engine with nodes colored. Useful for drawing small (<100 node) graphs. Creates a file with name *PltFNm*.
- Draws a given *Graph* using a selected GraphViz Layout engine with nodes labeled.
- Plots the distribution of sizes of strongly connected components of *Graph*. 
- Plots the distribution of sizes of strongly connected components of *Graph*.
- Plots the distribution of sizes of weakly connected components of *Graph*.
- Plots the distribution of clustering coefficient of *Graph*.
- Plots the in-degree/out-degree distribution of *Graph*.
- Plots the cumulative distribution of the shortest path lengths of *Graph*.
- Plots the distribution of the shortest path lengths in *Graph*.
- Plots the frequency distribution of the leading *NumEigenvalues* eigenvalues of the undirected graph *Graph*.
- Plots a histogram distribution of the top 2x *SngVals* singular values of the *Graph* adjacency matrix.
- Plots the rank distribution of singular values of the Graph adjacency matrix
- Ranks the values of the leading left singular vector of the graph adjacency matrix plots the first *SngVals* on a log-log chart.
- Plots the inverse participation ratio.
- Plots the k-core edge-size distribution: core k vs. number of edges in k-core.

### Connected Components

### Breadth and Depth First Search

### Node Centrality

### Community Detection

- Uses the Clauset-Newman-Moore community detection method for large networks.
- Uses the Girvan-Newman community detection algorithm based on betweenness centrality on *Graph*.
- Computes the modularity score of a set of node ids *NIdV* in *Graph*.

### Triads and Clustering Coefficient

### K-core

### Approximate Neighborhood

### Eigen and Singular Value Decomposition

