_Course: HT20 Analysis-of-next-generation-sequencing-data (SC00204)_
<hr>

## PCR duplicates

When dealing with variant calling, an important step is to identify possible PCR duplicates, this to remove any bias when we are doing the actual calling, for this use ``MarkDuplicates`` from ``picard`` tools. Once you have your new BAM file, don't forget to index it.

```
java -jar $PICARD_HOME/picard.jar MarkDuplicates
```

Generate some metrics for the most recent BAM files from both samples either with ``$SAMTOOLS_HOME/samtools`` (``flagstat`` and ``idxstats``) or ``$PICARD_HOME/picard.jar`` (``CollectAlignmentSummaryMetrics`` and ``BamIndexStats``). Run ``$MULTIQC_HOME/multiqc`` in the Alignment directory and have a look at the report.

>Q. How many duplicates do the samples have? Which sample has more sequencing reads?

## Base Quality Score Recalibration (BQSR)

This pre-processing step detects systematic errors made by the sequencing machine when it estimates the accuracy of each base call. Most of the short variant calling tools rely on the base quality score, so it is important to correct these systematic technical errors.

First, we will produce a recalibration file from our input data using the ``BaseRecalibrator`` tool and then we will use it to adjust the base quality scores based using the ``ApplyBQSR`` tool.

So, for the recalibration. If you run:

```
$GATK_HOME/gatk BaseRecalibrator -h
```
You will read that there are four required arguments:

```
--input           BAM/SAM/CRAM file containing reads  This argument must be specified at least once.            
--known-sites     One or more databases of known polymorphic sites used to exclude regions around known
                  polymorphisms from analysis.  This argument must be specified at least once. 
--output          The output recalibration table file to create.
--reference       Reference sequence file.
```

We have the ``--input``, which is our resulting ``BAM`` file after marking the duplicates. Our ``--reference`` is ``$chr11_ref`` and we can just set ``--output`` to ``AS_2.table``. 

The ``--known-sites`` are known SNPs, regions that will be masked out to avoid counting real variants as errors. ``$dbsnp_138`` is a ``VCF`` file containing all SNPs from dbSNP (version 138). To speed up the processing time, generate a file containing only SNPs from ``chr11``, keeping the header of the VCF file. Once you have the file, index it using ``$GATK_HOME/gatk IndexFeatureFile``.

Finally run ``$GATK_HOME/gatk BaseRecalibrator``, name your output ``AS_2.bwa.sort.fix.mkdup.recal.bam``. 

Now let's correct the scores of the sample by running:

```
$GATK_HOME/gatk ApplyBQSR -h
```

To visualize if this process helped our sample, run ``$GATK_HOME/gatk BaseRecalibrator`` again, but now using the resulting ``BAM`` file from the ``ApplyBQSR`` step. Name the output table as ``AS_2_after.table``

Then, generate some graphs by running:

```
$GATK_HOME/gatk AnalyzeCovariates -h
``` 

Use ``--before-report-file`` with the original ``AS_2.table`` and ``--after-report-file`` with the ``AS_2_after.table``.

_Note: since this program uses R, it may be that some libraries are missing. If this is the case, at the prompt, type ``R`` and install the following libraries: <br><br>
 install.packages("gsalib")<br>
 install.packages("gplots")<br><br>
once installed, type ``quit`` to leave ``R``_

>Q. Did the BQSR help? Have a look at the ``pdf`` files generated

## Variant discovery

The Genome Analysis Toolkit or [GATK](https://software.broadinstitute.org/gatk/) is a software package developed to analyze
next-generation resequencing data, focusing on variant discovery and genotyping.
For the variant calling we will use the ``HaplotypeCaller``, which is an SNP/indel
caller that uses a Bayesian genotype likelihood model to estimate simultaneously
the most likely genotypes and allele frequency in a population of N samples.

Use ``$GATK_HOME/gatk HaplotypeCaller`` with ``--reference $chr11_ref`` and `` --max-alternate-alleles 1`` (besides the required ones).

```
$GATK_HOME/gatk HaplotypeCaller -h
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
_Developed by Marcela Dávila, 2017. Revised by Marcela Davila, 2020_