**Spam Mail Classifier**

Project Overview:
Spam Mail Classifier is a machine learning-based project that automatically identifies whether a message is Spam or Ham (Not Spam) using Natural Language Processing (NLP).
The project uses TF-IDF (Term Frequency-Inverse Document Frequency) for text feature extraction and Logistic Regression for classification.

Problem Statement:
Spam messages are a common problem in digital communication. This project aims to distinguish unwanted spam messages from legitimate messages using machine learning techniques.

Technologies Used:
Python,
Jupyter Notebook,
Pandas,
NumPy,
Scikit-learn,
Natural Language Processing (NLP)

Machine Learning Approach:
Data Collection: A labelled dataset containing spam and ham messages.
Data Preprocessing: Preparing and cleaning text data for classification.
Feature Extraction: TF-IDF converts text messages into numerical features.
Model Training: Logistic Regression is used to train the classification model.
Prediction: The trained model classifies messages as Spam or Ham.

Dataset:
Total Records: 5,572 ;
Total Features: 2 ;
Category: Spam or Ham ;
Message: Text content of the message ;
Dataset file: mail_data.csv ;

Project Files:
ML-project[Anika].ipynb – Jupyter Notebook containing the implementation.
mail_data.csv – Dataset used for training and testing.

Installation and Usage-
Clone this repository:
git clone https://github.com/dabraanika-cyber/Spam-Mail-Classifier.git
Install the required libraries:
pip install pandas numpy scikit-learn jupyter
Open the Jupyter Notebook:
jupyter notebook
Open ML-project[Anika].ipynb and run the cells.

Results:
The project description reports over 95% precision for spam identification. Refer to the notebook for the evaluation results.

Author: Anika Sharma
