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

When I was generating the volcano plot, for a long time the plot looked wrong and the x axis looked off. I eventually realized that I was generating the plot based on the insignificant values section, because I was following someone else's (Blighe, 2018) code on the internet. If I added another column for colours like what was done in lecture it could've worked better, but this is still functional, if inefficient, since my fix was to render a transparent plot then add the points to it.

I also realized that my model design specified whether a column was WT or not, not whether it was HOM or not.
Therefore, the upregulation and downregulation is WT wrt. HOM, so technically they are backwards.

This was fixed for my thresholded lists, so that the text files actually say up or downregulation as HOM wrt. WT as you would expect.

I then put everything into g:profiler, which was straightforward since we went over that in a homework assignment.
One thing I could've done was make a proper table for the counts of genesets, but that would've been manual anyway. I also could've loaded the R package, but the web interface was much easier.

Finally, I made the heatmap. One thing that tripped me up for this was that I actually had to use a separate A1 table because the rownames didn't map to my final A1 data with HGNC symbols, but to Ensembl gene IDs.

I also chose to use FDR instead of PValue for this, since after correction I still had quite a few hits.

## Conclusion:

The thresholded overrepresentation analysis was so easy to do with the web interface instead of using R. It just took a while to transcribe everything instead of programmatically generating it and to put the figures in as png.

Citations were kind of annoying to figure out with bibTex, since I normally just do them manually or using the web interface of Refworks. Next time it will be easier since I now know how to do them in R in terms of the formatting, what is required, etc.

In the long run it turned out to be a timesaver since a lot of citation data existed in bibtex format either in R using citations() or through Google Scholar, as shown in class.

I should've read the lecture slides more thoroughly, or actually pay attention to them instead of trying to frantically finish previous assignments during the allotted lecture time... I did a lot of my own research to figure out how to use edgeR, but I retrospectively found everything I needed in the slides...

## References

Blighe, K. (2018). Question: How to change colour of points in volcano plot by common genes? https://www.biostars.org/p/190779/