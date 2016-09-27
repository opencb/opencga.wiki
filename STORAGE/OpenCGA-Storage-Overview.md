### Overview

<!-- During the last years, the amount of data available on ... -->

OpenCGA Storage is the component in charge of ingest and provide a query language over biological **_BigData_**. The use cases of this component is provide a source of data for analysis like [....] or visualization in compatible viewers like [GenomeMaps](http://www.genomemaps.org). This **storage-engine** handles the most common file formats for NGS.

<!-- What is an storage engine? -->

<!--
The aim of this module is provide a query engine that will be the source of data for the analysis.
-->

There are an increasing number of biological formats supported by OpenCGA related with a common NGS pipeline. 
Within this formats, we focus on Genomic Variants due to the complexity and analysis capabilities. 

<!--
Every type of data has its peculiarities, and most of the features are strictly related with the data type. 
-->

#### Variants

Handling genomic variants is a main goal for OpenCGA due to its importance in NGS analysis. Allowing a fast reading and filtering for variants will speed up analysis, with fastest and more accurate results. The variants storage in OpenCGA has this properties:

* Study or Dataset oriented
  
  Where you can have multiple sets of data for the same species not necessarily related with each other in the same database. The data is maintained in the same storage, but not merged. 
<!-- This allows independent analysis, but also multi-study queries. -->
* Cohort definition
* Variant annotation

More information at [[Variant Storage Engine]]

#### Alignments

 * Coverage calculation
 * Alignment stats

More information at [[Alignment Storage Engine]]

#### Other

* Sequence (fastA)
* Feature formats (GFF, BED, BigWIG...)

### GA4GH - Global Alliance 4 Genome Health 

Despite the internal implementation is not using directly the GA4GH models (given that the models are still uneatable and some mandatory features for OpenCGA are missing), OpenCGA-Storage is compatible with GA4GH implementing the APIs and being able to produce or consume the ga4gh models.
 
### Multiple Storage Engine Implementations

Based on a common definition of the Storage Engines, depending on the requirements and the resources of the study, there are multiple implementations using different technologies. This document specifies the core functionality that all the implementations must share. Technical details or customization parameters are explained in the plugin specific section.

* [[OpenCGA Storage MongoDB]]
* [[OpenCGA Storage Hadoop]]
* [[Creating a new Storage Engine]]

### Index pipelines

Index pipeline is the process of ingesting data into an OpenCGA-Storage backend. To simplify the data management, all the index pipelines have been designed following the same schema.

[![Indexation pipeline](https://www.lucidchart.com/publicSegments/view/5e79580e-18fd-43ca-825e-d962ec79cf66/image.png)](https://www.lucidchart.com/publicSegments/view/5e79580e-18fd-43ca-825e-d962ec79cf66/image.png)

Read more information about index pipelines at [[Index Pipelines]].


### Configuration file

All the configuration needed to work with is centralized in the `storage-configuration.yml` file, usually located in the configuration folder.

This file contains the configuration for all the storage engines, the database connections and other cellbase and server information.

In the [[Storage Configuration]] you can find an extended explanation of the file structure and all the parameters.

### REST/gRPC Servers



### Storage Command Line

There is a direct command line to interact with OpenCGA storage.
This command line is not intended to be used in a full featured installation because is not connected to [[OpenCGA Catalog]].

Use only for development or testing purposes. 

See more information at [[Storage Command Line]]