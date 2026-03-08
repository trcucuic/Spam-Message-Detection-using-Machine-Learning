# Spam-Message-Detection-using-Machine-Learning
This project is a simple machine learning model that classifies messages as Spam or Ham (Not Spam). The model is trained using a small dataset of example messages and uses the Naive Bayes algorithm for text classification.
Features
Converts text messages into numerical features using CountVectorizer.
Splits the dataset into training and testing data.
Trains a Multinomial Naive Bayes model.
Predicts whether a new message is Spam or Ham.
Technologies Used
Python
Pandas
Scikit-learn
How the Program Works
A dataset of messages and labels is created.
Text messages are converted into numerical vectors using CountVectorizer.
The dataset is split into training and testing data.
The Multinomial Naive Bayes algorithm is used to train the model.
A new message is tested to predict whether it is Spam or Ham.
Example
Input message:
Free money waiting for you
Output:
Prediction: spam
Project File
spam_detector.py – Python code for the spam message classifier
Author
Rtal
