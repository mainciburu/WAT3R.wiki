The WAT3R pipeline generates multiple plots useful for QC inspection and results interpretation. Next, we give a detailed description of the created graphs. 

## WAT3R plots

The `wat3r` command generates two plots that can help to set adequate QC thresholds. 

- *QCplots_preFiltering.pdf*: the first page shows a scatterplot comparing the number of masked bases (Ns) per read vs the average qscore per read. 
The second page shows the distribution of average qscore per read. In both cases, hhe red line indicates the default qscore cut-off (25). 

![prefilter](https://user-images.githubusercontent.com/62877948/160388383-827c7a30-7c42-4ded-8d23-2407ce68fcff.png)

- *QCplots_clusters.pdf* is a visualization of the clustering of TCR sequences with same BC and UMI. It shows the proportion of reads assigned to the most highly ranked TCR cluster (x) vs. the ratio of the reads in the first over the second ranked TCR cluster (y). Color scale indicates the number of reads per BC-UMI. The number in the subtitle shows the proportion of reads that is maintained with the default quality thresholds, indicated by the red lines. These thresholds can be changed with the `-p` and `-r` parameters in the `downstream` command.

<img width="835" alt="clusters" src="https://user-images.githubusercontent.com/62877948/160389964-fb54af7a-3b6a-4132-ad2f-901eaf49871b.png">

