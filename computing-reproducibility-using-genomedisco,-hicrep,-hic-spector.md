Let's walk through an example where we compute reproducibility using multiple methods. At the end of it, you will obtain a file that contains reproducibility computed using genome disco, hicrep and hic-spector. That way, you can inspect all three scores to get a complete picture.

For your reference, we have included a script that contains all the steps performed here.  Feel free to modify that script for your needs.

You will need the following:

- **Samples File**. A file describing your samples. It should contain two columns: sample name ( a unique name for each sample) and the file corresponding to the sample. 
- **Comparisons File**. A file describing your comparisons.  it should contain two columns:  the sample name for the first and second sample that you want to compare

