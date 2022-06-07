# Evaluation Pipeline Configuration
If you'd like to use the evaluation pipeline, you will need a configuration file to run it. Multiple duplicate metric names are allowed, they will be numbered to be able to differentiate. Note that if you are running an experiment, the evaluation pipeline is optional and therefore this configuration part too.

## Example
Here is an example of a configuration file for the evaluation pipeline:
```
evaluation:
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
```

## Metrics
All available metrics are shown in the example above. The parameter for the *@K metrics is the value for K and is optional. This will default to top_k when not provided, which is specified in the experiment configuration. All other metrics do not have any parameters.\
The *@K metrics and the MRR metric are **only available for recommendations**.