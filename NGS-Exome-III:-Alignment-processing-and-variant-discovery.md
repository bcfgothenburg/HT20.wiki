_Course: HT20 Analysis-of-next-generation-sequencing-data (SC00204)_
<hr>

## PCR duplicates

When dealing with variant calling, an important step is to identify possible PCR duplicates, this to remove any bias when we are doing the actual calling, for this use ``MarkDuplicates`` from ``picard`` tools. Once you have your new BAM file, don't forget to index it.

```
java -jar $PICARD_HOME/picard.jar MarkDuplicates
```

Generate some metrics for the most recent BAM files from both samples either with ``$SAMTOOLS_HOME/samtools`` (``flagstat`` and ``idxstats``) or ``$PICARD_HOME/picard.jar`` (``CollectAlignmentSummaryMetrics`` and ``BamIndexStats``). Run ``$MULTIQC_HOME/multiqc`` in the Alignment directory and have a look at the report.

>Q. How many duplicates do the samples have? Which sample has more sequencing reads?

## Variant discovery

The Genome Analysis Toolkit or [GATK](https://software.broadinstitute.org/gatk/) is a software package developed to analyze
next-generation resequencing data, focusing on variant discovery and genotyping.
For the variant calling we will use the ``HaplotypeCaller``, which is an SNP/indel
caller that uses a Bayesian genotype likelihood model to estimate simultaneously
the most likely genotypes and allele frequency in a population of N samples.

Use ``$GATK_HOME/gatk HaplotypeCaller`` with ``--reference $chr11_ref`` and `` --max-alternate-alleles 1`` (besides the required ones).

```
java -jar $GATK_HOME/gatk HaplotypeCaller -h
```

Inspect the VCF  file you just created and get familiar with its information.

>Q. How do you differentiate between a homozygous mutations from an heterozygous? 
How many SNPs do you have in each sample? Are there any
insertions/deletions?

Let's convert the VCF file into a tab delimited file. Use ``VariantsToTable`` from ``$GATK_HOME/gatk``. Add the following Filters:

```
--fields CHROM --fields POS --fields ID --fields REF --fields ALT --fields QUAL --fields FILTER --genotype-fields AC --genotype-fields GT --genotype-fields AD --genotype-fields DP 
```

We will use this file later. Have a look and understand the output.

SNP-callers emit a number of false-positive mutations, as any prediction program. Some of these false-positives can be
detected and rejected by various statistical tests. Filtering or flagging the variant calls
in the VCF file is a useful step to detect such false-positives. For this run GATK's ``VariantFiltration`` using only this filtering expression:

```
--filter-expression "DP < 10.0" --filter-name "LowDP" 
```
These are hard filters that are applied when a variant callset is too small or when training sets are not available. Try to understand the filtering done above. You may find some info at the
beginning of the VCF file.

>Q. How many variants have passed our filtering criteria for both files?

***
### Next: [Exome IV: Variant annotation and filtering](https://github.com/bcfgothenburg/HT20/wiki/NGS-Exome-IV:-Variant-annotation-and-filtering)

### Previous: [Exome II: QC, filtering and mapping](https://github.com/bcfgothenburg/HT20/wiki/NGS-Exome-II:-QC,-filtering-and-mapping)

***
_Developed by Marcela Dávila, 2017._