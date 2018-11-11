Welcome to the AIRBNB-REPORT---OUTLIERS wiki!

**EXECUTIVE SUMMARY**
This report has been compiled by ‘Team Outliers’ and enlists the approach, methods and results upon analyzing the given Airbnb data to predict how popular an Airbnb listing is based on the features of the listing. The appendix delineates the individual contribution towards the completion of this project.

Airbnb collects data about its listings in terms of location, house features, amenities, pricing and likewise. These features however, not only highly influence travelers’ decisions to book the listing or not but also provide effective insights and feedback to the owner as to which features are more likely to skew the travelers’ decision. To assess the ‘high booking rate’ of the listing as a binary classification problem, an iterative process of including different features by using multiple models was followed.

The first step entailed data pre-processing which included identifying the features that would aid the decision making by using domain knowledge and then cleansing the data for any missing or misplaced values for the identified features. To bolster these findings lasso regression and recursive feature elimination were run so as to identify the variables that consistently contribute to the ‘high booking rate’ decision. Furthermore, correlations between variables was ascertained to account for any interactions that would further enhance the prediction model.

Features like amenities, host verifications which are seemingly important were converted from text for multi-class categories which contributed reasonably to the prediction models. For other multi-class attributes like cancellation policy, missing values were replaced with majority class or based on domain knowledge. In essence, each variable was assessed based on the context of the problem and handled accordingly.

**Our observations and recommendations:**
Out of the different models tried; Logistic Regression, ADA Boosting, Gradient Boosting and Random forests, based on their corresponding performance and accuracy, Random Forest gave the maximum accuracy at 83.34%. Therefore, random forests, in this case does a better job at weighing the more significant variables.

Also, features like ‘accommodates’, ‘bedrooms’, ‘bathrooms’ etc. are important and could be derived from all models, but upon including more amenities iteratively boosted the accuracy of the model indicating that ‘amenities’ differentiate the listings from one another.

Further, inclusion of features like ‘host verifications’, and ‘first review date’, ‘transit’ and ‘availability_365’ are a consequence of their positive impact on the prediction model. Therefore, these features can attribute to the popularity of a listing and hence can provide meaningful insights to the listings’ owner.