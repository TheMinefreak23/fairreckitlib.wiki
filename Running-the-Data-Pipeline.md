[[/images/DataPipeline.png|diagram of the data pipeline]]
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
  subset:
  - filter_pass:
    - name: user_gender
      params:
        values: [Female, Male, null]
  - filter_pass:
    - name: user_age
      params:
        range:
          max: 60
          min: 12
    - name: user_country_count
      params:
        threshold: 100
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
It is possible to provide one or more datasets with their settings. The dataset and matrix pair in the settings that are provided do not have to be unique. Duplicate entries will be numbered in the data pipeline to differentiate them. After this, all selected datasets will be passed through the data pipeline with their respective settings.
Function to get which datasets and their accompanying matrices are available:
`RecommenderSystem.get_available_datasets`

## Rating Conversion
Converting the ratings is optional. If you do want to convert, a converter name is required. As of now, the only implemented and supported converter is `range`. Optionally, you can add an `upper_bound` so the ratings are converted to `[0...upper_bound]`. If you omit `params`, the maximum rating present in the data will be used, effectively returning the same ratings.
Function to get which converters are available, sorted on dataset and matrix:
`RecommenderSystem.get_available_rating_converters`

## Splitting
Splitting the data is needed to obtain a train and test set from the matrix. These settings are optional, and if they are not provided they will default to `random` and `0.2`.
If you choose to provide a name and/or the train-test ratio, the two available split methods are `random` and `temporal`, splitting randomly or based on timestamps respectively, and the ratio should be a float between 0.01-0.99. When choosing the `random` splitter, you can also choose to give the `seed` to be used to generate the results. This seed should be an integer. This value defaults to null, which means that the splitter uses the current time as the seed. If you choose the `temporal` splitter, do note that the data must contain a column with timestamps.
Function to get the available splitters (not per dataset or matrix):
`RecommenderSystem.get_available_splitters`

## Filtering
[[/images/Filtering.png|diagram showing how filtering works]]
Data can be filtered to contain only certain values. Possible options are filtering on artist gender and country; user gender, -age, and -country; and country count.
Multiple filters can be applied and one or more filters can be written down in a `filter_pass`, of which you can also have one or more. Each filter pass will be applied and each filter within a pass will be applied **sequentially** before merging the results from each filter pass back together. At least one of these passes needs to succeed in order to generate a subset. Note that merging means a union of data, not an intersection. Doing a filter pass `Female & 15-20` and `Female & 20-35` will give you data containing `Female 15-35`, *not* `Female 20`.
The name used for the filter must be the name of a valid column in the data set. Gender and country are categorical filters, country count is a count filter, while age is a numerical filter.
Providing a name but no parameters will make the filter return the same data, unaltered.
Function to get the available filters, sorted on dataset and matrix:
`RecommenderSystem.get_available_data_filters`

### Gender
Values for gender depend on the data, possible values include Female, Male, Neutral, Not applicable, null. Note that these are case sensitive and if you want to use your own data, those values will need to be capitalised accordingly for the data to be filtered correctly.

### Age
User age is an integer to which you can apply a max and min value. Some data will use a `-1` when the age is unknown, so keep that in mind when filtering if you want to include those users.

### Country
User and artist country are similar to gender. These are also case sensitive and the countries to choose from will depend on the data you are using. Do note that we use [ISO 3166-1 alpha-2](https://www.iban.com/country-codes) country codes. These are 2 letter codes which are unique to each country.

### Country count
If you want countries to be well-represented in your data, you might want to use the country count filter. This filter takes a number as parameter, which will be the least amount of users that have to be from that country for it to remain in the data. If your data only contains 5 users from country X, and you use a country filter with a threshold of 100, then all of those users from country X will be filtered out.