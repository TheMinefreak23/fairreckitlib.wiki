[[/images/ExperimentPipeline.png|diagram of the data pipeline]]
# Experiment Configuration
When running an experiment with the FairRecKit library, you will need a configuration file. This file has a few required and optional settings which are explained below.

## Example
Here is an example of an experiment configuration file:
```
name: 1_Recommender_Temporal
type: recommendation
rated_items_filter: true
top_K: 10
[data pipeline configuration]
[model pipeline configuration]
[evaluation pipeline configuration (optional)]
```
where the last 3 lines are more configuration lines, which are explained on their respective wiki pages (also linked below).
## Name
The name provided here will be the name of the file that is saved at the end of the experiment, and should therefore be unique if you plan on running multiple experiments and saving them to the same folder. You are **required** to enter a value here, there is no default.

## Type
This is the type of experiment you want to run. This can either be `recommendation` or `prediction`. It is **required** to provide a value here, there is no default. A recommendation experiment will recommend a number of items for users, whereas a prediction experiment will merely predict ratings for known user-item pairs.

## Rated Items Filter
An optional setting for whether or not you want to include known user-item ratings in the final recommended items. This value can be either `true` or `false` and will default to `true` when no value is provided. This setting is **only for recommender experiments**.

## Top K
This is the number of items you want to recommend per user. This setting is optional and defaults to 10. This setting is **only for recommender experiments**.

## [Data Pipeline](https://github.com/TheMinefreak23/fairreckitlib/wiki/Data-Pipeline#data-pipeline-configuration)
When running an experiment, the data goes through multiple pipelines to calculate the final result, and will therefore need configuration for these pipelines. The first of these pipelines is the data pipeline. This pipeline pre-processes the data you want to use in the experiment, e.g. filtering, splitting. At the end of the data pipeline, it will have saved a train and test set to the specified location.

## [Model Pipeline](https://github.com/TheMinefreak23/fairreckitlib/wiki/Data-Pipeline#model-pipeline-configuration)
After processing and splitting the data you want to use in your experiment, one or multiple algorithms can be run on this data. Algorithms (also called approaches) from multiple other libraries are available for use, but it is possible to [expand this library](https://github.com/TheMinefreak23/fairreckitlib/wiki/Expanding-this-library) by adding your own.
There are two types of approaches you can choose from: recommendations and predictions. Predictions are predicted ratings for known user-item pairs in the data (e.g. it predicts how much Alice likes Coldplay), while recommendations are a list of recommended items for a user based on these predicted ratings (e.g. it recommends 2 Coldplay songs to Alice because it predicted high ratings for Alice). Note that these predicted ratings are for user-item pairs which already exist. This means that the predicted rating can be compared to the actual rating so the quality of the predictor can be evaluated.

## [Evaluation Pipeline](https://github.com/TheMinefreak23/fairreckitlib/wiki/Data-Pipeline#evaluation-pipeline-configuration)
This pipeline is optional, unlike the data and model pipelines. This pipeline is used after the recommender/predictor results have been calculated and is used to evaluate the results. This is done by using metrics which calculate the accuracy, rating or coverage. Some standard metrics are available, but similar to approaches these can be added to this library if you want to.
