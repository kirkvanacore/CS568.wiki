# Purpose

Use of two AutoML methods (TSFRESH & Featuretools) On NEAP item-level data in the context of a competition, to compare these methods of automatic feature selection in terms of accuracy and interoperability

# Research Questions

> RQ1:  Are student models with  AutoML features highly accurate  (specifically,  are they competitive in the  NAEP  data mining competition)? 

> RQ2:  How do  TSFRESH  and  Featuretools compare to each other and to expert-engineered features in terms of model accuracy? 

> RQ3:  How interpretable are the most important  AutoML features in this use case? 

# TSFRESH - (Time Series Feature Extraction on basis of Scalable Hypothesis tests)

> TSFRESH extracts features from a sequence of numeric values (one set of features per independent sequence) leading up to a label.

* Unlike deep learning methods, TSFRESH can automate feature selection for temporal data with only about 40 students,
* default is to select only features with sig corrections to the outcome accounting for false positive rate - author needed to adjust this 
* allows for nesting data (row-level, item/problem level, student level)

# Feasturetools

> Featuretools creates features from both numeric and nominal data using a method called deep feature synthesis, in which features are extracted by applying conditional statements and aggregation functions across many hierarchical levels (hence the name deep,  not to be confused with deep neural networks).

# Data
* 2,464 8th grade students
* Two math sections from NEAP (A and B)
* Block A - researchers were given all the log file data
* Blok B - outcome variable was "efficiency" defined bing in the 5+ percentile for time on all questions (not rushing) and completing all of the sections.
* 1/2 testing data was provided and 1/2 was held back for the organizer's file evaluations

# Freature selection process
Bocsh used two different methods of feature selection: expert selection and auto selection. Bocsh presents detailed descriptions of the feature selection process which I will not trasncribe here.

# Findings

## RQ1: AutoML accuracy
The models produced accuracy that was "slightly over a quarter of the way between random change and perfect accuracy." Bocsh suggests that overfitting is the problem with accuracy.

## RQ2: Compare TSFRESH, Featuretools, and expert models 
> Results across feature types also matched patterns in the one-feature AUCs: TSFRESH features were best, followed by expert-engineered, followed by Featuretools.

## RQ3: AutoML interoperability
Limited based on experts trying to define features picked by AutoML models.








