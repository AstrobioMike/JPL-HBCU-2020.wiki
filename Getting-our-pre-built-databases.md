The databases can take a day or more in some cases to build, so we built them beforehand as detailed in links below. Assuming we have added the additional storage volume as laid out [here](Managing-and-accessing-our-cloud-computers#adding-additional-storage), this page has the commands for pulling the pre-built databases to our additional storage. 

# Finding our additional storage drive location
On our instance, if we run `ls /` we should see our additional drive listed as something like `vol_a`, `vol_b`, or `vol_c`. We want to be in that location when running the copying commands below, e.g.:

```bash
cd /vol_b/
```

# Copying over and unpacking the databases
You only need to take the one your group is working on, unless you want to play with more 🙂

## Kraken2/Bracken
This one was assembled as detailed [here](https://hackmd.io/@astrobiomike/kraken2-bracken-standard-build). It is ~35 GB compressed and XX GB when fully unpacked. It can be downloaded from one of my instances with the following command (the password is the same as we've been using):

```bash
scp astrobio@149.165.156.214:/vol_b/kraken2-standard-db.tar.gz .
```

And we can unpack it with:

```bash
tar -xzvf kraken2-standard-db.tar.gz
```

## Ganon
This one was assembled as detailed [here](https://hackmd.io/@astrobiomike/ganon-standard-build). It is ~61 GB compressed and XX GB when fully unpacked. It can be downloaded from one of my instances with the following command (the password is the same as we've been using):

```bash
scp astrobio@149.165.156.214:/vol_b/ganon-db.tar.gz .
```

And we can unpack it with:

```bash
tar -xzvf ganon-db.tar.gz
```

## Centrifuge
This one was assembled as detailed [here](https://hackmd.io/@astrobiomike/centrifuge-build). It is XX GB compressed and XX GB when fully unpacked. It can be downloaded from one of my instances with the following command (the password is the same as we've been using):

```bash
# scp astrobio@149.165.156.214:/vol_b/centrifuge-db.tar.gz .
```

And we can unpack it with:

```bash
# tar -xzvf centrifuge-db.tar.gz
```
