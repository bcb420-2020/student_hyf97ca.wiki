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

## Conclusion:

