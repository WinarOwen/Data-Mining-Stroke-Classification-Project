# DataMiningStrokeClassificationProject

KDD Process

Data Selection
Choose the relevant target label which is the Stroke_Risk. Split the data into a train-test set with stratified sampling. Remove features that cause4 leakage like AI Health Recommendation, Stroke Score and Doctor Recommendation.

Data Preprocessing
Remove duplicates if any and impute missing values. 

Data Transformation
Standardize the data for numerical values, turn categorical data into numeric values by encoder. Compute VIF to detect multicollinearity
 
Data Mining
Apply the classification models for the dataset. For the baseline we will use Logistic Regression with class_weight balanced parameters. The other four would be Decision Tree, k-Nearest Neighbor, Random Forest and HistGradientBoostClassifier. Use hyperparameter tuning on the models via Randomized Search CV. 

Interpretation/Evaluation
 Evaluate the models on the test set by displaying confusion matrices, Recall, Precision, F1 Score and ROC-AUC. For Logistic Regression we can extract each coefficient and rank them. For the tree models we can call feature_importance attribute. 
