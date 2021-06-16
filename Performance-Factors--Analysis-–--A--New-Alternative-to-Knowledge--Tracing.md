[Article Link](http://pact.cs.cmu.edu/pubs/AIED%202009%20final%20Pavlik%20Cen%20Keodinger%20corrected.pdf)

## Overview



## Problem
* Two types of models for learning Knowledge Complements (KC): one that drives the adaptive functionality is adaptive tutoring systems (ie knowledge tracing KT models) and another that is applied post hoc to educational data sets to determine learning factors (Learning Factors Analysis - LFA)
* **LFA** captures 3 parameters: (1) subject ability, (2) easiness, (3) rate
_ I would love to know more about the specifics of these parameters. For example, How are each component determined? Is "easiness" a fixed parameter for each KC or is does it vary by both student and item? _
> Because of this it is often not easy to determine how one moves from an educational data mining result directly to an adaptive tutoring system. In an attempt to address this problem,  this paper describes how we have taken a  model that is more applicable to educational data mining and modified it so that it retains its advantages for educational data mining while gaining the ability to make the individual student  KC  inferences that can be used in an adaptive manner. 

**Solution:** Performance Factors Analysis - A combination of the two Models (KC + LKA)

## Performance Factors Analysis
### Starting Point: LFA model
* LFA is based on a Rasch Model which is a derivative of IRT models 

![LFA Equations](https://user-images.githubusercontent.com/55771791/121758033-f95a6980-cadc-11eb-9e2c-1d1f57f37e2b.png)
* i --> student
* m --> logit value  representing  the accumulated learning  for student i using one of more KC j
* n --> number of prior items complete
* alpha -- accumulated prior knowledge
* beta --> difficulty of the item in question
* gamma --> how much a student learned on each prior attempt on this knowledge component (?) 

_My attempt at verbalizing the equation: A students' mastery of a problem that contains one of more KC which the student may or may not have completed items for in the past is equal the accumulated knowledge of the students plus the sum of the difficulty of the problem (Beta) plus the how much mastery the student displayed on pervious items (gamma*n) for each item.# _

p(m) is the probability of mastery of all KC in the problem. First, you must convert the logit value of m into odds by exp(m) _I'm not sure that this is correct due to the neg m in the exponent of the equation?_ Then divide 1 + the odds by 1. _generally the equation for converting odds to probability are odds/(1+odds) so maybe I'm interpreting this equation incorrectly because I don't fully understand how the negative exponent_

### Adaptation: PLA model
The PLA model adapts the LFA model by incorporating previous successes and failures on items related to the KC. It also drops the alpha because this is generally not calculated prior to model implementation in engineering situations. These adaptations allow for the PLA to meet the need os knowledge tracing in a development environment.

_PLA is essentially a logistic regression_

![PLA Equations](https://user-images.githubusercontent.com/55771791/122153897-21b9cf00-ce21-11eb-9827-055a776db3e1.png)
* s --> success on item for individual i on j KC
* gamma --> weight associated with success _difference in log-likelihood of mastery associated with getting item right (?)_
* f --> failure on item for individual i on j KC
* rho --> weight associated with failure _difference in log-likelihood of mastery associated with getting item wrong (?)_

### Evaluation
PLA's perform comparably to the LFAs, although LFA's tend to outperform the PLA's (lower BIC) in most cases.

_ I'm a little confused about how they fit these models. Do they have an estimate of the individual's mastery of the KCs with an item? What are they regressing the covariates on?_

#### Knowledge Tracing Model

Based on 4 parameters described as follows:
> To summarize,  L0  is the estimate of the learned state for the first practice, and  T  describes the probability of transition from unlearned to learned  (the learning rate)  after each practice.  G  and  S  are used to set floor  and  ceiling levels  of  performance, and make  the inference from the student's response  history non-deterministic (e.g. if  they get it right,  it could have  been  a guess, and  if  they  get  it  wrong,  it  could have  been  a  slip.) 

LO -> p() the student knew it before
T -> p() student learned it
g -> p() of correct guess
s -> p() incorrect slip

### Evaluation 

PLA outperforms KT models in terms of model fit. The PLA models also seem to perform better when evaluating the impact of an incorrect response on the likelihood of mastery. The KT seems to overcompensate with a decrease in the p(mastery) after an incorrect response which turns out to lower the predictive accuracy of the subsequent response. The reason the authors believe the PLA outperforms KT is that PLA uses a scaled parameter for failure, which allows for a more gradual reaction to errors.

### Conclusion
advantages of PLA:
* more usable in engineering environments than FLA
* better performance to KT
* assumes that learning is on a continuous scale (unlike KT which assumes a Bernoulli distribution of learning - a discrete probability distribution)

