Welcome to the Machine-Learning-tricks wiki!
# **INTRODUCTION**

In all classification/ regression tasks, one of the most important, determinant and toughest steps in the model workflow is `**feature selection**`.
In fact, In the business world it is sometimes essential to be able to explain the results of your model with the original features. This makes the use of a dimension reduction approach (for example) useless.

Fortunately, With the progress of Machine Learning, various techniques have emerged, Several kinds of Technics are today widely known ti the Machine learning community,They are mastered, well documented and accessible to all. 

What I propose here is a semi-automated approach based on a cross-validation learning phase.
So, without further ado, let's get started!

# **Method description**
Feature Selection Algorithms
Here are the three general classes of feature selection algorithms:

## Filter Methods
This kind of method are statistical measure based, scoring to each feature. Chi squared test, V-Cramer test, information gain and correlation coefficient scores are among the most used scores. Features are ranked by the the chosen score. Then using some kind of threshold some features can be kept or removed from the dataset.

## Embedded Methods
Embedded methods learn which features best contribute to the accuracy of the model while the model is being created. The most common type of embedded feature selection methods are regularization methods.

Regularization methods are also called penalization methods that introduce additional constraints into the optimization of a predictive algorithm (such as a regression algorithm) that bias the model toward lower complexity (fewer coefficients).

Examples of regularization algorithms are the LASSO, Elastic Net and Ridge Regression.

## Wrapper Methods
Wrapper methods consider the selection of a set of features as a search problem, where different combinations are prepared, evaluated and compared to other combinations. A predictive model us used to evaluate a combination of features and assign a score based on model accuracy.

The search process may be methodical such as a best-first search, it may stochastic such as a random hill-climbing algorithm, or it may use heuristics, like forward and backward passes to add and remove features.


![](https://www.researchgate.net/profile/Waad_Bouaguel/publication/271513838/figure/download/fig4/AS:295116892852225@1447372758044/The-process-of-wrapper-feature-selection.png)
An example if a wrapper method is the recursive feature elimination algorithm.


Feature Selection Tutorials and Recipes
We have seen a number of examples of features selection before on this blog.

Feature selection is another key part of the applied machine learning process, like model selection. You cannot fire and forget.

It is important to consider feature selection a part of the model selection process. If you do not, you may inadvertently introduce bias into your models which can result in overfitting.





