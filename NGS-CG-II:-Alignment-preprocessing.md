_Course: HT20 Analysis-of-next-generation-sequencing-data (SC00204)_
<hr>

Your analysis will be limited to a small region: ``17:1000000-9000000``, simply because the entire genome would take days to analyze and the important thing is that you learn how to use the algorithms.
You will start with ``bam`` files that were generated according to ``GATK’s`` best practice for variant discovery (tumor and normal ``bam`` files were generated separately).

Tip: Start by running through the analysis for one of the samples, and save all commands to a text file.  Then it will be faster next time since you have saved all commands.

## Check the header information and ReadGroups

As you have learnt earlier the ``picard tool AddOrReplaceReadGroups`` can be used to update the readgroup information. When you want to know what readgroup are in a bamfile you need to use ``samtools``to look at the header rows. -H means you only want to see the header rows. Please `replace sample with HCC1143 or HCC1954 and normal or tumor as appropriate`. Look at all four files.

```
$bin/samtools-1.9/samtools view -H sample.normal.bam | grep '^@RG'

```

Please check this link for an explanation how the read groups are used.
https://gatk.broadinstitute.org/hc/en-us/articles/360035890671-Read-groups

>Q1. What does the LB tag tell you? 

>Q2. Did any of the files have more than one LB tag? 

>Q3. Which tag is used for base quality score recalibration BQSR?

>Q4. What are the names of the SM tag for the four files?

Now look at the top rows and not just the @RG rows.

`$bin/samtools-1.9/samtools view -H sample.normal.bam | head`

>Q5. Which assembly was used for the mapping?

>Q6. How was the file sorted? (SO:)

## Create an index for each bam file

Before we continue, we need to create new index files for all four bam files:

`$bin/samtools-1.9/samtools/index sample.tumor.bam`

Check that you have created index files in your library:

`ls –lrt`

A suffix is a group of letters added to the end of a word. 

>Q7. What is the suffix of your index files?




### Next: [NGS CG III: Variant detection](https://github.com/bcfgothenburg/HT20/wiki/NGS-CG-III:-Variant-detection)

### Previous: [NGS CG I: Intro](https://github.com/bcfgothenburg/HT20/wiki/NGS-CG-I:-Intro)

***

_Revised by Marcela Dávila and Katarina Truvé, 2019._