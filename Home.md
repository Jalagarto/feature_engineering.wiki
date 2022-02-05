In order to calculate recommendations:  
- We need Explanability, not just the Precitions --> explanation based on the predictions.

We can use Permutation Feature Importance to calculate an score of feature importances.

[Permutation feature importance - Scikit](https://scikit-learn.org/stable/modules/permutation_importance.html):  
* "Permutation feature importance is a model inspection technique that can be used  
for any fitted estimator when the data is tabular"  

* For the moment we are focused on tabular data for time series (tennis and Wind Farm classification algorithms).

#### Case example:  
* We need to calculate some recommendations for the users. Knowing that there are 5 main features,
we want to map what values of these features are the most recommended ones. For example, if the 
Turbine is OFF what window values would be optimal to ensure the right Reset of it.  
Examples: wind should be between 10 and 60 knots; Oil temp. should be hotter than 30ºC, etc.

* I found many info about Feature Importance, but what we need is a step forward.
We need a model that recommends the best mapping values for the best features

* The algorithm used for the predictions is not relevant for the moment (we will try several).

__________________

Hypothesis:
1. Apply feature importance, then do a mapping of the most important variables. Try to select no more than 5,
cause we will have to try a grid of values for each feat. (i.e., for each feature value we try 5 values 
per feature of the other ones). That means that we might end up with 20 cases per feat. value, what means
100 predictions necessary to just get a map (or grid) of 5*5 values. We could later do a heat-map or just 
a grid table with results of the best value recommendations.

2. Evaluation of the methods: since the method is based on a classification algorithm, we could just evaluate
the classification algorithm, which is a standard evaluation case (most algorithms already have a "best metric"
agreed in the scientific or industry communities).
But it would be good to test it on real data. We will probably need to adjust the confidence threshold that we need.
We might open the window, to give more flexibility or narrow it if we want to give more reliability to 
our recommendations. Any other idea for the evaluation metrics?



