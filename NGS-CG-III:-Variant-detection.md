_Course: HT20 Analysis of next generation sequencing data (SC00204)_
<hr>

``"MuTect2`` is a somatic variant caller that uses local assembly and realignment to detect SNVs and indels. Mutect2 is based on several probabilistic models for genotyping and filtering that work well with and without a matched normal sample and for all sequencing depths" according to this article: https://www.biorxiv.org/content/biorxiv/early/2019/12/02/861054.full.pdf

To get help and learn about input options, type:

```
$GATK_HOME/gatk MuTect2 --help
```

You should run ``MuTect2`` with the following options, and use ``nohup`` to run it in the background:
The below commands takes ≈ 5  minutes to run. Time for a cup of coffee? Please write everything in one line. Here separated to be easier to read:


```
nohup $GATK_HOME/gatk MuTect2 \
   -R $bundle/human_g1k_v37.fasta \
   -I:sample.tumor.bam \
   -I:sample.normal.bam \
   --intervals 17:1000000-9000000  \
   -normal "SM_tag" (change to appropriate SM tag here)
   -o sampleid.mutect.vcf
```

Where:

* ``sampleid`` and `sample` should be replaced with ``HCC1143`` or ``HCC1954``

The output file ``sampleid.mutect.vcf`` will contain all potential SNVs in ``vcf`` format. Have a look and check the different ``FILTERS`` that ``Mutect2`` applies when detecting SNVs (you will be referring to them later). Remember that a ``vcf`` file contains meta information in lines starting with ``##``, a header line starting with ``#CHROM``, and data lines containing the genetic variants. A detailed description of the VCF format can be found [here](http://samtools.github.io/hts-specs/VCFv4.2.pdf).

>Q8. What columns do the header line of your ``sampleid.mutect.vcf`` file contain? (the one starting with #CHROM)

>Q9. Where in the ``sampleid.mutect.vcf`` file can you find information about the number of reads supporting each allele of specific SNV in a specific sample?

### Filter the detected mutations

Now you have to make a second step and filter the variants. ``MuTect2`` filters to remove false positives such as likely sequencing errors, and the germline variants of the sample. Potential somatic SNVs will be detected and annotated as ``PASS``.

```
gatk --java-options "-Xmx4g" FilterMutectCalls 
-V sampleid.somatic.vcf.gz 
-O sampleid.filtered.somatic.vcf.gz 
-R $bundle/human_g1k_v37.fasta
```
* ``sampleid`` should be replaced with ``HCC1143`` or ``HCC1954``

Note gatk can be run one both zipped and unzipped files.
If you ran on zipped files, now gunzip before proceeding.

>Q10. How many unfiltered SNVs were detected by ``MuTect2``? (wc sampleid.filtered.somatic.vcf)

Extract the likely somatic variants from ``sampleid.filtered.somatic.vcf`` calls and save them in a file. 

`grep PASS sampleid.filtered.somatic.vcf > PASS.sampleid.filtered.somatic.vcf`

>Q11. How many SNVs were judged to be somatic?

look at the variants: 

`more PASS.sampleid.filtered.somatic.vcf`

>Q12. Can you see any INDELS detected to be somatic? If so, how many?

>Q13. What kind of information do think would be good to add to the file?

 

***
### Next: [NGS CG V: Variant annotation and filtering](https://github.com/bcfgothenburg/HT20/wiki/NGS-CG-V:-Variant-annotation-and-filtering)
### Previous: [NGS CG II: Alignment preprocessing](https://github.com/bcfgothenburg/HT20/wiki/NGS-CG-II:-Alignment-preprocessing)
***
_Revised by Marcela Dávila and Katarina Truvé, 2019._