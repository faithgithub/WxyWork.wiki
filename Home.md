# ASK 1: Binary Classification
You are requested to solve a binary classification problem, for which both a dataset is provided. The dataset （ Refer to file under code) is split into two tables, which should be combined first. The “id” column is present in both tables and should be used for matching. The “class” column is the target variable.

We expect to receive:

Your code (commented, so that we can easily read and understand it);
A short text including your observations about the problem, any interesting findings you have and a description of the results.
# TASK 2: Identifying alternative materials
The csv file attached (refer to file Fuse under code) consists of material description and technical attributes for several fuses. Your job is to find an algorithm that shows for every material 5 alternatives by means of similar materials. To achieve this goal, please conduct the following steps:

Load the data an make a descriptive analysis of the various attributes. Which difficulties do you see with the data. Name at least 2 findings and show potential solutions to circumvent them
Build a model that can identify similar materials based on the attribute Part Description. Explain your approach.
Outline the steps you would undertake to expand the model under 2. to also account for all the other attributes within the dataset.
# TASK 3: Functions for Categorical attributes (refer to file under code)
The first rows of the dataset are given only as an example. Ticket ID Country Delayed (y/n) T3656 DE Y T1598 EN Y T2105 CH N .. .. ..

Write a function with 2 input arguments a) the values of a categorical attribute like the values of Country in the above dataset b) a percentage between 0%-100%. The output should be as the first input with the values that occur less frequent than the input percentage replaced by a generic categorical value
Why could this function be useful in building a logistic regression model predicting a binary target like the Delayed (y/n) in the above dataset?
Describe shortly another approach, which could be useful to treat a categorical attribute with too many different values. Alternatively, describe briefly an algorithm that addresses internally this issue and does not require such a treatment of the categorical attributes.