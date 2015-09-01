
### Overview
The main goal for indexing variant data into [OpenCGA Storage](OpenCGA-Storage-Overview) is to be able to make queries and extract this data in a efficient way. There are different alternatives ways to access to the data (via CLI, RESTful , Java API, Python API, ...) and multiple implementations of the VariantStorageManager ([[OpenCGA Storage MongoDB]], [[OpenCGA Storage Hadoop]], ...).

All this layers and implementations will use the same specification defined in this document.

There are defined an small set of READ-ONLY methods to achieve all the required functionality.
 * **Query** Return all variants that matches with a given query 
 * **Count** Count the result of a given query
 * **GroupBy & Rank** Group variants by some field and, optionally, creates a rank by number of variants.
 * **Frequency** Group variants by region and count. Useful to plot histograms.

### Query filters 
A filter is a pair of `<key>, <value>`, where the keys are predefined, and the values are defined by the user, using an specific format.

There are some general rules that are applied for every case:

 1. Returned variants will match positively with all the filters, except with the positional filters. Variants will need to match with, at least, one positional filter (if any).

 1. When a filter accepts a set of values, they can be separated with:
   * Comma `,`  : Which will define an `OR` operation between the separated elements
   * Semicolon `;` : Which will define an `AND` operation between the separated elements

##### General filters

##### Annotation filters

##### Statistics filters

### GroupBy and Rank

### Histogram