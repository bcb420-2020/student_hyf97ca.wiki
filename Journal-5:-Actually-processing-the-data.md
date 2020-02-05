## Table of Contents

[Objective](#Objective)

[Progress](#Progress)

[Conclusion](#Conclusion)

## Objective:

EST time required: 6h

Start date: 2020-02-03

Compute overview statistics.

Map to HUGO.

Possibly clean outliers.

Normalize using TMM via edgeR.

Tidy up data frame so that final result is what was asked for.

Answer report questions:
* What are the control and test conditions of the dataset?
* Why is the dataset of interest to you?
* Were there expression values that were not unique for specific genes? How did you handle these?
* Were there expression values that could not be mapped to current HUGO symbols?
* How many outliers were removed?
* How did you handle replicates?
* What is the final coverage of your dataset?

## Progress:

First thing I did was go through Lecture 4 and add some lines to the R notebook with information about the dataset.

I had issues with the inline R statements until:

1. I noticed that I copied the wrong line into the inline statement.

2. I noticed that I forgot the 'r' at the beginning.

I skimmed through the normalization and data overview slides, skipping implementation for now
because those were pretty complicated.

I instead jumped straight to the conversion to HUGO.
Using the code adapted from lecture 4, I got a 500 server error.
```
Error in bmRequest(request = request, ssl.verifypeer = ssl.verifypeer, : Internal Server Error (HTTP 500).
```
It looked like biomaRt servers are down right now or something. I'll try again in the morning.

Time elapsed: 2 hours

In the morning I ran the code and it worked fine. I got a table of 40477 rows x 2 columns (just the mapping) vs 47817 rows x 7 columns in the original table.
I also noticed that there were a LOT of missing entries even if this table is shorter than the original. Randomly googling a missing entry, ENSG00000238007, I found something about it being sense intronic, which makes sense that it doesn't have a HUGO entry.

Scrolling through the list, I don't think there were any duplicate mappings. I should probably write an R expression to confirm this. I should also confirm that there aren't any duplicates in my counts file.

Time elapsed: 1 hour

I checked the counts table for duplicates using code from Lecture 4:
```
#are there any duplicates? Code adapted from Lecture 4 slide 23
summarized_gene_counts <- sort(table(counts$Geneid),decreasing = TRUE)
summarized_gene_counts[which(summarized_gene_counts>1)[1:10]]
```
This returned 10 NAs.

On a whim, I also decided to check the HUGO mapping.
```
#Duplicate hgnc symbols?
summarized_hgnc_counts <- sort(table(data_id_conversion$hgnc_symbol),decreasing = TRUE)
summarized_hgnc_counts[which(summarized_hgnc_counts>1)[1:10]]
   BTNL2   DDX39B    DHX16    FLOT1     GNL1    HLA-A  HLA-DMA  HLA-DMB HLA-DPA1 
   10897        8        8        8        8        8        8        8        8        8 

```
There are quite a few duplicates.
For instance, using RStudio to easily search through the id mapping:
```
        ensembl_gene_id hgnc_symbol
12647	ENSG00000204290	BTNL2
38959	ENSG00000224242	BTNL2
39004	ENSG00000225845	BTNL2
39449	ENSG00000224770	BTNL2
39460	ENSG00000225412	BTNL2
39473	ENSG00000226127	BTNL2
39985	ENSG00000229597	BTNL2
39989	ENSG00000229741	BTNL2
```
I'm going to have to deal with these somehow.

I finally started working through the overview statistics by following Lecture 4 closely.
While I was making the boxplot, I got outliers of -Inf, but that could only mean that the filtering step was somehow leaving behind zero values. I need to investigate this further.

Funny thing I encountered was after I normalized my data, I compared the cpm matrix with the one used by the preceding density plot, and they were NOT the same.

However, after plotting the normalized density plot, the plots looked identical. It doesn't seem like the data was normalized to begin with, however, the file definitely looked like raw counts.

Merging the identifiers was relatively straightforward once I figured out how to use the %in% operator.
```
hgnc_table <- normalized_filtered_counts_annot[which(!(normalized_filtered_counts_annot$ensembl_gene_id %in% ensembl_id_missing_gene)),]
```
The main problem I had was which order the vectors were supposed to be in.
For future reference, you take the elements of the first vector and check it against everything in the second vector.
If it is there, return true.

Therefore, we also need to use a negation sign to flip all of the TRUE to FALSE and thus select the complement of the entries in ensembl_id_missing_gene.

Now comes dealing with the duplicate HGNC symbols.
It turns out, the filtering for low counts step eliminated ALL of the possible duplicate HGNC ids. Lucky me.
However, if I needed to combine rows with duplicate HGNC symbols, I could use the aggregate function to sum them together.

Creating the final data frame was trivial after all I went through.

After all of that was done, I went over the questions listed at the bottom of the assignment.

Time elapsed: 8 (!) hours

Total time used: 11 hours

## Conclusion:
Going over the code in the slides in fine detail even with attending the lecture was difficult, time-consuming work.
I did manage, but took almost double the time predicted.

I skipped lecture so I could be guaranteed to finish this by 10pm.
Will this have far-ranging effects on further steps? Possibly.

I'm still bad at R and deserved the 62% I got on the quiz on general course prep.
So many trivial things took so long for me to figure out.

I ended up using the Docker instance of R port forwarded out of my home network and addressed using dynamic IP to be able to edit the same assignment file while I was on campus using my laptop.
I guess that was kind of worth it? Or I could've just cloned my github repo on my laptop. Still probably a waste of time.