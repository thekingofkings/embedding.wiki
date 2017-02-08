# Instruction on Regression Evaluation of Embedding

## 1 Generate DGE embeddings

Use `DeepWalk` to generate embedding at CA level, use both spatial and transition graph.

1. Set year 2013. Use 24 time slots.
2. Neural nets`layerSize` set to 8, sample 80,000 from spatial graph, and 2,000,000 from transition graph.
3. `SpatialGraph` **C = 100**, and keep **10** nearest neighbors. 