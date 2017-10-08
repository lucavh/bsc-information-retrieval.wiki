# Accountability of choices
In the assignment, we had to make several decisions. The first important decision was the normalization and selection of the ministeries. We decided to not normalize ALL the ministeries, but only the ones with the highest frequency. After some trial and error, we found the top most frequent ministeries and decided to make a selection with those. Choosing the ministeries with the highest frequency resulted in the greatest possible dataset, which would be the most interesting to work with. 

We also decided to add a column to the Pandas data frame with a precomputed tokenized string of the title, the question and the answer for each row. Saving these tokenized texts beforehand saved time in the training algorithm. 

# Discussion of evaluation measures
The evaluation measures computed in part 6 are quite interesting. 
First of all, all the classes have a precision of 1. Which means there were no false positives. 
Second, there is a lot of difference between the recall (and thus the F1) scores for the top 10, top 100 and all the terms. Obviously, the scores for the top 10 terms are least precise, because of the low amount of words. If the scores increase or decrease with a higher amount of terms evaluated differs. For some classes, the scores increase, for some the scores decrease. 
The biggest challenge for this classifier is that the different classes have an overlap, especially in terminology. This in combination with the high amount of classes makes it more difficult to make correct classifications. 