# 2020_05_06
* Meet next Thursday as planned
Feedback on I's presentation:
* Nice use of plots
* Q: Were there a lot of missing values?
* A: For WEIGHT ~11000, down to 8000, for ODOMETER ~800
* Consider using WEIGHT_CLASS instead of WEIGHT
* Q: What is VIF?
* A: Test for multicolinearity
* MAKE_MODEL_YEAR might be overwhelming for the model and too time consuming, consider using CAR_TYPE instead
* Or work with the major models and group the minor models into 'other' category
* Or engineer a feature that would capture the feature we are after (brand quality), but do this later in process
* Q: What is a baseline model?
* A: A BL model is a way of finding errors along the way and can consist of: <br>
1. Create a simple heuristic to predict pass/fail and calculate the accuracy/precision/recall
2. Use a very simple machine learning model, like a Decision Tree or Logistic Regression with a minimum amount of features and get accuracy/precision/recall 
3. Compare the performance of more complex models to these values <br>
* A Decision Tree is K's favorite choice for a baseline model
* K suggests starting with as few features as possible and adding features progressively
* G concerned about taking care of bias
* K skeptical about data balancing algorithms
* Logistic Regression more sensitive to imbalance than Decision Tree
* Q: What is a three way split?
* A: Split data into Train, Validation, and Test portions

Tasks:
1. Write out in clients words whether they are more concerned about precision or recall
2. Create Decision Tree baseline model
3. Convert ODOMETER to miles per year
4. Check and clean WEIGHT and WEIGHT_CLASS to see if we can use this feature
