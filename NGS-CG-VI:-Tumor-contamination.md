_Course: HT20 Analysis of next generation sequencing data (SC00204)_
<hr>

In this part of the exercise we are going to think about how the allele frequency of a mutation affects the analysis. Remember that your sequence data is a mixture of many cells, and that the "allele frequency" in this case is the fraction of cells in your sample that carry the mutation.

We have analysed the whole genome (all chromosomes) for the two samples for you (``HCC1143`` and ``HCC1954``), but in addition to the normal and the tumor we have included four known mixtures of normal and tumor DNA. All 6 samples are present in the same ``vcf`` files. 

### Data

Create symbolic links to the filtered somatic mutations and the filtered somatic mutations annotated with ``Annovar`` input files:

```
ln -s $data/wgs/HCC1143.final.vcf HCC1143.final.vcf
ln -s $data/wgs/HCC1954.final.vcf HCC1954.final.vcf
ln -s $data/wgs/HCC1143.avinput.variant_function HCC1143.avinput.variant_function
ln -s $data/wgs/HCC1143.avinput.exonic_variant_function HCC1143.avinput.exonic_variant_function
ln -s $data/wgs/HCC1954.avinput.variant_function HCC1954.avinput.variant_function
ln -s $data/wgs/HCC1954.avinput.exonic_variant_function HCC1954.avinput.exonic_variant_function
```

The names of the samples in the ``vcf`` files reflect the fraction of normal and tumor DNA in the samples. Check the sample names by looking in the header line of the ``final.vcf`` file

`grep -v "##" HCC1954.final.vcf | head -1`

>Q16. How many likely somatic mutations were detected in the two tumor genomes (HCC1143 and HCC1954)? (wc sampled.final.vcf)

>Q17. Are our ``TP53`` mutations present across the different fractions of normal and tumor DNA? (use grep position)

Now let's look at the distribution of alternative allele frequencies over all detected mutations, and see how it is affected by normal contamination in the tumor sample. In this situation, the alternative allele frequency is defined as:

```
alt allele frequency = (number of reads supporting the alternative allele)/(number of total reads)
```
```
This step is optional. We will provide you with the output from the script below
Use the python script ``vcf2freq.py`` available in ``$scripts_dir`` to plot the distribution of alternative allele frequencies for all mutations in the six samples. The script generates a ``pdf`` file with plots of alternative allele frequency distributions for all samples in the input ``vcf``, both in the form of box plots and as histograms. ``vcf2freq.py`` is started like this:

```
$scripts_dir/vcf2freq.py sampleid.final.vcf out
```
Where:
* ``sampleid`` is ``HCC1143`` or ``HCC1954`` and 
* ``out`` is the root name of the output .pdf file.
```

>Q25. What are the median allele frequencies (approximately) in the different subsamples?

>Q26. Why do you think that the median alternative allele frequency in the undiluted tumor sample (sampleid_tumor) is lower than 0.5? There are multiple possible answers, but please discuss possible scenarios.

>Q27. Do the distributions of alternative allele frequencies in the different samples fit with the proportions of tumor and normal DNA in the samples?

>Q28. If the allele frequency of an alternate allele is low, it is harder to detect. Discuss why it could be important to detect the low frequency alleles? and what could be done to increase the power to detect these variants. 


***
### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT20/wiki/Analysis-of-next-generation-sequencing-data)

### Previous: [NGS CG IV: Visualization](https://github.com/bcfgothenburg/HT20/wiki/NGS-CG-IV:-Visualization)

***
_Revised by Marcela Dávila and Katarina Truvé, 2019._



