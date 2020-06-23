# Planned Support 

If you have an operator / input format / backend that you want us to add or you are interested in working on, please open an issue and we will consider it for the roadmap!

* [Additional Operators ]()
* [Additional Backend Support](#Additional-Backend-Support)

***

## Additional Operators

Below is a list of operations that we plan to support.

#### Existing support listed: [here](https://github.com/microsoft/hummingbird/wiki/Supported-Operators).

#### Underway: 



* **Classifiers: Other  - ([Issue #153](https://github.com/microsoft/hummingbird/issues/153))**
  *  MLPClassifier
  *  BernoulliNB
  *  GaussianNB
  *  MultinomialNB

* **Feature Selectors  -  ([Issue #134](https://github.com/microsoft/hummingbird/issues/134))**
  *  SelectKBest
  *  VarianceThreshold
  *  SelectPercentile

* **Matrix Decomposition**
  *  PCA
  *  KernelPCA
  *  TruncatedSVD
  *  FastICA

* **Feature Pre-processing: One-to-One**
  *  SimpleImputer
  *  MissingIndicator
  *  ColumnTransformer
  *  RobustScaler -  ([Issue #137](https://github.com/microsoft/hummingbird/issues/137), includes all 4 scalers in this list)
  *  MaxAbsScaler
  *  MinMaxScaler
  *  StandardScaler
  *  Binarizer
  *  KBinsDiscretizer

* **Feature Pre-processing: Other**
  *  PolynomialFeatures
  *  OneHotEncoder  -  ([Issue #136](https://github.com/microsoft/hummingbird/issues/136))
  *  LabelEncoder - ([Issue #160](https://github.com/microsoft/hummingbird/issues/134))
  *  FeatureHasher

* **Text Featurizers**
  *  CountVectorizer

#### Other features requested:
* TfidfTransformer - ([Issue #164](https://github.com/microsoft/hummingbird/issues/164))
 
***

## Additional Backend Support

* [TVM](https://github.com/apache/incubator-tvm) support