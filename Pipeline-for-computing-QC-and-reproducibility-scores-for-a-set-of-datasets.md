Overview
===

Given a set of datasets, you will learn how to compute the quality of each dataset and how to compute the reproducibility of pairs of datasets.

At the end you will obtain 2 files:
- QC stats (QuASAR-QC)
- Reproducibility stats (GenomeDISCO, HiCRep, HiC-Spector, QuASAR-Rep)

Quick start
======
coming

Installation
======
You will need R (>= 3.4). You can download it here: https://www.r-project.org/

``` 
wget https://cran.cnr.berkeley.edu/src/base/R-3/R-3.4.1.tar.gz
tar -zxvf R-3.4.1.tar.gz
cd R-3.4.1
./configure
make
```

**HiCRep**

Follow instructions to install from http://github.com/qunhualilab/hicrep

**HiC-Spector**

*hic-spector*

```git clone http://github.com/gersteinlab/HiC-spector```

*genomedisco*

```git clone http://github.com/kundajelab/genomedisco```




From before
======








Let's walk through an example where we compute reproducibility using multiple methods. At the end of it, you will obtain a file that contains reproducibility computed using genome disco, hicrep and hic-spector. That way, you can inspect all three scores to get a complete picture.

The code used here is in: https://github.com/kundajelab/genomedisco/tree/master/paper_analysis/2017-02-05/all_methods

For your reference, we have included a script that contains all the steps performed here (https://github.com/kundajelab/genomedisco/blob/master/paper_analysis/2017-02-05/all_methods/example.sh).  Feel free to modify that script for your needs.

Setting up 
===

To be able to run this example, make sure you have all required software.

*hicrep*

Follow instructions to install from https://github.com/MonkeyLB/hicrep

*hic-spector*

```git clone http://github.com/gersteinlab/HiC-spector```

*genomedisco*

```git clone http://github.com/kundajelab/genomedisco```

Input files
===

- **Samples File**. A file describing your samples. It should contain two columns: sample name ( a unique name for each sample) and the file corresponding to the sample. An example is https://github.com/kundajelab/genomedisco/blob/master/paper_analysis/2017-02-05/all_methods/example_samples.txt
```
HIC001	/srv/gsfs0/projects/snyder/oursu/software/git/public_genomedisco/genomedisco/paper_analysis/2017-02-05/all_methods/HIC001.res40000.gz
HIC002	/srv/gsfs0/projects/snyder/oursu/software/git/public_genomedisco/genomedisco/paper_analysis/2017-02-05/all_methods/HIC002.res40000.gz
HIC050	/srv/gsfs0/projects/snyder/oursu/software/git/public_genomedisco/genomedisco/paper_analysis/2017-02-05/all_methods/HIC050.res40000.gz
```
- **Comparisons File**. A file describing your comparisons.  it should contain two columns:  the sample name for the first and second sample that you want to compare



Pipeline for GenomeDISCO, HiCRep, HiC Spector, QuASAR Rep, QuASAR QC)

