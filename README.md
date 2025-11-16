# VPN Traffic Classification — Portfolio Project

This project demonstrates a complete machine learning workflow for classifying network traffic as VPN or Non-VPN.
It forms part of my data science and machine learning portfolio.

Although the original dataset is private and cannot be redistributed, this notebook includes the full modelling process, evaluation steps, and interpretation of results, as run in the original environment.

## Project Contents

VPN_Traffic_Classification_Portfolio.ipynb
A fully documented Jupyter notebook containing:

Data loading and preprocessing pipeline

Baseline neural network model

Improved, deeper architecture

Model training and evaluation

ROC curve analysis

Interpretation and discussion

README.md
This document: project overview, results summary, and guidance for viewers.

## Project Overview

The goal of this project is to build a binary classifier that can distinguish between VPN and Non-VPN traffic using neural networks.
The notebook walks through:

Understanding the dataset structure

Preparing the data with the TensorFlow tf.data API

Defining a baseline model

Designing an improved, deeper architecture

Training both models

Evaluating their performance with:

Accuracy

Precision

Recall

AUC/ROC

Scatter plots of predictions

Interpreting results and comparing model behaviour

This project demonstrates a realistic end-to-end ML workflow that reflects industry practice.

## Data Access Note

The datasets used in this project were hosted on a private server and cannot be shared.
For that reason, the notebook is not fully reproducible, but all code, architecture definitions, metrics, and evaluation results are included for transparency.

## Key Results (Summary)

The improved neural network achieved high accuracy and strong ROC-AUC.

The deeper model generalised well across train, validation, and test sets.

The ROC curve indicated excellent separability between the two classes.

Prediction scatter plots showed that the model was confident for the majority of samples.

Full details are available inside the notebook under “Results Summary.”

## Future Work

Potential extensions to this project include:

Threshold tuning for VPN-biased or Non-VPN-biased classification

Testing alternative architectures (e.g., dropout, batch normalisation)

Comparing against classical ML models (e.g., SVM, Random Forest, XGBoost)

Using explainability tools such as SHAP

Developing real-time inference pipelines

## About Me

I’m a Data Science graduate focusing on machine learning, model development, and analytical problem-solving.
You can find more of my work on my GitHub profile.
