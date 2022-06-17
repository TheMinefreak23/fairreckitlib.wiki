This library was made to be modular and easily extendable. This page describes how you could add your own code to the library to use it in experiments.
The FairRecKit library makes use of factory patterns and class inheritance, which means that there are a lot of foundations in place on which you can build.
On this page, Python code examples are used so you can get a good idea of what your code should look like.

# Adding new objects to factories
The library often creates objects and their respective parameters. Here is how it's done:
```python
def create_object(name: str, params: Dict[str, Any], **kwargs) -> Any:
    """Factory compatible object creation function signature.

    Args:
        name: the name of the object, passed from the factory which is the unique object key within that factory.
        params: the parameters of the object, these are expected to be validated beforehand and to be correct (which is normally done by parsing)

    Keyword Args:
        kwargs: (optional) dictionary with any other needed variables to instantiate the object.

    Returns:
        the created object.
    """
def create_object_params() -> ConfigParameters:
    """Factory compatible object parameters creation function signature

    can add various parameters as long as their names are unique.
    a lot of info can be found in the docstrings from ConfigParameters in:
    'src.fairreckitlib.core.config.config_parameters'

    Values:
        Number: (int/float) between min and max value
        Random: is None by default meaning a 'random' seed needs to be used, this needs to be explicitly implemented in object creation, this is not done automatically
        Range: (Dict[str, int/float]) with the 'min' and 'max' values that the range can be, also between a min and max value

    Options:
        Single Option: (str) one option from a list of known options
        Multi Option: (List[str]) one or more options from a list of known options
        Boolean Option: (bool) sugar for single option that is either True or False

    Returns:
        the created parameters.
    """
```
If you want to add a new object to a Factory, use the `add_obj` function. The name of the object is the key in a factory. You also need to pass the function to create the object and the function to create the object parameters (or None, when no parameters are needed).

# Adding new data modifiers to factories
Data modifiers are also objects and behave similarly, but include some standard variables:
```python
def create_data_modifier_object(name: str, params: Dict[str, Any], **kwargs) -> DataModifier:
    """Create data modifier object.

    Pretty much the same as any object, except that kwargs has two additional variables by default:

    kwargs['dataset']: (Dataset) the dataset that relates to the data modifier
    kwargs['matrix_name']: (str) the name of the dataset matrix that relates to the data modifier.

    Returns:
        the created data modifier object
    """

def create_data_modifier_object_params(**kwargs) -> ConfigParameters:
    """Create data modifier object params.

    Pretty much the same as any object but includes a few standard variables in kwargs

    kwargs['column_name']: (str) this is the name of the object as is registered in the factory.
    kwargs['dataset']: (Dataset) the dataset that relates to the data modifier (params)
    kwargs['matrix_name']: (str) the name of the dataset matrix that relates to the data modifier (params).

    using the kwargs you can create the parameters with use of actual data in the specified column
    from the dataset matrix that relates to this data modifier
    """
```
Data modifiers are added to a DataModifierFactory. They are used in the rating converter and data filter factories to generate data modifier objects dynamically.

# Adding new filters
You can add a new filter, based on the DataFilter class:
```python
class NewFilter(DataFilter):

    def run(self, dataframe: pd.DataFrame) -> pd.DataFrame:
        """Add logic here to filter column(s) of the dataframe

        parameters can be defined yourself in the factory and will be available in
        self.params (Dict[str, Any])

        self.dataset (Dataset) the dataset
        self.matrix_name (str) matrix name

        There are already three generic filters available for purpose of:
        1) numerical: filter based on a column on (RangeParam) integers
        2) categorical: filter based on a column on (MultiOptionParam) strings
        3) count: filter based on a column with use of a threshold counter
        """
```

# Adding new converters
You can add your own class for converting ratings in a dataframe, which is based on the RatingConverter class:
```python
class NewConverter(RatingConverter):

    def run(self, dataframe: pd.DataFrame) -> pd.DataFrame:
        """Add logic here to modify the 'rating' column of the dataframe

        parameters can be defined yourself in the factory and will be available in
        self.params (Dict[str, Any])
        """
```

# Adding new splitters
You can add your own splitter class, which is based on the DataSplitter class:
```python
class NewSplitter(DataSplitter):

    def run(self, dataframe: pd.DataFrame) -> Tuple[pd.DataFrame, pd.DataFrame]:
        """Add logic here to split the dataframe into a train and test set

        self.test_ratio is available for the ratio that is needed for this

        parameters can be defined yourself in the factory and will be available in
        self.params (Dict[str, Any])
        """
```

# Adding new predictors/recommenders
This library already makes use of a variety of algorithms from the Implicit, Surprise, and LensKit libraries. However, if you have another library, or your own code, you would like to add, here is how:
```python
class NewPredictor(Predictor):

    def on_train(self, train_set: Any) -> None:
        """Add logic here to train the predictor

        train_set can be anything you want based on a matrix that is used.
        self.num_threads is available for the number of threads that may be used for training

        there are already 2 matrices available for use:
        1) MatrixDataframe: uses a pandas.Dataframe as the train_set
        2) MatrixCSR: uses a scipy.sparse.csr_matrix as the train_set

        these matrices are created and passed from the predictor pipeline
        """

    def on_predict(self, user: int, item: int) -> float:
        """Add logic here to predict a rating for the specified user and item

        returning NaN is allowed
        """

    def on_predict_batch(self, user_item_pairs: pd.DataFrame) -> pd.DataFrame:
        """OPTIONAL give your own implementation for a batch prediction for
        all user-item pairs that are specified

        self.num_threads is available for the number of threads that may be used for predicting

        returns dataframe with the 'user' 'item' and 'prediction' columns
        """


class NewRecommender(Recommender):

    def on_train(self, train_set: Any) -> None:
        """Add logic here to train the recommender

        train_set can be anything you want based on a matrix that is used.
        self.num_threads is available for the number of threads that may be used for training

        for the rest same as with Predictor, but the matrix is passed from the recommendation pipeline
        """

    def on_recommend(self, user: int, num_items: int) -> pd.DataFrame:
        """Add logic here to recommend num_items for user

        self.rated_items_filter is available whether to include already known ratings or not

        expect dataframe with 'item' and 'score' columns with length the same as num_items, sorted on 'score' in descending order
        """

    def on_recommend_batch(self, users: List[int], num_items: int) -> pd.DataFrame:
        """OPTIONAL give your own implementation for a batch recommendation for
        all users that are specified

        expect dataframe with 'rank' 'user' 'item' 'score' columns, where each user is sorted on 'score' (and thus 'rank') in descending order
        """
```
If you want to define a new predictor and recommender, instead of copying it and making a NewRecommender class, you can wrap the existing NewPredictor as a `FRK.TopK` recommender.

## Adding a new algorithm using LensKit
1) Implement the `lenskit.Predictor` of `lenskit.Recommender` [interface](https://lkpy.readthedocs.io/en/stable/interfaces.html)
2) Wrap it in `FRK.LensKitPredictor` or `FRK.LensKitRecommender` (or wrap the predictor as recommender using `FRK.TopK`)
3) Add them to the factory in `lenskit_factory.py`

## Adding a new algorithm using Surprise
1) Implement the `surprise.AlgoBase` [interface](https://surprise.readthedocs.io/en/stable/building_custom_algo.html)
2) Wrap it in `FRK.SurprisePredictor` (or wrap that again in a `FRK.Topk` for a recommender)
3) Add it to the factory in `surprise_factory.py`

## Adding a new algorithm using Implicit
This is a complicated process, as you need both a CPU and GPU implementation. There is little to no documentation available for this, so we cannot provide a guide.

# Adding new metrics
You can add your own metric class, which is based on the BaseMetric class:
```python
class NewMetric(BaseMetric):

    def __init__(
            self,
            name: str,
            params: Dict[str, Any]):
        BaseMetric.__init__(self, name, params,
                    requires_test_set=True, # DEFAULT, this metric does need a test set to compute the evaluation
                    requires_train_set=False) # DEFAULT, this metric does NOT need a train set to compute the evaluation

    def on_evaluate(self, eval_sets: EvaluationSets) -> float:
        """Add logic here to calculate the evaluation

        Depending on the constructor the eval_sets expose the needed sets:
        1) eval_sets.ratings  <- computed model ratings
        2) eval_sets.train <- train set when constructor True was specified, otherwise None
        3) eval_sets.test  <- test set when constructor True was specified, otherwise None
        """
```