### Overviwe


### CLI Parameters


##### Dynamic parameters

These parameters are not specified on the command line and will change internal configuration parameters. 
Depending on the biotype (alignment or variant) and the selected storage engine, this parameters will be added to the redden [`storage-configuration.yml`](storage-engines-configuration) in the options field.

`-D<configuration-parameter-name>=<value>`

### Storage Configuration file.

The file [storage-configuration.yml](https://github.com/opencb/opencga/blob/develop/opencga-storage/opencga-storage-core/src/main/resources/storage-configuration.yml) should be placed at `$OPENCGA_HOME/conf/`, and contains all configuration needed by OpenCGA-Storage. There are tree main blocks: `storageEngines`, `server` and `cellbase`.

##### Storage Engines configuration
Can define a set of configuration options for each installed storage-engine (mongodb, hadoop, ...). Each one contains a section for each supported biotype, currently alignment and variant. 

##### Server configuration

##### Cellbase configuration
