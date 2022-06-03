# Model Pipeline Configuration
If you'd like to use the model pipeline, you will need a configuration file to run it. At least one valid model entry needs to succeed after parsing all invalid entries, because, of course, you cannot run anything without any valid models.

In the following, we will consider matrices as tab-separated-values that contain, per row:
`user` `item` `rating` [`timestamp`]
where `timestamp` is optional.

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
There are currently three model libraries from which you can choose: `Implicit`, `LensKit` and `Surprise`.

