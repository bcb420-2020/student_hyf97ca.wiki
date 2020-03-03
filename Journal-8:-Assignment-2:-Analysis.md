## Table of Contents

[Objective](#Objective)

[Progress](#Progress)

[Conclusion](#Conclusion)

## Objective:

EST time required: 8h

Start date: 2020-03-01

Perform differential gene expression analysis on my dataset

Perform thresholded over-representation analysis on my dataset using GO, Reactome, WikiPathways

## Progress:

First things first I took the code for the MDS plot and put it into A2 because that was asked for in the question.

I next went over the lecture slides again, trying to figure out what I needed to do.

In the most recent lecture, there was a section about choosing edgeR and limma based on the assumptions each package made. This was shown with the mean-variance plot, where apparently limma is better if your distribution is similar to poisson, while edgeR is better if your distribution is similar to negative binomial.
To show the line for each model, the parameter to set to true was NBline = TRUE.

When I was generating the volcano plot, for a long time the plot looked wrong and the x axis looked off. I eventually realized that I was generating the plot based on insignificant values only.

I also realized that my model design specified whether a column was WT or not, not whether it was HOM or not.
Therefore, the upregulation and downregulation is WT wrt. HOM, so technically they are backwards.

## Conclusion:

## References
