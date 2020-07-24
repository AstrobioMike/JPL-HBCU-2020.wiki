The databases can take a day or more in some cases to build, so we built them beforehand (code in links below). Before downloading these with the commands below, we want to have added our additional storage volume as laid out [here](Managing-and-accessing-our-cloud-computers#adding-additional-storage). 

# Finding our additional storage drive location
As detailed [here](Managing-and-accessing-our-cloud-computers#adding-additional-storage), after adding our additional storage, if we run `ls /` we should see our additional drive listed as something like `vol_a`, `vol_b`, or `vol_c`. We want to be in that location when running the copying commands below, e.g.:

```bash
cd /vol_b/
```

# Copying over and unpacking the databases
You only need to take the one your group is working on, unless you want to play with more 🙂

## Kraken2/Bracken
This one was assembled as detailed [here](Building-the-reference-databases#kraken2bracken). It is ~35 GB compressed and ~XX GB when fully unpacked. It can be downloaded from one of my instances with the following command (the password is the same as we've been using):

```bash
scp astrobio@149.165.170.83:/vol_b/kraken2-standard-db.tar.gz .
```

And we can unpack it with:

```bash
tar -xzvf kraken2-standard-db.tar.gz
```

## Ganon
This one was assembled as detailed [here](Building-the-reference-databases#ganon). It is ~61 GB compressed and ~XX GB when fully unpacked. It can be downloaded from one of my instances with the following command (the password is the same as we've been using):

```bash
scp astrobio@149.165.170.83:/vol_b/ganon-db.tar.gz .
```

And we can unpack it with:

```bash
tar -xzvf ganon-db.tar.gz
```

## Centrifuge
This one was attempted to be assembled as detailed [here](Building-the-reference-databases#centrifuge), but it failed as noted and haven't been able to iron it out yet. This instead uses their pre-built version from the right side of their page [here](http://www.ccb.jhu.edu/software/centrifuge/). Compressed it is ~8 GB, fully unpacked it is ~XX GB. It can be downloaded from one of my instances with the following command (the password is the same as we've been using):

```bash
scp astrobio@149.165.170.83:/vol_b/centrifuge-db.tar.gz .
```

And we can unpack it with:

```bash
tar -xzvf centrifuge-db.tar.gz
```
