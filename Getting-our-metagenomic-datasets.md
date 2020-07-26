We will be working with 8 sample datasets of metagenomic reads. Illumina sequencing is often done as [paired-end sequencing](https://www.illumina.com/science/technology/next-generation-sequencing/plan-experiments/paired-end-vs-single-read.html), which is the case for these datasets. This means there is a "forward" and "reverse" read file for each sample (commonly designated as "R1" and "R2" as below). So there are in total 16 files for our 8 samples. Additionally, the files also have "trimmed" in their names because the initial "raw" sequencing files have been processed with a tool called [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic) which performs trimming and filtering of reads based on their quality scores.

## Downloading samples
These can be downloaded to our instances and unpacked with the following commands (they are ~5 GB in total):

```bash
curl -L -o metagenomic-read-files.tar.gz https://ndownloader.figshare.com/files/24079451

tar -xzvf metagenomic-read-files.tar.gz
```

## Sample info
|Sample|Associated files|
|:----|:----:|
|**Sample 1**|sample1_R1_trimmed.fastq.gz<br>sample1_R2_trimmed.fastq.gz|
|**Sample 2**|sample2_R1_trimmed.fastq.gz<br>sample2_R2_trimmed.fastq.gz|
|**Sample 3**|sample3_R1_trimmed.fastq.gz<br>sample3_R2_trimmed.fastq.gz|
|**Sample 4**|sample4_R1_trimmed.fastq.gz<br>sample4_R2_trimmed.fastq.gz|
|**Sample 5**|sample5_R1_trimmed.fastq.gz<br>sample5_R2_trimmed.fastq.gz|
|**Sample 6**|sample6_R1_trimmed.fastq.gz<br>sample6_R2_trimmed.fastq.gz|
|**Sample 7**|sample7_R1_trimmed.fastq.gz<br>sample7_R2_trimmed.fastq.gz|
|**Sample 8**|sample8_R1_trimmed.fastq.gz<br>sample8_R2_trimmed.fastq.gz|

