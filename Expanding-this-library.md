This library was made to be modular and easily extendable. This page describes how you could add your own code to the library to use it in experiments.
The FairRecKit library makes use of factory patterns. This means that there are a lot of foundations in place on which you can build.

# Adding new predictors/recommenders
This library already makes use of a variety of algorithms from the Implicit, Surprise, and LensKit libraries. However, if you have another library, or your own code, you would like to add, here is how:

The base classes you need to add new approaches are located in model/algorithms/. Depending on which type, you need to make either a recommender or predictor. The algorithm needs to be able to train on the train set, which is then used in either recommending or predicting.

For example, the Implicit library is used in the FairRecKit lib by making an ImplicitRecommender class, which is based on the Recommender class, which is based on the BaseRecommender, which is based on the BaseAlgorithm class. Keep this in mind when making your own MyRecommender class.
As mentioned previously, this library makes use of the factory pattern. For recommenders and predictors, this is used for choosing which algorithm to use. So, when implementing your own recommenders or predictors, you will need a factory which creates a recommender/predictor with the desired algorithm and parameters.

# Adding new metrics
Coming soon!