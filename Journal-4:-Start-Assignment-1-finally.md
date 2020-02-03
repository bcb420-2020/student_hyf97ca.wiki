## Table of Contents

[Objective](#Objective)

[Progress](#Progress)

[Conclusion](#Conclusion)

## Objective:

EST time required: 6h

~~Start date: 2020-02-01~~

Actual start date: 2020-02-02

Pick a RNA-seq dataset from GEO. Claim it on the sign-up page.

Get GEOquery working.

~~work through RPR-GEO2R learning unit.~~

## Progress:

Need to install Docker outside of my virtual machine onto my host OS so I can pull the class image, because I think I actually do need to look at it, even if I don't use it in the end
So first things first, do that (for Windows) (original prep was for linux inside a VM)

Meanwhile, since I don't have the 'proper' R environment, I will use built in online GEO search tools to see what they have while I am downloading files.

Looking through GEO's web application, I used the available filters to make my search.
I selected Homo sapiens as organism, put publication date from 2017 January through 2020 December, specified sample counts from 6 to 12, and the presence of a supplementary file in TXT format.
In the actual search query, I used "(gse[filter]) neural".
I wanted to look for experiments on neural tissue in general.
This got me down to about 100 results (96) on the web application.

Out of the results, I read their descriptions, searching for things that looked interesting and matched the healthy vs diseased experiment model. I then manually looked for raw counts in the supplementary files.
Having used featurecounts using Rsubread from SRA raw fastq files myself in the past, I really didn't really want to do the processing myself.

After looking through for a while, and throwing a lot of interesting looking records out because their data files didn't include raw counts, I found something that at least had data files that looked like they were in a format I could work with.

This was [GSE127268](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE127268).
It had a supplementary data file with RawCountMatrix in it, which is what I wanted to see, and when I downloaded the file to verify, it looked workable.

I was unsure what the [HET] tag meant at the end of the title, so I googled that.
Based on the results I got, and rereading the summaries, I deduced that there were two different experiments using heterozygous mutants as well as homozygous mutants.

From intuition, homozygous would probably show much more differentiated results than heterozygous, so I went to the superseries and checked the [homozygous experiment](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE120200) as well. Unfortunately, this supplementary file had ExpressionMatrix in its name instead of RawCountMatrix. I checked this file as well though, and it looked pretty much identical to the raw count labeled matrix, with slightly different column names.
As far as I know, it's also a raw counts file.
Because this seemed to meet requirements, I claimed it on the student wiki.

Time elapsed: 2h.

Next step is to get the R docker image working so I can download this dataset programmatically.

I looked into the RPR-GEO2R learning unit and it wasn't quite relevant to assignment requirements, so I will skip that objective.

I knew there was a prebuilt image somewhere, but scouring the course wiki I did not find any references of it, and I didn't save the link when it was announced. After several hours of half-hearted searching, it occurred to me to look on docker hub and I FINALLY found the (deprecated) image and started downloading it.

```
docker pull risserlin/bcb420-base-image
docker run -e PASSWORD=****** -d -p 8787:8787 -v "E://docker//volumes//bcb420_course_work:/home/rstudio/projects" risserlin/bcb420-base-image
```
so now that I have a test unit for running my script as would be run during marking, I'll simply install the packages that were specified in the dockerfile on the wiki and work from my regular R installation.

Testing GEOquery:
Using the same function as in Lecture 3 slides:
```
sfiles = getGEOSuppFiles('GSE120200')
counts = read.delim(rownames(sfiles)[1],header=TRUE)
head(counts)
```
produced the appropriate output when I compiled the R markdown I made.

End date: 2020-02-03 early morning
Time elapsed: about 4 h

## Conclusion:
Finding the dataset was not too bad considering I didn't actually use GEOmetadb which is what we covered.
GEO native website search tools are usable.

I had more trouble finding the docker image than actually using it.
Spending several hours looking for it was NOT fun.
Then I ran the container, tested it to make sure it could work,
and ending up just using RStudio native from my computer after setting THAT up.
That was a huge waste of time and I probably could've completed the rest of the assignment if I concertedly concentrated for that period of time.
