# Instruction on Regression Evaluation of Embedding

## 1 Generate DGE embeddings

Use `DeepWalk` to generate embedding at CA level, use both spatial and transition graph.

1. Set year 2013. Use 24 time slots.
2. Neural nets`layerSize` set to 8, sample 80,000 from spatial graph, and 2,000,000 from transition graph.
3. `SpatialGraph` **C = 100**, and keep **10** nearest neighbors. 


## 2 Generate LINE embeddings

1. Run `CommunityAreas` java class, and generate the hourly transition flow in **miscs/taxi-CA-h*.od**
2. Execute **train-CA.sh** in LINE project, which will copy the od files, learn LINE embedding, and save results back to **miscs/taxi-CA-h*.vec**.


## 3 Generate flow matrix for MF

The first step above will also generate **miscs/taxi-CA-h*.matrix**, which will be used as MF input.

## 4 Generate feature vectors from all three methods

Execute **flowFeatureGeneration_CA.py** to save MF, LINE, and DGE results in the file **miscs/CAflowFeatures.pickle**

## 5 Regression Evaluation

1. Move file **miscs/taxi-CA-static.matrix** into **chicago-crime** project **python/** folder.
2. Move file **miscs/CAflowFeatures.pickle** into **chicago-crime** project **python/multi-view-learning/** folder.
3. Run **multi_view_prediction.py**.


