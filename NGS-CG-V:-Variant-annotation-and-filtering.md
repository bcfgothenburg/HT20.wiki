_Course: HT20 Analysis of next generation sequencing data (SC00204)_
<hr>

``Annovar`` is distributed as a set of perl scripts and data files. Use ``table_annovar.pl`` to link the somatic variants detected in your sample to genes in the ``refGene`` database, mutations in the ``Cosmic70`` database and mutations in the ``Exac03`` database and some programs for prediction of effect of the variant. If you start the script without input parameters like this:

```
$ANNOVAR_HOME/table_annovar.pl 
```

you will be provided with help on how to use the script. First we convert the vcf file to annovar format which makes it easier to read. 

```
$ANNOVAR_HOME/convert2annovar.pl -format vcf4 -allsample -withfreq PASS.sampleid.filtered.somatic.vcf > PASS.sampleid.filtered.somatic.avinput
```
As before, remember to exchange sampleid with the correct name.

Then use the following command to annotate your ``.avinput`` file:

```
$ANNOVAR_HOME/table_annovar.pl -buildver hg19 \
   PASS.sampleid.filtered.somatic.avinput \
   -out sampleid \
   -protocol refGene,exac03,cosmic70,ljb26_all,clinvar_20200316 \
   -operation g,f,f,f,f \
   -nastring . \
   -otherinfo \
   $ANNOVAR_HOME/humandb/
```

Where:

* ``sampleid`` should be replaced with ``HCC1143`` or ``HCC1954``
* The path to ``$ANNOVAR_HOME/humandb/`` should be provided in the command since that directory contains all data files used for annotation.
* -otherinfo keeps information about allele frequencies for the tumor and normal, that was added with the command -withfreq above.

It could be much easier to read the file if you download it to your computer and open it in `excel`. `Download the files named
*.multianno.txt`

For the two samples answer the following questions:
>Q14. How many of variants in your annotated samples are located in exons?

>Q15. How many of the exonic variants are nonsynonymos?

>Q16. How many of the variants are present in the ``Cosmic70`` database?

>Q17. Both samples ``HCC1143`` and ``HCC1954`` should have a non-synonymous somatic mutation(s) in exon(s) of the ``TP53`` gene. At what genomic positions?

>Q18. Check the column ExAC_ALL for the TP53 mutations. What are the allele frequencies in the Exac database for these mutations?

>Q19. As you can see you have got several columns with predictions of affect of the variant from several different tools. What does the letter D mean? See if you can find the information here: https://annovar.openbioinformatics.org/en/latest/user-guide/filter/#ljb42-dbnsfp-non-synonymous-variants-annotation 

>Q20. How many reads of the ``TP53`` mutations supports the alternative and reference alleles respectively in your sample? 

>Q21. What information is included from the "clinical variants" database about the TP53 mutations?

>Q22. Based on information in the annotated files are there any other mutations then the TP53 variants, that you think deserve attention and more studies to investigate if they are involved in the development of the disease?



***
### Next: [NGS CG IV: Visualization](https://github.com/bcfgothenburg/HT20/wiki/NGS-CG-IV:-Visualization)
### Previous: [NGS CG III: Variant detection](https://github.com/bcfgothenburg/HT20/wiki/NGS-CG-III:-Variant-detection)
***
_Revised by Marcela Dávila and Katarina Truvé, 2019._