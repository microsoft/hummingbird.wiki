# Planned Support 

If you have an operator / input format / backend that you want us to add or you are interested in working on, please open an issue and we will make sure to have it in the roadmap!

* [Additional Operators ](##AdditionalOperators)
* [Additional Input Formats](##AdditionalInputFormats)
* [Additional Backend Support](##AdditionalBackendSupport)

***

## Additional Operators

Below is a list of operations that we plan to support.

#### Existing support (from [_supported_operators.py](https://github.com/microsoft/hummingbird/blob/develop/hummingbird/_supported_operators.py)):
* DecisionTreeClassifier
* RandomForestClassifier
* RandomForestRegressor
* GradientBoostingClassifier
* ExtraTreesClassifier
* XGBClassifier
* XGBRegressor
* LGBMClassifier
* LGBMRegressor

#### Coming very soon:
* GradientBoostingRegressor [Issue #11](https://github.com/microsoft/hummingbird/issues/11)
* ExtraTreesRegressor [Issue #12](https://github.com/microsoft/hummingbird/issues/12)

#### Underway: 

* **Classifiers: Linear**
  *  LinearRegression
  *  LogisticRegression
  *  LinearSVC
  *  SVC
  *  NuSVC
  *  SGDClassifier
  *  LogisticRegressionCV

* **Classifiers: Trees**
  *  HistGradientBoostingClassifier

* **Classifiers: Other**
  *  MLPClassifier
  *  BernoulliNB
  *  GaussianNB
  *  MultinomialNB

* **Feature Selectors**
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
  *  RobustScaler
  *  MaxAbsScaler
  *  MinMaxScaler
  *  StandardScaler
  *  Binarizer
  *  KBinsDiscretizer

* **Feature Pre-processing: Other**
  *  Normalizer
  *  PolynomialFeatures
  *  OneHotEncoder
  *  LabelEncoder
  *  FeatureHasher

* **Text Featurizers**
  *  CountVectorizer

***

## Additional Input Formats

* [Onnx-ml](https://github.com/onnx/onnx/blob/master/docs/Operators-ml.md) support

***

## Additional Backend Support

* [TVM](https://github.com/apache/incubator-tvm) support