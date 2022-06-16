[[/images/ModelPipeline.png|diagram of the data pipeline]]
# Model Pipeline Configuration
If you'd like to use the model pipeline, you will need a configuration file to run it. At least one valid model entry needs to succeed after parsing all invalid entries, because, of course, you cannot run anything without any valid models.

## Example
Here is an example of a configuration file for the model pipeline:

```
models:
  Implicit:
  - name: AlternatingLeastSquares
    params:
      calculate_training_loss: false
      factors: 100
      iterations: 15
      random_seed: null
      regularization: 0.01
      use_cg: true
      use_native: true
  LensKit:
  - name: BiasedMF
    params:
      damping: 5.0
      features: 10
      item_reg: 0.1
      iterations: 20
      method: cd
      seed: null
      user_reg: 0.1
```

## Models
There are three model libraries available in the FairRecKit library: [Implicit](https://implicit.readthedocs.io/en/latest/index.html), [LensKit](https://lkpy.readthedocs.io/en/stable/) and [Surprise](https://surprise.readthedocs.io/en/stable/prediction_algorithms_package.html). Each has a number of available algorithms to choose from. For more specific information about one of these libraries, please click on them to be referred to their documentation.
For every model, it is **required** to provide the name of the algorithm you want to use. Duplicate names are allowed and will be numbered to be able to differentiate them. Parameters are optional for every algorithm. Each individual parameter can be either specified or left out to use the default values.

### Implicit
* [AlternatingLeastSquares](https://implicit.readthedocs.io/en/latest/als.html)
* [BayesianPersonalizedRanking](https://implicit.readthedocs.io/en/latest/bpr.html)
* [LogisticMatrixFactorization](https://implicit.readthedocs.io/en/latest/lmf.html)

Below is a configuration example containing all the Implicit algorithms and their parameter options (accepted only for recommendations):
```
models:
  Implicit:
  - name: AlternatingLeastSquares
    params:
      calculate_training_loss
      factors: 100
      iterations: 15
      random_seed: null
      regularization: 0.01
      use_cg: true
      use_native: true
  - name: BayesianPersonalizedRanking
    params:
      factors: 100
      iterations: 100
      learning_rate: 0.01
      random_seed: null
      regularization: 0.01
      verify_negative_samples: true
  - name: LogisticMatrixFactorization
    params:
      factors: 30
      iterations: 30
      learning_rate: 1.0
      neg_prop: 30
      random_seed: null
      regularization: 0.6
```
### LensKit
* [BiasedMF](https://lkpy.readthedocs.io/en/stable/mf.html#lenskit.algorithms.als.BiasedMF)
* [ImplicitMF](https://lkpy.readthedocs.io/en/stable/mf.html#lenskit.algorithms.als.ImplicitMF)
* [ItemItem](https://lkpy.readthedocs.io/en/stable/knn.html#lenskit.algorithms.item_knn.ItemItem)
* [PopScore](https://lkpy.readthedocs.io/en/stable/basic.html?highlight=popscore#lenskit.algorithms.basic.PopScore)
* [Random](https://lkpy.readthedocs.io/en/stable/basic.html?highlight=popscore#lenskit.algorithms.basic.Random)
* [UserUser](https://lkpy.readthedocs.io/en/stable/knn.html#lenskit.algorithms.user_knn.UserUser)

Below is a configuration example containing all the LensKit algorithms and their parameter options (accepted for both predictions and recommendations):
```
models:
  LensKit:
  - name: BiasedMF
    params:
      damping: 5.0
      features: 10
      item_reg: 0.1
      iterations: 20
      method: cd
      seed: null
      user_reg: 0.1
  - name: ImplicitMF
    params:
      features: 3
      iterations: 20
      method: cg
      reg: 0.1
      seed: null
      use_ratings: false
      weight: 40.0
  - name: ItemItem
    params:
      feedback: explicit
      max_neighbors: 10
      min_neighbors: 1
      min_similarity: 1.0e-06
  - name: PopScore
    params:
      score_method: quantile
  - name: Random
    params:
      seed: null
  - name: UserUser
    params:
      feedback: explicit
      max_neighbors: 10
      min_neighbors: 1
      min_similarity: 1.0e-06
```

### Surprise
Note that this library only works with **explicit** ratings up to 100. LastFM datasets are implicit, which means you would need to convert those ratings before using a Surprise algorithm on them.
* [BaselineOnlyALS](https://surprise.readthedocs.io/en/stable/basic_algorithms.html?highlight=baselineonly#surprise.prediction_algorithms.baseline_only.BaselineOnly)
* [BaselineOnlySGD](https://surprise.readthedocs.io/en/stable/basic_algorithms.html?highlight=baselineonly#surprise.prediction_algorithms.baseline_only.BaselineOnly)
* [CoClustering](https://surprise.readthedocs.io/en/stable/co_clustering.html#surprise.prediction_algorithms.co_clustering.CoClustering)
* [KNNBasic](https://surprise.readthedocs.io/en/stable/knn_inspired.html#surprise.prediction_algorithms.knns.KNNBasic)
* [KNNBaselineALS](https://surprise.readthedocs.io/en/stable/knn_inspired.html#surprise.prediction_algorithms.knns.KNNBaseline)
* [KNNBaselineSGD](https://surprise.readthedocs.io/en/stable/knn_inspired.html#surprise.prediction_algorithms.knns.KNNBaseline)
* [KNNWithMeans](https://surprise.readthedocs.io/en/stable/knn_inspired.html#surprise.prediction_algorithms.knns.KNNWithMeans)
* [KNNWithZScore](https://surprise.readthedocs.io/en/stable/knn_inspired.html#surprise.prediction_algorithms.knns.KNNWithZScore)
* [NMF](https://surprise.readthedocs.io/en/stable/matrix_factorization.html#surprise.prediction_algorithms.matrix_factorization.NMF)
* [NormalPredictor](https://surprise.readthedocs.io/en/stable/basic_algorithms.html#surprise.prediction_algorithms.random_pred.NormalPredictor)
* [SlopeOne](https://surprise.readthedocs.io/en/stable/slope_one.html#surprise.prediction_algorithms.slope_one.SlopeOne)
* [SVD](https://surprise.readthedocs.io/en/stable/matrix_factorization.html#surprise.prediction_algorithms.matrix_factorization.SVD)
* [SVDPP](https://surprise.readthedocs.io/en/stable/matrix_factorization.html#surprise.prediction_algorithms.matrix_factorization.SVDpp)

Below is a configuration example containing all the Surprise algorithms and their parameter options (accepted for both predictions and recommendations):
```
models:
  Surprise:
  - name: BaselineOnlyALS
    params:
      epochs: 10
      reg_i: 10
      reg_u: 15
  - name: BaselineOnlySGD
    params:
      epochs: 20
      learning_rate: 0.005
      regularization: 0.02
  - name: CoClustering
    params:
      epochs: 20
      item_clusters: 3
      random_seed: null
      user_clusters: 3
  - name: KNNBasic
    params:
      max_k: 40
      min_k: 1
      min_support: 1
      similarity: MSD
      user_based: true
  - name: KNNBaselineALS
    params:
      epochs: 10
      max_k: 40
      min_k: 1
      min_support: 1
      reg_i: 10
      reg_u: 15
      shrinkage: 100
      user_based: true
  - name: KNNBaselineSGD
    params:
      epochs: 20
      learning_rate: 0.005
      max_k: 40
      min_k: 1
      min_support: 1
      regularization: 0.02
      shrinkage: 100
      user_based: true
  - name: KNNWithMeans
    params:
      max_k: 40
      min_k: 1
      min_support: 1
      similarity: MSD
      user_based: true
  - name: KNNWithZScore
    params:
      max_k: 40
      min_k: 1
      min_support: 1
      similarity: MSD
      user_based: true
  - name: NMF
    params:
      epochs: 50
      factors: 15
      init_high: 1
      init_low: 0
      random_seed: null
      reg_pu: 0.06
      reg_qi: 0.06
  - name: NormalPredictor
  - name: SlopeOne
  - name: SVD
    params:
      biased: true
      epochs: 20
      factors: 100
      init_mean: 0
      init_std_dev: 0.1
      learning_rate: 0.005
      random_seed: null
      regularization: 0.02
  - name: SVDpp
    params:
      epochs: 20
      factors: 20
      init_mean: 0
      init_std_dev: 0.1
      learning_rate: 0.007
      random_seed: null
      regularization: 0.02
```