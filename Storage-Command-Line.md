### Overview
OpenCGA Storage implements a command line interface (CLI) to allow users to interact with the storage.


### New CLI Commands
The new Storage command line interface implements two levels: _commands_ and _subcommands_. Main commands are _alignment_, _variant_, _feature_ and _server_ with their subcommands:

* **alignment**
 - **_index_**: BAM/CRAM files are indexed using _samtools_ by default, but some Storage plugins can use more advanced technologies such as Apache Hive
 - **_query_** (old fetch-alignments): this allows to execute queries implemented in AlignmentDBAdaptor such as region-based or by coverage
 - **_stats_**: basic file statistics and coverage is calculated
 - **_benchmark_**: executes the common framework implemented, this allows to study the indexing and query times across different plugin implementations

* **variant**
 - **_index_**: VCF/BCF (and gVCF) files are indexed using _tabix_ by default, but some Storage plugins can use more advanced technologies such as MongoDB and Apache HBase to provide a much more high-performance and scalable solution
 - **_query_** (old fetch-variants): execute queries implemented in VariantDBAdaptor such as region-based or by variant annotation
 - **_annotate_**: create and load the variant annotation from CellBase or Ensembl VEP, these are indexed with the data in _mongodb_ and _hadoop_ plugins
 - **_stats_**: calculate variant and sample stats for different cohorts, these are indexed with the data in _mongodb_ and _hadoop_ plugins
 - **_sample_**: sample-based aggregation queries
 - **_admin_**: remove variants, samples, … from databases
 - **_benchmark_**: executes the common framework implemented, this allows to study the indexing and query times across different plugin implementations

* **feature**
 - **_index_**: GFF/BED files are indexed using _tabix_ by default, some plugins could override this and index in MongoDB or HBAse
 - **_query_**: to execute region-based queries

* **server** (maybe at different script)
 - **_rest_**: a RESTful server using Jetty, starts at port 9090 by default
 - **_grpc_**: a high-performance server using Protocol Buffer 3, starts at port 9091 by default


### CLI Commands

The Storage command line interface defines this set of commands:

 * **index-variants**  Index variants file
 * **fetch-variants**  Search over indexed variants
 * **annotate-variants**  Create and load variant annotations into the database
 * **stats-variants**  Create and load stats into a database.
 * **create-accessions**  Creates accession IDs for an input file
 * **index-alignments**  Index alignment file
 * **fetch-alignments**  Search over indexed alignments

##### Dynamic parameters

These parameters are not specified on the command line and will change internal configuration parameters. 
Depending on the biotype (alignment or variant) and the selected storage engine, this parameters will be added to the redden [configuration file](#storage-engines-configuration) in the options field.

`-D<configuration-parameter-name>=<value>`

### Storage Configuration file

The file [`storage-configuration.yml`](https://github.com/opencb/opencga/blob/develop/opencga-storage/opencga-storage-core/src/main/resources/storage-configuration.yml) should be placed at `$OPENCGA_HOME/conf/`, and contains all configuration needed by OpenCGA-Storage. There are tree main blocks: `storageEngines`, `server` and `cellbase`.

* Storage configuration
  * Storage Engine configuration 
    * Variant
    * Alignment
  * Server configuration
  * CellBase configuration


##### Storage Engines configuration
Can define a set of configuration options for each installed storage-engine (mongodb, hadoop, ...). Each one contains a section for every supported biotype, currently alignment and variant.

###### Variant ETL configuration
Common options between all storage-engines for variants are defined in [VariantStorageManager::Options](https://github.com/opencb/opencga/blob/develop/opencga-storage/opencga-storage-core/src/main/java/org/opencb/opencga/storage/core/variant/VariantStorageManager.java#L86)

###### Alignment ETL configuration
Common options between all storage-engines for alignments are defined in [AlignmentStorageManager::Options](https://github.com/opencb/opencga/blob/develop/opencga-storage/opencga-storage-core/src/main/java/org/opencb/opencga/storage/core/alignment/AlignmentStorageManager.java#L72)

##### Server configuration

##### CellBase configuration