This page holds the code that was used to build each of our databases.

> **NOTE**  
> This is just here to document how these were built, we don't need to run these commands as we can just take the pre-built databases as discussed [here](Getting-our-pre-built-reference-databases) 🙂 

### Page Contents
* [Kraken2/Bracken](Building-the-reference-databases#kraken2bracken)
* [Ganon](Building-the-reference-databases#ganon)
* [Centrifuge](Building-the-reference-databases#centrifuge)

# [Kraken2](https://github.com/DerrickWood/kraken2/wiki/Manual)/[Bracken](https://github.com/jenniferlu717/Bracken#bracken-253-abundance-estimation)
This was initially built on 20-July-2020, and fungi added on 29-July-2020. (Initially built on S1.Xxlarge instance.)

## Creating conda environment

```bash
conda create -y -n kraken2 -c conda-forge -c bioconda -c defaults kraken2=2.0.9beta bracken=2.6.0

conda activate kraken2
```

## Setting up kraken2 standard database 
Following along with [here](https://github.com/DerrickWood/kraken2/wiki/Manual#standard-kraken-2-database).

```bash
mkdir kraken2-standard-db
```

### Downloading and building reference database
This was initially built without fungi, so still detailed below that way, but this is not the optimum way to build this time-wise if doing it new, as this way does the build twice. 

Downloading reference info (note, this also masks low-complexity regions by default):

```bash
kraken2-build --standard --db kraken2-standard-db/ --threads 42
```

**Adding fungi**

Making a copy in case things go south:

```bash
cp -r full-kraken2-standard-db/ full-kraken2-standard-db-plus-fungi/
```

```bash
kraken2-build --download-library fungi --db full-kraken2-standard-db-plus-fungi
```

Need to delete db files for it to build again:

```bash
rm full-kraken2-standard-db-plus-fungi/*.k2d full-kraken2-standard-db-plus-fungi/*kraken full-kraken2-standard-db-plus-fungi/*distrib seqid2taxid.map
```

And building:

```bash
kraken2-build --build --db full-kraken2-standard-db-plus-fungi --threads 42
```

## Setting up Bracken
Roughly following along from [here](https://github.com/jenniferlu717/Bracken#bracken-253-abundance-estimation). 

```bash
bracken-build -d full-kraken2-standard-db-plus-fungi -t 42 -l 150
```

## Clean up
Removing intermediate files (saves a lot of space):

```bash
kraken2-build --clean --db full-kraken2-standard-db-plus-fungi/
```

See [here](Getting-our-pre-built-reference-databases#example-run) for an example `kraken2` and `bracken` run. 

---

# [Ganon](https://github.com/pirovc/ganon#ganon--)
Built on 29-July-2020. (Initially built on S1.Xxlarge instance.)

## Creating conda environment

```bash
conda create -y -n ganon -c conda-forge -c bioconda -c defaults ganon=0.2.3 genome_updater=0.2.2

conda activate ganon
```

## Setting up reference db
### Downloading reference genomes
Generally following their instructions [here](https://github.com/pirovc/ganon#downloading-sequences). Matching what will be in [kraken2's standard db](https://github.com/DerrickWood/kraken2/wiki/Manual#standard-kraken-2-database): bacterial, archaeal, viral, fungi, and human genome (just missing UniVec_core, as I can't find it, but it's tiny and made to capture synthetic sequencing stuff like adapters). 

```bash
genome_updater.sh -g archaea,bacteria,human,viral,fungi -d refseq -l "Complete Genome" -f genomic.fna.gz,assembly_report.txt -o refseq-complete-genomes-arc-bac-human-viral-fungi -b v1 -a -m -u -r -p -t 42
```

### Building reference db

```bash
ganon build --db-prefix ganon-complete-genomes-arc-bac-human-viral-fungi --input-directory refseq-complete-genomes-arc-bac-human-viral-fungi/v1/files/ --input-extension "_genomic.fna.gz" -t 42
```

See [here](Getting-our-pre-built-reference-databases#example-run-1) for an example `ganon` run. 

---

# [Centrifuge](http://www.ccb.jhu.edu/software/centrifuge/manual.shtml)
Built on 29-July-2020. (I had to do it on a server with more RAM than our instances can provide.) 

## Creating conda environment

```bash
  # blast is included for dustmasker
conda create -y -n centrifuge -c conda-forge -c bioconda -c defaults centrifuge=1.0.4_beta blast=2.9.0

conda activate centrifuge
```

## Setting up reference db
### Downloading reference genomes
Generally following their instructions [here](https://ccb.jhu.edu/software/centrifuge/manual.shtml#database-download-and-index-building). Roughly matching what will be in [kraken2's standard db](https://github.com/DerrickWood/kraken2/wiki/Manual#standard-kraken-2-database): bacterial, archaeal, viral, and human genome (same as ganon, just missing UniVec_core, as I can't find it, but it's tiny). 

```bash
centrifuge-download -o taxonomy taxonomy

centrifuge-download -P 42 -o library -m -d "archaea,bacteria,viral,fungi" refseq > seqid2taxid.map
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
cat library/fungi/*.fna >> input-sequences.fna
cat library/bacteria/*.fna >> input-sequences.fna
```

### Building reference db

```bash
centrifuge-build -p 16 --bmax 1342177280 --conversion-table seqid2taxid.map \
                 --taxonomy-tree taxonomy/nodes.dmp --name-table taxonomy/names.dmp \
                 input-sequences.fna centrifuge-complete-genomes-arc-bac-human-viral-fungi
```

### Removing unneeded files

```bash
rm -rf input-sequences.fna library/
```

See [here](Getting-our-pre-built-reference-databases#example-run-2) for an example `centrifuge` run. 
