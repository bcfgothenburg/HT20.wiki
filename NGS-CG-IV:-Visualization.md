_Course: HT20 Analysis of next generation sequencing data (SC00204)_
<hr>

You should now use ``IGV`` to visualize a few of the somatic mutations. To make the visualization in IGV faster, please copy the data files to your local computer and run IGV there. From a terminal in your local computer, use ``scp <origin> <destination>``, for the following files:

* sampleid.filtered.somatic.vcf
* sampleid.normal.bam 
* sampleid.normal.bai 
* sampleid.tumor.bam 
* sampleid.tumor.bai 


Open IGV on your local computer. 
Check that the assembly Human hg19 is selected. Then in the menu choose File and "Load from File". Load the tumor and normal bam files and the vcf-file (sampleid.mutect.somatic.vcf), for one sample at the time. You can type TP53 in the search box and then press GO. Identify the position for your candidate TP53 variants. 

By hoovering the mouse over a mutation or clicking you can see the number of alternative alleles in the normal and tumor samples respectively (this is done by hoovering on the row that corresponds to the sampleid.normal and sampleid.tumor respectively). Note down the numbers and then look at the corresponding mutation in the vcf file using this command:

```
grep 'position' sampleid.filtered.somatic.vcf
```
>Q22. What are the numbers of the alternative allele? Does the information in the VCF file correspond to what you see in IGV?

>Q23. What is the allele frequency of the alternative allele in the tumor sample of the TP53 mutation? 

Zoom in one or some of the filtered mutations (transparent color in IGV). Click on it. Read the tag why it was filtered out.

>Q24. Give examples of what reasons you can find why these filtered mutations were not flagged as PASS! 

Now, let's look at the effect of normal contamination.
***
### Next: [NGS CG VI: Tumor contamination](https://github.com/bcfgothenburg/HT20/wiki/NGS-CG-VI:-Tumor-contamination)
### Previous: [NGS CG V: Variant annotation and filtering](https://github.com/bcfgothenburg/HT20/wiki/NGS-CG-V:-Variant-annotation-and-filtering)
***

_Revised by Marcela Dávila and Katarina Truvé, 2019._