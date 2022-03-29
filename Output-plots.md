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
If the user does not provide a .txt file with cell barcode annotations, only two plots are generated.

- *db_histograms.pdf* shows a histogram with the distribution of read counts (>=3) per consensus sequence, and a histogram of the error rate per consensus sequence.

<img width="960" alt="db_histograms" src="https://user-images.githubusercontent.com/62877948/160435930-5e28f985-32df-4fce-9ac1-1abb519d78d3.png">

- *ReadPercentage_FilteringSteps.pdf* shows the percentage of reads remaining after each filtering step.

![read_percentage](https://user-images.githubusercontent.com/62877948/160436184-6aaf6a30-2f22-4589-b982-4c6b90a94bbb.png)

On the other hand, if the users provides the list of cell annotations, `downstream` outputs several additional plots.

- *CDR3_UMIcount_distribution.pdf*  shows a histogram of the number of unique UMI (UMI counts) assigned to TRA and TRB CDR3 sequences. Frequencies are independently counted for barcodes overlapping or not with the scRNAseq dataset.

<img width="857" alt="CDR3_umicounts" src="https://user-images.githubusercontent.com/62877948/160438480-804f5ad9-b286-4186-853c-9b1eb5b99a83.png">

- *scRNAseq_TCRrecovery_proportions.pdf* is a set of barplots depictiong the proportion of each cell annotation for which TRA and/or TRB genes were detected.

<img width="570" alt="tcr_recovery" src="https://user-images.githubusercontent.com/62877948/160439326-8ed1f1c1-6512-4484-90d9-92c7bd9d8bfe.png">

- *valid_reads.pdf* shows the total number of reads that are assigned to TRA and TRB genes and selected for the final results, separated by cell annotation.

<img width="834" alt="valid_reads" src="https://user-images.githubusercontent.com/62877948/160440161-658ecd5c-7609-4447-9df7-691def129e21.png">

- *CDR3_clones_heatmap.pdf* is a heatmap depicting the number of cells matching specific pairs of TRA and TRB CDR3 sequences.

![clones_heatmap](https://user-images.githubusercontent.com/62877948/160622606-5e06e3d7-2cb0-4325-9b66-6beda9fa1b7b.png)


- *TRB_TRA_correspondence.pdf* shows individual cell correspondence between TRA and TRB CDR3 sequences, together with cell annotation.

![tra_trb_correspondance](https://user-images.githubusercontent.com/62877948/160622324-3dff1b98-cb5f-4a02-864a-6d03efabbcc1.png)


- *TRA_TRB_clone_size.pdf* is a set of plots showing the ranking of clone sizes for both TRA and TRB, expressed in total cell number and normalized cell number (i.e. % of the total cell number with TRA or TRB that belong to a clone).

<img width="813" alt="tra_trb_clone_size" src="https://user-images.githubusercontent.com/62877948/160572923-d416ea1f-9553-44ff-8cca-e4623b7f45e5.png">

- *trb_top_clones.pdf* represents the size and cell composition of the 50 biggest clones, using the TRB CDR3 sequences. Size is measured as total cell number.

![trb_top_clones](https://user-images.githubusercontent.com/62877948/160620900-40af6a85-9730-4025-8f4f-742a1074e622.png)


- *trb_top_clones_norm.pdf* shows the size and cell composition of the 50 biggest clones, using the TRB CDR3 sequences. Size is measured as normalized cell number.

![trb_top_clones_norm](https://user-images.githubusercontent.com/62877948/160620862-cd24da58-aa7e-4e3f-99db-0d1350c59664.png)


- *TRB_clone_size_celltype.pdf* is a scatter plot repressenting the size of the clone to which each of the annotated cells belongs, separated by annotation.

![trb_clones_size](https://user-images.githubusercontent.com/62877948/160620828-ff69b0d5-d773-41dc-9797-3cff63f2de03.png)


- *TRB_distance_heatmap.pdf* shows a heatmap with the Hamming distance between the TRB CDR3 sequences from the 50 biggest clones.

<img width="541" alt="trb_distance_heatmap" src="https://user-images.githubusercontent.com/62877948/160573554-04d84b95-961e-4722-8067-b045311a644c.png">

