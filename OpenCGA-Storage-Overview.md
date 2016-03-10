### Overview

<!-- During the last years, the amount of data available on ... -->

OpenCGA Storage is the submodule in charge of ingest and provide a query language over biological **_BigData_**. This **storage-engine** handles the most common file formats for NGS. 

The aim of this module is provide a query engine that will be the source of data for the analysis.

### Bioformats
There are an increasing number of biological formats supported by OpenCGA related with the most common steps on a common NGS pipeline. Within this formats, we focus on Genomic Variants due to the complexity and analysis capabilities.


#### Variants

* Study oriented
* Cohort definition

[[More information | Variant Storage Engine]]

VCF -(transform)-> avro -(load)-> DB

Different vcf types:
* **Aggregated VCFs** Variant files with no sample specific values. Just aggregated data
* **Merged VCFs** Variant files with a batch of samples with specific samples data.
* **gVCFs** Single sample files with information for all the positions.

###### Variant Stats
 * Variant stats (cohorts)
 * Global stats 
 * Sample stats (pending)

###### Variant Annotation
Annotate variants using CellBase annotator. Can use other annotators like VEP.

###### Query filters

##### Alignments

 * Coverage calculation
 * Alignment stats

##### Sequence?


### Multiple Storage Engine Implementations

Based on a common definition of the Storage Engines, depending on the requirements and the resources of the study, there are multiple implementations using different technologies. This document specifies the core functionality that all the implementations must share. Technical details or customization parameters are explained in the plugin specific section.

* [[OpenCGA Storage MongoDB]]
* [[OpenCGA Storage Hadoop]]
* [[Creating a new Storage Engine]]

### Pipeline 

:page_facing_up: -(transform)-> intermediate -(load)-> DB -(query)-> result



### Storage Configuration


### REST/gRPC Servers



