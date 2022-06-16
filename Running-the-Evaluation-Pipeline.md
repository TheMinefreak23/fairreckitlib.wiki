[[/images/EvaluationPipeline.png|diagram of the data pipeline]]
# Evaluation Pipeline Configuration
If you'd like to use the evaluation pipeline, you will need a configuration file to run it. Multiple duplicate metric names are allowed, they will be numbered to be able to differentiate. Note that if you are running an experiment, the evaluation pipeline is optional and therefore this configuration part too.

## Example
Here is an example of a configuration file for the evaluation pipeline:
```
evaluation:
- name: HR@K
  params:
    K: 10
- name: NDCG@K
  params:
    K: 10
- name: P@K
  params:
    K: 10
- name: R@K
  params:
    K: 10
- name: MRR 
- name: RMSE
- name: MAE
- name: MAPE
- name: MSE
- name: Item Coverage
- name: User Coverage
  subgroup:
    dataset: ML-100K
    matrix: user-movie-rating
    subset:
    - filter_pass:
      - name: user_gender
        params:
          values: [Female]
```

## Metrics
All available metrics are shown in the example above.

LensKit accuracy metrics:
* [HR@K](https://lkpy.readthedocs.io/en/stable/evaluation/topn-metrics.html#lenskit.metrics.topn.hit)
* [NDCG@K](https://lkpy.readthedocs.io/en/stable/evaluation/topn-metrics.html#lenskit.metrics.topn.ndcg)
* [P@K](https://lkpy.readthedocs.io/en/stable/evaluation/topn-metrics.html#lenskit.metrics.topn.precision)
* [R@K](https://lkpy.readthedocs.io/en/stable/evaluation/topn-metrics.html#lenskit.metrics.topn.recall)
* [MRR](https://lkpy.readthedocs.io/en/stable/evaluation/topn-metrics.html#lenskit.metrics.topn.recip_rank)

LensKit rating metrics:
* [RMSE](https://lkpy.readthedocs.io/en/stable/evaluation/predict-metrics.html#lenskit.metrics.predict.rmse)
* [MAE](https://lkpy.readthedocs.io/en/stable/evaluation/predict-metrics.html#lenskit.metrics.predict.mae)

Rexmex rating metrics:
* [MAPE](https://rexmex.readthedocs.io/en/latest/modules/root.html#rexmex.metrics.rating.mean_absolute_percentage_error)
* [MSE](https://rexmex.readthedocs.io/en/latest/modules/root.html#rexmex.metrics.rating.mean_squared_error)

Rexmex coverage metrics:
* [ItemCoverage](https://rexmex.readthedocs.io/en/latest/modules/root.html#rexmex.metrics.coverage.item_coverage)
* [UserCoverage](https://rexmex.readthedocs.io/en/latest/modules/root.html#rexmex.metrics.coverage.user_coverage)

The parameter for the *@K metrics is the value for K and is optional. This will default to top_k when not provided, which is specified in the experiment configuration. All other metrics do not have any parameters that can be given in the configuration file.\

Metrics that measure accuracy, *@K metrics and MRR, are **only available for recommendations**.

## Subgroups (Filtering)
It is possible to only calculate metrics for a subgroup of the results (e.g. you only want to know how well it performed for female users). This can be done by adding configuration lines to filter the data. More detailed explanation about filtering in general is available on the [data pipeline page](https://github.com/TheMinefreak23/fairreckitlib/wiki/Running-the-Data-Pipeline#filtering).
The only difference here is that the filtering `subset` line needs to be preceded by `subgroup` and the name of the dataset.