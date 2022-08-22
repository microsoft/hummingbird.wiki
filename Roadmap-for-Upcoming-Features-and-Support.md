# Planned Support 

If you have an operator / input format / backend that you want us to add or you are interested in working on, please open an issue and we will consider it for the roadmap!

* [Additional Operators ]()
* [Additional Backend Support](#Additional-Backend-Support)

***

## Additional Operators

Below is a list of operations that we plan to support.

#### Existing support listed: [here](https://github.com/microsoft/hummingbird/wiki/Supported-Operators).

#### Underway: 


* **Feature Pre-processing: One-to-One**
  *  ColumnTransformer   (currently this works for pipelines and single inputs only)
  *  KBinsDiscretizer

* **Feature Pre-processing: Other**
  *  FeatureHasher

* **Text Featurizers**
  *  CountVectorizer ([Issue #203](https://github.com/microsoft/hummingbird/issues/203))

#### Other features requested:
* TfidfTransformer - ([Issue #164](https://github.com/microsoft/hummingbird/issues/164))
* lightgbm.Booster - ([Issue #539](https://github.com/microsoft/hummingbird/issues/539))
* NGBRegressor - ([Issue #546](https://github.com/microsoft/hummingbird/issues/546))
* Lasso, Ridge and ElasticNet  - ([Issue #624](https://github.com/microsoft/hummingbird/issues/624))
 
***

## Additional Support

* Integrate XGBoost support with ONNX-ML [[Issue #320](https://github.com/microsoft/hummingbird/issues/320)] (similar to the [LightGBM integration](https://cloudblogs.microsoft.com/opensource/2020/09/29/accelerate-machine-learning-models-gpu-onnx-runtime-hummingbird/))