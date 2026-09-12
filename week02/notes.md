# Week 02

## Key concepts

1.Major components of ML
2.ML subdomains
3.Data labeling
4.Linear Regression

## What I learnt
1. 1 Decision making process
     first we get training samples and those are the ground truths. and according to that ml algorithm make y hat for unkonwn data based on those ground truths. 
     (This is accurate for supervised learning. The algorithm uses training pairs (X, y) with known ground truths (y) to learn a mapping function, which is then used to predict estimates y hat on unseen data.)

   2 Error Function
     This loss function tells predictions are how much wrong by e = y1-y1 hat upto n numbers

     And here we discussed difference between error and loss
     (Error means the predicted values and actual value difference. But loss is function error)

   3 Then try few changes in alogorithm and try to reduce L.This process g o with iterations

2. Supervised Learning
   Unsupervised learning
   Semi-Supervised learning
   Reinforcement learning

3. Data labeling is a manual effort.There are several problems.
    we need to put dedicated persons for that or we we need put domain expert for that. It will increase the cost
    solution : we can make llm agent to predict y by value x(but not 100% accurate)  then we give that data to accountants or relevant person then ask to correct llm given data

    There are human errors then accuracy getting lower

    There is a approach : little bit of supervised data and lot of unsupervised data. then we trained ml model 
                          how?
                          for example if we have million pictures give as lable ones then there are 990000 unlabled data and 10000 labled data. then connect both and make a method called semi supervised learning.

4. Ml model sworking on assumptions. They think the traning data we given and assume function is like that.
   this is a simple method ,still indispensable supervised learning method. 

   In linear regression, assumption is it thinks that the hidden pattern/function of the data set we given is hyperplane.(simple line)
   Then we discuss linear regression traing process
   talk about mean squared error(MSE). MAE, RMSE, and we say MSE AND MAE are loss functions. For statistic part said that sum of errors are 0 due to normal distribution

   and most importantly we talk about insight

   1 loss function is a function/relationship of errors
   2 loss function is a function of betas(model parameters)   this can prove mathematically



## Questions / things to revisit

## Assignment 