# Name: Safal Poudel
# Course : Advanced Big Data and Data Mining
# Instructor : Prof. Satish Penmatsa
# Wine Classification Lab

## Purpose
The goal of this lab is to compare K-Nearest Neighbors (KNN) and Radius Neighbors (RNN) classifiers using the Wine dataset from sklearn. Accuracy is measured for several parameter values in both models to see how parameter choices affect classification performance.

## Key Insights
KNN reached higher accuracy than RNN in this experiment. Accuracy improved at smaller values of k and then stayed almost the same for larger k values. In RNN, accuracy decreased as the radius increased, which shows that larger radius values can make the model less effective at separating classes. KNN performed more consistently and gave better overall results for this dataset split.

## Challenges and Decisions
Choosing radius values for RNN required large numbers because the dataset features are not scaled. If smaller radius values had been used, the model could have ended up with zero neighbors for some samples. The dataset was left unscaled to match the required radius values in the instructions. KNN was easier to tune since only one parameter (k) needed to be tested.
