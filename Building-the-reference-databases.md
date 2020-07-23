This page holds the code that was used to build each of our databases.

### Page Contents
* [Kraken2/Bracken](Building-the-reference-databases#kraken2bracken)
* [Ganon](Building-the-reference-databases#ganon)
* [Centrifuge](Building-the-reference-databases#centrifuge)

# [Kraken2](https://github.com/DerrickWood/kraken2/wiki/Manual)/[Bracken](https://github.com/jenniferlu717/Bracken#bracken-253-abundance-estimation)
This was built on 20-July-2020. It took about 6 hours to set up as run below. (Initially built on S1.Xxlarge instance.)

## Creating conda environment

```bash
conda create -n kraken2 -c conda-forge -c bioconda -c defaults kraken2 bracken

conda activate kraken2
```

## Setting up kraken2 standard database 
Following along with [here](https://github.com/DerrickWood/kraken2/wiki/Manual#standard-kraken-2-database).

```bash
mkdir kraken2-standard-db
```

### Downloading and building reference database
Downloading reference info (note, this also masks low-complexity regions by default):

```bash
kraken2-build --standard --db kraken2-standard-db/ --threads 42
```

## Setting up Bracken
Roughly following along from [here](https://github.com/jenniferlu717/Bracken#bracken-253-abundance-estimation). 

```bash
bracken-build -d kraken2-standard-db -t 42 -l 150
```

## Clean up
Removing intermediate files (saves a lot of space):

```bash
kraken2-build --clean --db kraken2-standard-db/
```

## Example run

Getting tiny example data:

```bash
curl -L -o sample-1.fq.gz https://ndownloader.figshare.com/files/23237460
```

### Kraken2
Running classification:

```bash
kraken2 --db kraken2-standard-db/ --threads 6 \
        --output sample-1-kraken2-out.txt --report sample-1-kraken2-report.txt \
        sample-1.fq.gz
```

### Bracken

```bash
bracken -r 150 -d kraken2-standard-db/ -i sample-1-kraken2-report.txt \
        -o sample-1-bracken-out.tsv
```

---

# [Ganon](https://github.com/pirovc/ganon#ganon--)
Built on 20-July-2020. Took about 5 hours as run below. (Initially built on S1.Xxlarge instance.)

## Creating conda environment

```bash
conda create -n ganon -c conda-forge -c bioconda -c defaults ganon genome_updater

conda activate ganon
```

## Setting up reference db
### Downloading reference genomes
Generally following their instructions [here](https://github.com/pirovc/ganon#downloading-sequences). Roughly matching what will be in [kraken2's standard db](https://github.com/DerrickWood/kraken2/wiki/Manual#standard-kraken-2-database): bacterial, archaeal, viral, and human genome (just missing UniVec_core, as I can't find it, but it's tiny). 

```bash
genome_updater.sh -g archaea,bacteria,human,viral -d refseq -l "Complete Genome" -f genomic.fna.gz,assembly_report.txt -o refseq-complete-genomes-arc-bac-human-viral -b v1 -a -m -u -r -p -t 42
```

### Building reference db

```bash
ganon build --db-prefix ganon-complete-genomes-arc-bac-human-viral --input-directory refseq-complete-genomes-arc-bac-human-viral/v1/files/ --input-extension "_genomic.fna.gz" -t 44
```

## Example run

Getting tiny example data:

```bash
curl -L -o sample-1.fq.gz https://ndownloader.figshare.com/files/23237460
```

### ganon
Running classification:

```bash
ganon classify --db-prefix ganon-complete-genomes-arc-bac-human-viral \
               --single-reads sample-1.fq.gz \
               -t 6 -o sample-1-ganon-out
```

Can filter/modify report with this command:

```bash
ganon report --db-prefix ganon-complete-genomes-arc-bac-human-viral \
             --rep-file sample-1-ganon-out.rep \
             --min-matches-perc 50 --ranks species \
             --output-report sample-1-ganon-out-min-match-50-species.tre
```

---

# [Centrifuge](http://www.ccb.jhu.edu/software/centrifuge/manual.shtml)
Built on 22-July-2020. This took about 24 hours as run below. I had to move do it on a server with more RAM than our instances can provide.

## Creating conda environment

```bash
  # blast is included for dustmasker
conda create -n centrifuge -c conda-forge -c bioconda -c defaults centrifuge blast

conda activate centrifuge
```

## Setting up reference db
### Downloading reference genomes
Generally following their instructions [here](https://ccb.jhu.edu/software/centrifuge/manual.shtml#database-download-and-index-building). Roughly matching what will be in [kraken2's standard db](https://github.com/DerrickWood/kraken2/wiki/Manual#standard-kraken-2-database): bacterial, archaeal, viral, and human genome (same as ganon, just missing UniVec_core, as I can't find it, but it's tiny). 

```bash
centrifuge-download -o taxonomy taxonomy

centrifuge-download -P 42 -o library -m -d "archaea,bacteria,viral" refseq > seqid2taxid.map
```

Adding human:
```bash
centrifuge-download -o library -d "vertebrate_mammalian" -a "Chromosome" -t 9606 -c 'reference genome' refseq >> seqid2taxid.map
```

Catting sequences together:
```bash
cat library/archaea/*.fna > input-sequences.fna
cat library/vertebrate_mammalian/*.fna >> input-sequences.fna
cat library/viral/*.fna >> input-sequences.fna
cat library/bacteria/*.fna >> input-sequences.fna
```

### Building reference db

```bash
centrifuge-build -p 50 --conversion-table seqid2taxid.map \
                 --taxonomy-tree taxonomy/nodes.dmp --name-table taxonomy/names.dmp \
                 input-sequences.fna centrifuge
```

### Removing unneeded files

```bash
rm -rf input-sequences.fna library/
```

## Example run

Getting tiny example data:

```bash
curl -L -o sample-1.fq.gz https://ndownloader.figshare.com/files/23237460
```

### centrifuge
Running classification (db hasn't finished yet):

```bash

```

