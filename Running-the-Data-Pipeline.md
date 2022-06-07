# Data Pipeline configuration
If you'd like to use the data pipeline, you will need a configuration file to run it. At least one valid dataset entry needs to succeed after parsing all invalid entries, because, of course, you cannot run anything without any valid data.

In the following, we will consider matrices as tab-separated-values that contain, per row:\
 `user` `item` `rating` [`timestamp`]\
where `timestamp` is optional.

## Example
Here is an example of a configuration file for the data pipeline:

```
data:
- dataset: ML-100K  
  matrix: user-movie-rating
  rating_converter:
    name: range
    params:
      upper_bound: 5.0
  splitting:
    name: temporal
    test_ratio: 0.2
- dataset: ML-25M
  matrix: user-movie-rating
  splitting:
    name: random
    params:
      seed: null
    test_ratio: 0.01
- dataset: LFM-1B
  matrix: user-track-count
```

## Dataset
Providing a dataset and matrix name is **required** for running the data pipeline. The dataset name must be one that is available in the data registry that is loaded on start up.
It is possible to provide multiple datasets with their settings to pass multiple through the data pipeline.

## Rating Conversion
Converting the ratings is optional. If you do want to convert, a converter name is required. As of now, the only implemented and supported converter is `range`. Optionally, you can add an `upper_bound` so the ratings are converted to `[0...upper_bound]`. If you omit `params`, the maximum rating present in the data will be used, effectively returning the same ratings.

## Splitting
Splitting the data is needed to obtain a train and test set from the matrix. These settings are optional, and if they are not provided they will default to `random` and `0.2`.
If you choose to provide a name and/or the train-test ratio, the two available split methods are `random` and `temporal`, splitting randomly or based on timestamps respectively, and the ratio should be a float between 0.01-0.99. When choosing the `random` converter, you can also choose to give the `seed` to be used to generate the results. This seed should be an integer. This value defaults to null, which means that the splitter uses the current time as the seed.