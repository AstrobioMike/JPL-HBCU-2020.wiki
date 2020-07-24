One way we can install the programs we are going to be using is with the glorious package and environment manager [conda](https://conda.io/docs/). If you're new to conda, I recommend going through the introduction to conda page on my site [here](https://astrobiomike.github.io/unix/conda-intro) 🙂

---

## [Kraken2](https://github.com/DerrickWood/kraken2/wiki/Manual)/[Bracken](https://github.com/jenniferlu717/Bracken#bracken-253-abundance-estimation)

```bash
conda create -y -n kraken2 -c conda-forge -c bioconda -c defaults kraken2=2.0.9beta bracken=2.6.0
```

Then we can enter the environment with:

```bash
conda activate kraken2
```

And exit it with:

```bash
conda deactivate
```

---

## [Ganon](https://github.com/pirovc/ganon#ganon--)

```bash
conda create -y -n ganon -c conda-forge -c bioconda -c defaults ganon=0.2.3 genome_updater=0.2.2
```

Then we can enter the environment with:

```bash
conda activate ganon
```

And exit it with:

```bash
conda deactivate
```

---

## [Centrifuge](http://www.ccb.jhu.edu/software/centrifuge/manual.shtml)

```bash
conda create -y -n centrifuge -c conda-forge -c bioconda -c defaults centrifuge=1.0.4_beta blast=2.9.0
```

Then we can enter the environment with:

```bash
conda activate centrifuge
```

And exit it with:

```bash
conda deactivate
```
