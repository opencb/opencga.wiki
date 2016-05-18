### Preparation

Download or pull the version you want to try, you can build the application from sources executing:

`mvn clean install -DskipTests`

Copy the application (or the content of _build_ folder) into the installation directory, by default and in this
tutorial this is _/opt/opencga_

You check that all the command lines (CLIs) work fine by executing them with _-h_ parameter, this should print the help. The CLIs are in the _bin_ folder: _opencga-admin.sh_, _opencga-analysis.sh_ and _opencga.sh_

### Indexing a VCF file

##### Installing Catalog
For administering the OpenCGA installation you can use _opencga-admin.sh_ command line. To install catalog database execute from the installation directory:

`./bin/opencga-admin.sh catalog install -p`

The MongoDB database _host_ and _name_ will be read from the ./conf/catalog-configuration.yml file by default.


##### Creating the user and study

##### Adding and indexing a VCF file

