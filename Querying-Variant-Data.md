
### Overview
The main goal for indexing variant data into [OpenCGA Storage](OpenCGA-Storage-Overview) is to be able to make queries and extract this data in a efficient way. There are different alternatives ways to access to the data (via CLI, RESTful , Java API, Python API, ...) and multiple implementations of the VariantStorageManager ([[OpenCGA Storage MongoDB]], [[OpenCGA Storage Hadoop]], ...).

All this layers and implementations will use the same specification defined in this document.

There are defined an small set of READ-ONLY methods to achieve all the required functionality.
 * **Query** Return all variants that matches with a given query 
 * **Count** Count the result of a given query
 * **GroupBy & Rank** Group variants by some field and, optionally, creates a rank by number of variants.
 * **Frequency** Group variants by region and count. Useful to plot histograms.

### Query filters 
A filter is a pair of `<key>, <value>`, where the keys are predefined, and the values are defined by the user, using an specific format. In the next sections, all this keys are going to be enumerated, explaining their effect and the required format of the value. 

There are some general rules that are applied for every case:

 1. Returned variants will match positively with all the filters, except with the positional filters. Variants will need to match with, at least, one positional filter (if any).

 1. When a filter accepts a list of values, they can be separated with:
   * Comma `,`  : Which will define an `OR` operation between the separated elements
   * Semicolon `;` : Which will define an `AND` operation between the separated elements

So, the query `chromosome: 2,3` will return all variants in chromosomes 2 and 3, but `chromosome: 2;3` will return an empty result, because there are no variants in chromosomes 2 and 3 at the same time.

##### General filters
This general filters will match with fields from the VCF input files.


| Key | Description | Format |
| --- | ----------- | ------ |
| ids | Matches with the ID field | List of values |
| region | Matches with the chromosome and start position | List of `<chromosome>:<start>-<end>` |
| chromosome | Matches with the chromosome | List of values |
| type | Matches with the type of the variant | List of values. Accepted values: [SNV, MNV, INDEL, SV, CNV] |
| reference | Matches with the reference | List of values |
| alternate | Matches with the alternate | List of values |
| studies | Matches with variants that are in the specified studies | List of values. Accept negations. |
| files |  |  |
| genotype |  |  |
| _qual_ | [PENDING] |  |
| _filter_ | [PENDING] |  |
| _info_ | [PENDING] |  |

Modifiers:

| Key | Description | Format |
| --- | ----------- | ------ |
| limit |  |  |
| skip |  |  |
| sort |  |  |
| include |  |  |
| exclude |  |  |
| returnedStudies |  |  |
| returnedFiles |  |  |
| returnedSamples |  |  |
| unknownGenotype |  |  |

##### Statistics filters
Apart from the data provided on the files, there are some statistics calculated from the genotypes, or parsed from the INFO column, if the input was an aggregated file.

This filters are related with the statistics from a specific study and cohort. Knowing that, the format will be the same for each filter: `<study>:<cohort><comparator><value>`, where the available comparators are: `<`, `<=`, `>`, `>=`, `=` and `!=`.

| Key | Description | 
| --- | ----------- | 
| maf |  | 
| mgf |  |  
| missingAlleles |  |  
| missingGenotypes |  |  

##### Annotation filters

| Key | Description | Format |
| --- | ----------- | ------ |
| gene |  |  |
| annotationExists |  |  |
| annot-ct |  |  |
| annot-xref |  |  |
| annot-biotype |  |  |
| polyphen |  |  |
| sift |  |  |
| protein_substitution | | |
| conservation |  |  |
| alternate_frequency |  |  |
| reference_frequency |  |  |

### GroupBy and Rank

### Histogram
