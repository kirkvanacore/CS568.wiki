# Using Big Data to Sharpen Design-Based Inference in A/B Tests

## Summary
To utilize historical data in A/B testing, the authors build a model to predict student outcomes and then use those models to predict outcomes for students in A/B testing. 

## rebar - "remnant-based residualization"
"predicting experimental subjects outcomes using a model fit to remnant" (remnant - the larger group of subjects who were not in in the randomized samples)

###Proccess
1. predict outcome y using remnant
2. validate model 
3. use model to generate precited outcomes for and residuals for the experimental group
> * e = Y - model outputs (?) 
> * _is there a treatment variable in the model?_
4. estimate the effect of treatment on treated (TOT) and the SE using the e

T(REBAR) = Y(Z=1) - Y(Z=0) - (remnentmodel output, z = 1) - (remnentmodel output, z = 1) 

##Questions
The paper claims that the misspecification of the model created using the remnant does not lead to bias? How is this possible when the estimates are used in the calculation of the TOT and the SE?

Are there possible applications for overlapping experiments to determine the combined treatment effects of multiple features that are being texted?

Figure 2: How do you interpret the negative R^2s? This means the models you produced performed worse than just guessing the mean?