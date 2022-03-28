Here we give a description of the multiple arguments included in the `wat3r` and `downstream` commands, some of which can be tuned by the user, in order to perform the optimal analysis for a certain dataset.

## wat3r

| Option        | Description           | Default value  |
|:------------- |:------------- |:----- |
| -h | Print help | |
| -b | Required argument. Cell barcode and UMI fastq.gz file, with full path and name | |
| -t | Required argument. TCR sequences fastq.gz file, with full path and name | |
| -d | Root directory for the analysis | Current working directory |
| -c | Skip barcode correction. When this argument is added, wat3r will skip this step of the pipeline | |
| -u | Skip UMI correction. When this argument is added, wat3r will skip this step of the pipeline | |
| -B | Cell barcode length. Barcode must be placed previous to UMI | 16 |
| -U | UMI length. UMI must be placed after barcode | 12 |
| -l | Optional txt.gz file with list of allowed barcodes for correction | 10x 3' v3 list |
| -q | Low threshold for averaged read quality score  | 25 |
| -i | Low identity threshold for TCR sequences clustering | 0.9 |
| -e | High threshold for error rate (rate of mismatches from consensus) when building consensus | 0.5 |
| -g | High threshold for gap frequency per position when building consensus | 0.5 |
| -o | Organism used for V(D)J alignment.The ones included with the installed IMGT references are mouse, human and rhesus_monkey | human |
| -p | Number of processors | 1 |

## downstream

 Option        | Description           | Default value  |
|:------------- |:------------- |:----- |
| -h | Print help | |
| -u | Table of UMI alignments created with wat3r, originally created as ./wat3r/sample_igblast_db-pass.tsv | |
| -c | Table of cluster metrics created with wat3r, originally created as ./wat3r/QC/BC_UMI_cluster_metrics.txt | |
| -B | Cell barcode length. Barcode must be placed previous to UMI | 16 |
| -U | UMI length. UMI must be placed after barcode | 12 |
| -f | Table of filtered reads created with wat3r, originally created as ./wat3r/wat3rMetrics.txt | |
| -s | Table of stats created with wat3r, originally created as ./wat3r/stats.log | |
| -n | Sample name | mysample |
| -a | Optional .txt file containing the paired scRNA-seq barcodes and corresponding annotations, with full path and name | FALSE | 
| -p | Low threshold for proportion covered by TCR sequences most abundant cluster | 0.5 |
| -r | Low threshold for log ratio between the TCR sequences first and second most abundant clusters | 1 |
| -d | Root directory for the analysis | Current working directory |
