The Extended Graph plugin can visualize various statistical metrics by adjusting node sizes and colors based on vault analytics. This feature helps identify patterns and important elements in your vault's structure.

![Nodes Statistical Visualization](https://github.com/user-attachments/assets/b58d8af3-3cef-43a0-8832-3147f888bcd8)
![Links Statistical Visualization](https://github.com/user-attachments/assets/98d99d3e-e48f-490e-bab0-cb4d544e5fd1)


# Node Statistics

Nodes can be sized or colored based on the following metrics:

**Basic Metrics**
- Number of backlinks
- Number of forward links
- Number of unique forward links
- File name length
- Number of tags
- Time since file creation
- Time since last modification

**Graph Analytics**
- [Betweenness centrality](https://en.wikipedia.org/wiki/Betweenness_centrality): Measures how often a node acts as a bridge between other nodes
- [Closeness centrality](https://en.wikipedia.org/wiki/Closeness_centrality): Indicates how close a node is to all other nodes
- [Eccentricity](https://reference.wolfram.com/language/ref/EccentricityCentrality.html) in the connected graph: The maximum distance from this node to any other node
- [Degree](https://en.wikipedia.org/wiki/Degree_(graph_theory)): Total number of connections
- [Eigenvector centrality](https://en.wikipedia.org/wiki/Eigenvector_centrality): Measures node importance based on the importance of its neighbors
- Hub centrality (from [HITS](https://en.wikipedia.org/wiki/HITS_algorithm)): Indicates how well a node points to authority nodes
- Authority centrality (from [HITS](https://en.wikipedia.org/wiki/HITS_algorithm)): Indicates how well a node is pointed to by hub nodes

# Link Statistics

These metrics require the [Graph Analysis](https://github.com/SkepticMystic/graph-analysis) plugin to be enabled. Please see the documentation of this plugin for more information.

- [Adamic-Adar](https://en.wikipedia.org/wiki/Adamic%E2%80%93Adar_index): Measures connection strength based on shared neighbors
- [Bag of Words](https://en.wikipedia.org/wiki/Bag-of-words_model): Analyzes similarity based on note content
- [Clustering Coefficient](https://en.wikipedia.org/wiki/Clustering_coefficient): Measures how connected a node's neighbors are to each other
- [Jaccard](https://en.wikipedia.org/wiki/Jaccard_index): Compares the overlap of connections between nodes
- [Otsuka-Ochiai Coefficient](https://en.wikipedia.org/wiki/Cosine_similarity)
- [Overlap Coefficient](https://en.wikipedia.org/wiki/Overlap_coefficient): Measures the overlap between node neighborhoods
- Sentiment
- [Co-Citations](https://en.wikipedia.org/wiki/Co-citation): Measures how often two nodes are cited together

# Notes

- Values are normalized relative to your vault's content
- Larger nodes/links indicate higher values for the chosen metric
- Statistics are not calculated in real-time, they are calculated when you open your vault or when you change the setting