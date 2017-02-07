# Instruction for pairwise similarity evaluation

## 1 Generate Dynamic Embeddings

* In `CrosstimeGraph` set the year of taxi trips to use.
* In `DeepWalk` class, set the correct `layerSize` as 20. Otherwise, issue [#7](https://github.com/thekingofkings/embedding/issues/7) is encountered.
* Use `DeepWalk` java class to generate embeddings for three different graphs. 

Three types of dynamic embeddings are generated.

1. Dynamic embedding on transition graph. The embedding is stored in `miscs/taxi-deepwalk-tract-nospatial.vec`.
2. Dynamic embedding on spatial graph. The embedding is stored in `miscs/taxi-deepwalk-tract-onlyspatial.vec`.
3. Dynamic embedding on two graphs jointly. The embedding is stored in `miscs/taxi-deepwalk-tract-usespatial.vec`.


## 2 Generate LINE embedding on independent hourly graph

Use `Tracts::generateEdgeFileForEmbedding()`. Pick year 2013 for experiments. The `outputEdgeFile` will create OD files in `miscs/taxi-h[hour].od`.

Go to the `LINE/linux` project folder, and execute the `train-tract.sh` file. This script will copy `taxi-h*.od` file into current folder, learn the LINE embedding, and copy the results back to `embedding/miscs/` folder, and the embeddings are stored in file `taxi-h*.vec`.


## 3 Generate Matrix Factorization results on independent hourly graph

Use `Tracts::generateEdgeFileForEmbedding()`. Pick year 2013 for experiments. The `outputAdjacencyMatrix` will create OD files in `miscs/taxi-h[hour].matrix`.

Use `matrixFactorization_tract.py` to learn the matrix factorization representation from `miscs/taxi-h*.matrix` and save as `miscs/nmf-tract.pickle`.


## 4 Generate LINE embedding on static graph

Use `Tracts::generateEdgeFileForEmbedding()`. Pick year 2013 for experiments. The `outputEdgeFile` will create OD files in `miscs/taxi-all.od`.

Go to the `LINE/linux` project folder, and execute the `train-all.sh` file.


## 5 Quantitatively Evaluation

Use the function `evalute_by_pairwise_similarity(topk)` in `embeddingEvaluation_tract.py` by calling
> python embeddingEvaluation_tract.py pairwise-eval

