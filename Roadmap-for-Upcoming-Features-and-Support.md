# Planned Support 

***

## Operators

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

## Additional input formats

* [Onnx-ml](https://github.com/onnx/onnx/blob/master/docs/Operators-ml.md) support

***

## Additional backend support

* [TVM](https://github.com/apache/incubator-tvm) support