_Course: HT20 Analysis-of-next-generation-sequencing-data (SC00204)_
<hr>

**The purpose of this exercise for you to become familiar with the workflow used to analyze targeted sequencing data.**

>Your task is to identify possible disease causing mutation for a patient with Alpers syndrome. <br><br>Write a report where you identify possible disease causing mutation for a patient with Alpers syndrome. Include a list of disease causing mutations. **See CANVAS for more detailed information.**

>>Answers to marked questions with a 'Q', are for you to explore different output files, you do not need to include them in the report


## The Data

Our data involves exome sequencing data from an affected individual with Alpers syndrome (which is a progressive neurodegenerative disorder) and one control sample from a healthy individual.

You can find the article [here](http://onlinelibrary.wiley.com/doi/10.1002/mgg3.115/full).

| Sample    | Description   | 
| --------- |:-------------:| 
| AS_2      | Affected      | 
| AS_ctrl  | Unaffected    | 


## The server

Connect to the server using MobaXterm (PC users) or your local Terminal (MACS users):
```
    ssh -X your_account@remote_server
```

Set the environment by adding the following paths to your ``.bashrc`` file:

```
SAMTOOLS_HOME=$bin/samtools-1.9/bin
PICARD_HOME=$bin
chr11_ref=/home/teacher4/db/chr11.fa
dbsnp_138=/home/teacher4/db/dbsnp_138.b37.vcf 
TRIMGALORE_HOME=$bin/TrimGalore-0.6.4
BWAMEM2_HOME=$bin/bwa-mem2-2.0pre1_x64-linux
GATK_HOME=$bin/gatk-4.1.8.1
ANNOVAR_HOME=$bin/annovar_2018
MULTIQC_HOME=$bin
```
Don't forget to reload it using the ``source`` command.

Copy and untar ``exome.tar.gz`` from ``/home/teacher4/``. Have a look at the different folders.



***
### Next: [Exome II: QC, filtering and mapping](https://github.com/bcfgothenburg/HT20/wiki/NGS-Exome-II:-QC,-filtering-and-mapping)

### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT20/wiki/Analysis-of-next-generation-sequencing-data)
***

_Developed by Marcela Dávila, 2017._