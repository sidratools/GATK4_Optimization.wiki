# Faking the Spark Behavior for the Next Generation Variant Discovery Workflow using GATK4 with workload schedulers


## Objectives

* Develop the automated Broad institute best practices workflow for next generation variant discovery using GATK 3.7, GATK 4.0 and GATK 4.0 Spark version with workload scheduler. 
* Compare the execution time between GATK 3.7, GATK 4.0 and GATK 4.0 Spark versions.
* Compare the output results (gVCF/VCF generated files) across GATK 3.7, GATK 4.0 and GATK 4.0 Spark versions.
* Faking the Spark behavior for the next generation variant discovery using GATK 4.0 with workload scheduler. 
* Compare the execution time and the output results (gVCF/VCF generated files) across GATK 4.0, GATK 4.0 Spark and Fake GATK 4.0 Spark. 


## Background

The next generation variant discovery workflow using GATK 4.0 is completely different from GATK 3.x due to the following reasons: 
* The Picard tools is used for some of the workflow steps (a) Sort SAM into BAM (b) Mark duplicate reads and (c) Add read group information in GATK 3.x. Whereas, the Picard tools are embedded into GATK 4.0. 
* The local realignment (i.e., realign locally around INDELs) is not part of GATK 4.0, whereas (a) RealignerTargetCreator and (b) IndelRealigner are some of the workflow steps in GATK 3.x. 
* The Spark tools are included in GATK 4.0 version. 

## Broad institute best practices workflow for next generation variant discovery
 
The next generation variant discovery workflow is developed based on Broad institute recommendations. We used GATK 3.7, GATK 4.0 beta2, GATK 4.0 Spark and Fake GATK 4.0 Spark versions. The workflow steps are summarized in the following Figure. 

  ![](https://github.com/sidratools/GATK4_Optimization/blob/master/Next%20generation%20variant%20discovery%20workflow.png)




