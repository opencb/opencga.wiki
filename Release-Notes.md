OpenCGA is still under a very active development, we trying to release the first stable release in 2017 Q1, you can find a more detailed information in GitHub Releases at https://github.com/opencb/opencga/releases or in GitHub Issues at https://github.com/opencb/opencga/issues

### Releases

#### 1.0.0-rc1 (_v0.8.0_)
This release constitutes the first release candidate (RC1). This is the biggest release ever with more than **1,400 commits**, special mention to [**j-coll**](https://github.com/j-coll) and [**pfurio**](https://github.com/pfurio) for their contribution in Catalog, Storage and Server components.

###### General
* New command line interfaces (CLI) for users (_opencga.sh_), admins (_opencga-admin.sh_) and analysis (_opencga-analysis.sh_) 

###### Catalog
* New catalog configuration file using YAML

###### Storage
* Many performance improvements and fixes in MongoBD storage engine, the most notable include a new load strategy to improve file merging scalability
* New storage engine based on **Apache HBase**, this is completely functional but is tagged as _beta_ until more tests are done.
* New custom variant annotation implemented
 
###### Server
* An experimental gRPC server implemented

***

#### v0.7.0
Third Beta

#### v0.6.0
Second Beta

#### v0.5.0
First Beta