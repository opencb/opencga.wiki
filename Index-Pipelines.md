
### Overview
Index pipeline is the process of ingesting data into an OpenCGA-Storage backend. We define a general pipeline that is used and extended by the multiple format supported. This pipeline can be extended by additional steps of enrichment, which will be highly dependent on the file format. At the end, the data may be filtered .. [ ... ] 

This concept is represented in Catalog to help the tracking of this status in different files.

![Indexation pipeline](https://www.lucidchart.com/publicSegments/view/5e79580e-18fd-43ca-825e-d962ec79cf66/image.png)

##### Index

Indexing data 

 - Transform
 - Load

##### Enrichment

##### Query / Export

### Variant index pipeline

##### Index
 - Transform
   - [[Variant Normalization]]
   - Validation
 - Load

##### Enrichment
 - Stats calculation
 - Annotation

##### Query

##### Metadata

### Alignment index pipeline