The WAT3R pipeline generates multiple plots useful for QC inspection and results interpretation. Next, we give a detailed description of the created graphs. 

## WAT3R plots

The `wat3r` command generates two plots that can help to set adequate QC thresholds. 

- *QCplots_preFiltering.pdf*: the first page shows a scatterplot comparing the number of masked bases (Ns) per read vs the average qscore per read. 
The second page shows the distribution of average qscore per read. In both cases, hhe red line indicates the default qscore cut-off (25). 

![prefilter](https://user-images.githubusercontent.com/62877948/160388383-827c7a30-7c42-4ded-8d23-2407ce68fcff.png)

- *QCplots_clusters.pdf* is a visualization of the clustering of TCR sequences with same BC and UMI. It shows the proportion of reads assigned to the most highly ranked TCR cluster (x) vs. the ratio of the reads in the first over the second ranked TCR cluster (y). Color scale indicates the number of reads per BC-UMI. The number in the subtitle shows the proportion of reads that is maintained with the default quality thresholds, indicated by the red lines. These thresholds can be changed with the `-p` and `-r` parameters in the `downstream` command.

<img width="835" alt="clusters" src="https://user-images.githubusercontent.com/62877948/160389964-fb54af7a-3b6a-4132-ad2f-901eaf49871b.png">


## Downstream plots

After running `downstream`, two alternative scenarios can occur. 
If the user did not provide a .txt file with cell barcode annotations, only two plots will be generated.

- *db_histograms.pdf* shows a histogram with the distribution of read counts (>=3) per consensus sequence, and a histogram of the error rate per consensus sequence.

<img width="960" alt="db_histograms" src="https://user-images.githubusercontent.com/62877948/160435930-5e28f985-32df-4fce-9ac1-1abb519d78d3.png">

- *ReadPercentage_FilteringSteps.pdf* shows the percentage of reads remaining after each filtering step.

![read_percentage](https://user-images.githubusercontent.com/62877948/160436184-6aaf6a30-2f22-4589-b982-4c6b90a94bbb.png)

