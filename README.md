# Social Network Link Analysis and Recommender System

## Overview

This project performs comprehensive link analysis on a social network dataset to understand network structure, identify influential nodes, and explore community dynamics. The analysis serves as a foundation for building a recommender system that suggests potential connections based on network properties and centrality measures.

## Dataset

The analysis uses the **Facebook Social Network Dataset** from the Stanford Network Analysis Project (SNAP). The dataset contains:
- **Nodes**: 4,039 users
- **Edges**: 88,234 friendships
- **Format**: Undirected graph represented as an edge list in `facebook_combined.txt`

Each line in the file represents a friendship between two users (e.g., `0 1` means user 0 and user 1 are friends).

## Requirements

- Python 3.7+
- NetworkX
- Matplotlib
- NumPy
- Pandas

## Installation

1. Clone or download this repository.

2. Install the required Python packages:
   ```bash
   pip install networkx matplotlib numpy pandas
   ```

3. Ensure the `facebook_combined.txt` file is in the same directory as the notebook.

## Usage

1. Open the `analysis.ipynb` Jupyter notebook in VS Code, Jupyter Lab, or any Jupyter environment.

2. Run the cells in order to perform the analysis.

## Analysis Steps

### 1. Data Loading and Graph Construction
- Load the edge list from `facebook_combined.txt`
- Construct an undirected NetworkX graph
- Display basic graph statistics (number of nodes and edges)

### 2. Graph Representation
- Nodes represent users
- Edges represent friendships
- Undirected nature reflects mutual connections

### 3. Link Analysis - Node-Level Measures

#### Degree Centrality
Measures the number of direct connections. Higher values indicate more socially active users.

#### Closeness Centrality
Measures how close a node is to all other nodes. Higher values indicate faster information spread.

#### Betweenness Centrality
Identifies bridge nodes that connect different parts of the network.

#### Eigenvector Centrality
Measures influence based on connections to other important nodes.

#### Local Clustering Coefficient
Measures how tightly connected a node's neighbors are, indicating community structure.

### 4. Interpretation of Results
- Identify the most influential person (highest eigenvector centrality)
- Find bridge nodes between communities (highest betweenness centrality)
- Analyze overall network clustering
- Assess if the network is centralized or distributed

### 5. Network Visualization
- Use spring layout to position nodes
- Color nodes by detected communities
- Highlight top 5 influential nodes
- Visualize community structure

### 6. Network Robustness Analysis
- Remove the most influential node
- Analyze impact on network connectivity and fragmentation
- Demonstrate network dependence on key individuals

## Key Findings

Based on the analysis of the Facebook dataset:

- The network contains 4,039 users and 88,234 friendships
- Most influential users are identified through eigenvector centrality
- The network shows clear community structure
- Removal of key nodes significantly impacts network connectivity
- Average clustering coefficient indicates moderate local connectivity

## Recommender System Foundation

The link analysis provides the groundwork for a recommender system by:

1. **Friend Recommendation**: Suggest connections based on:
   - Common neighbors
   - Community membership
   - Centrality measures

2. **Community-Based Recommendations**: Recommend users within the same community

3. **Influence-Based Suggestions**: Connect users to influential nodes for better network access

4. **Clustering-Based Matching**: Suggest friends to users with low clustering coefficients to increase local connectivity

## Future Enhancements

- Implement collaborative filtering algorithms
- Add temporal analysis if timestamped data is available
- Develop a web interface for interactive recommendations
- Incorporate machine learning models for personalized suggestions
- Add evaluation metrics for recommendation quality

## References

- [Stanford Network Analysis Project (SNAP)](https://snap.stanford.edu/)
- [NetworkX Documentation](https://networkx.org/)
- Leskovec, J., & Mcauley, J. (2012). Learning to discover social circles in ego networks. Advances in neural information processing systems, 25.

## License

This project uses the Facebook dataset which is available for research purposes. Please refer to SNAP's terms of use for the dataset.
