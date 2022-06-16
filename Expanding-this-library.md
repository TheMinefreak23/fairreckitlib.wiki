This library was made to be modular and easily extendable. This page describes how you could add your own code to the library to use it in experiments.
The FairRecKit library makes use of factory patterns, which means that there are a lot of foundations in place on which you can build.
On this page, Python code examples are used so you can get a good idea of what your code should look like.

# Adding new objects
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

# Adding new data modifiers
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

        There are already three generic filters available for purpose of:
        1) numerical: filter based on a column on (RangeParam) integers
        2) categorical: filter based on a column on (MultiOptionParam) strings
        3) count: filter based on a column with use of a threshold counter
        """
```

# Adding new converters


# Adding new predictors/recommenders
This library already makes use of a variety of algorithms from the Implicit, Surprise, and LensKit libraries. However, if you have another library, or your own code, you would like to add, here is how:

The base classes you need to add new approaches are located in model/algorithms/. Depending on which type, you need to make either a recommender or predictor. The algorithm needs to be able to train on the train set, which is then used in either recommending or predicting.

For example, the Implicit library is used in the FairRecKit lib by making an ImplicitRecommender class, which is based on the Recommender class, which is based on the BaseRecommender, which is based on the BaseAlgorithm class. Keep this in mind when making your own MyRecommender class.
As mentioned previously, this library makes use of the factory pattern. For recommenders and predictors, this is used for choosing which algorithm to use. So, when implementing your own recommenders or predictors, you will need a factory which creates a recommender/predictor with the desired algorithm and parameters.

# Adding new metrics
Coming soon!