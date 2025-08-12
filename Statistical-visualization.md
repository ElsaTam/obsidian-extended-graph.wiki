The Extended Graph plugin can visualize various statistical metrics by adjusting node sizes and colors based on vault analytics. This feature helps identify patterns and important elements in your vault's structure.

- Values are normalized relative to your vault's content
- Larger nodes/links indicate higher values for the chosen metric

![Statistical Visualization](https://github.com/user-attachments/assets/bc07a3d0-f0de-4ec3-b229-d4e4f2830363)
![Statistical Visualization settings](https://github.com/user-attachments/assets/54491577-b27e-4705-acdb-ca974328af93)

> [!WARNING]
> If your vault has a lot of files and links, the computations of the statistical values might take a while. Depending on your settings, it is done every time you enable the plugin in a graph view, or every time you change the data displayed in the graph view. I'm working on a way to improve that.

# Settings

## Individual node size

![node size properties](https://github.com/user-attachments/assets/e2a98c4b-5216-4324-80e3-340746f7103a)

You can choose the size of a file node with a property. Number values found for the specified property will be used as the base size instead of the default size (100).

## Node statistics

Nodes can be sized or colored based on the following metrics:

**Basic Metrics**
- Constant
- Number of backlinks (unique or counting duplicates)
- Number of forward links (unique or counting duplicates)
- Number of links (unique or counting duplicates)
- File name length
- Number of tags
- Time since file creation
- Time since last modification

**Graph Analytics**
- [Eccentricity](https://reference.wolfram.com/language/ref/EccentricityCentrality.html) in the connected graph: The maximum distance from this node to any other node
- [Betweenness centrality](https://en.wikipedia.org/wiki/Betweenness_centrality): Measures how often a node acts as a bridge between other nodes
- [Closeness centrality](https://en.wikipedia.org/wiki/Closeness_centrality): Indicates how close a node is to all other nodes
- [Degree](https://en.wikipedia.org/wiki/Degree_(graph_theory)): Total number of connections
- [Eigenvector centrality](https://en.wikipedia.org/wiki/Eigenvector_centrality): Measures node importance based on the importance of its neighbors
- Hub centrality (from [HITS](https://en.wikipedia.org/wiki/HITS_algorithm)): Indicates how well a node points to authority nodes
- Authority centrality (from [HITS](https://en.wikipedia.org/wiki/HITS_algorithm)): Indicates how well a node is pointed to by hub nodes
- [Topological propagation](https://en.wikipedia.org/wiki/Topological_sorting): Measures how many nodes are connected with forward links (directly and indirectly)
- [Sentiment](https://en.wikipedia.org/wiki/Sentiment_analysis) (also requires [NLP](https://github.com/SkepticMystic/nlp) plugin)

## Node size range

The size of the nodes are scaled by a factor in a range mapped to the values of all the nodes, by a linear interpolation. You can choose the minimum and maximum of the scaling factor, which will define how much nodes are scaled down/up based on the associated metric.

## Reverse graph to compute node statistics

The Obsidian graph is oriented, meaning that links have a direction (from source to target). This impacts multiple statistics depending on graph analysis and edge orientations. If you want to reverse this and use a direction from target to source, enable this feature.

## Link statistics

- Number of occurences: Count the number of time a link exists in a node
- [Adamic-Adar](https://en.wikipedia.org/wiki/Adamic%E2%80%93Adar_index): Measures connection strength based on shared neighbors
- [Bag of Words](https://en.wikipedia.org/wiki/Bag-of-words_model): Analyzes similarity based on note content (also requires [NLP](https://github.com/SkepticMystic/nlp) plugin)
- [Clustering Coefficient](https://en.wikipedia.org/wiki/Clustering_coefficient): Measures how connected a node's neighbors are to each other
- [Jaccard](https://en.wikipedia.org/wiki/Jaccard_index): Compares the overlap of connections between nodes
- [Otsuka-Ochiai Coefficient](https://en.wikipedia.org/wiki/Cosine_similarity) (also requires [NLP](https://github.com/SkepticMystic/nlp) plugin)
- [Overlap Coefficient](https://en.wikipedia.org/wiki/Overlap_coefficient): Measures the overlap between node neighborhoods
- [Co-Citations](https://en.wikipedia.org/wiki/Co-citation): Measures how often two nodes are cited together

> [!NOTE]
> The following metrics are taken from the [Graph Analysis](https://github.com/SkepticMystic/graph-analysis) plugin. If you like the usage of this metrics, please check out this amazing plugin that gives you plenty of insightful metrics for your vault.

## Recompute when graph changes

Some metrics depend on the graph structure. You can enable this feature to force this metrics to be recomputed everytime the graph data changes. Note that if you have a lot of notes in your graph, it might slow down the process of filtering in and out nodes and links.