
### Overview

* Study oriented
* Cohort definition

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