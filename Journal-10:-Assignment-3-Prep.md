## Table of Contents

[Objective](#Objective)

[Progress](#Progress)

[Conclusion](#Conclusion)

## Objective:

EST time required: 8h

Start date: 2020-03-27

Run Non-thresholded GSEA.

Feed results into Cytoscape.

Look into annotating network, decide which of the three options I should do

## Progress:

The first thing I did was finally fix my Assignment 1 compile bug. I didn't notice it was broken because I was inadvertently using cached code the ENTIRE TIME. It should be fixed now.

I also noticed that I had the wrong image in one of the screenshots for Assignment 2. I guess I was careless and didn't check it properly.

Running GSEA was relatively straightforward, but getting it to send the results to EnrichmentMap from the GSEA app didn't work.
I kept getting errors that a certain file could not be found.
Conversely, trying to load the file from EnrichmentMap also didn't work with the same error.
I tried different versions of the baderlab gmt file to see if the file was broken.
The error strings changed, but the import still did not work correctly.
I eventually fixed the problem by downloading the jar of the latest version from the Github repository and installing it from Cytoscape.

A huge issue for me during this assignment was making sense of what I had to do in Cytoscape, most likely because the app is so huge. I also had a lot of trouble dragging and dropping nodes around to rearrange it so that text did not overlap.

I chose the dark matter analysis in the end because it had the most to do with R coding compared to Cytoscape. I'm not sure if I did it correctly but conceptually it made sense to me.

End time: ~36h elapsed of work trying to figure out what is going on mostly

## Conclusion:

Wrangling unfamiliar pipelines can be challenging even with a tutorial in front of you and the maintainer teaching you how to go through it.

Sometimes, updating a broken app fixes the functionality issues you were struggling with.

Drag and drop using a cursor and keyboard shortcuts in a manner similar to Photoshop might be an outdated user interface mechanism in a world dominated by touchscreen devices.
