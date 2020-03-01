## Table of Contents

[Objective](#Objective)

[Progress](#Progress)

[Conclusion](#Conclusion)

## Objective:

EST time required: 6h

Start date: 2020-02-29

Start a new RMD that imports the result from A1

Write the introduction section

Start looking into differential gene expression

(I wasn't paying much attention during those lectures because I always had an assignment due THAT DAY)

## Progress:

My A1 had the output table in the correct format so all I needed to do was import it. I googled how to do this first, and and saw a promising result that worked when I tried it, involving hijacking a function from knitr and running the R chunks as a side effect.

I read the discussion post from our discussion board that recommended a different approach using markdown components, and it didn't quite work out for me.

````
```{R child="Assignment1.rmd", include=FALSE, eval=TRUE} 
```
````
I tried the above as suggested by Daniel Fusca, and after I restarted R and ran the chunk I didn't get any changes to my workspace.

````
```{R include=FALSE, eval=TRUE}
knitr::knit("Assignment1.rmd");
```
````
On the other hand, this code from Stack Overflow (petrelharp, 2016) worked perfectly as expected.

After this, I wanted to get the bibliography that was mentioned on the website working.

Adding the .bib file was easy. I spent a while trying to get the csl notation to work as suggested by lecture 6 slide 9, but I gave up and simply added another csl file to the repository, a copy of the one in the repo.

Finally, I revisited my paper and wrote a brief description for one of the figures that I would include.
I was working remotely using my own docker instance, port forwarded (what a hypocrite I am, having to turn on and off hyperV on my home computer...) and one problem with this approach is that since the computer is not local, it is nontrivial to copy new files over into the docker instance, where my git repo is initialized. I will leave this problem for when I have local access to that machine, or in the worst case, remote desktop the machine and redownload the figure from that end.

At some point in between I went over the slides but I think I will have to go through them one at a time for the purposes of the assignment.

Time elapsed: 4 hours
End date: 2020-03-01


## Conclusion:

Why am I using docker if I have such a strong preference not to?

I don't know why the code on Quercus seems to work for Daniel Fusca but not me.

I didn't actually start looking into differential gene expression.

## References
petrelharp. (2016). Knitr: Run all chunks in an rmarkdown document. https://stackoverflow.com/questions/24753969/knitr-run-all-chunks-in-an-rmarkdown-document