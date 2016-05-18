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

The MongoDB database _host_ and _name_ will be read from the ./conf/catalog-configuration.yml file by default. This CLI will create the database, the collections and all the indexes, it also creates the admin user with the specified password.

**Note**: you do not have to write the admin password in the CLI, this will be asked later. This password will be stored as the admin password.


##### Creating the user and study
By default OpenCGA is configured as _private_ what means that only admin user can create other users. We can use the same CLI to create a user:

`./bin/opencga-admin.sh users create -p -u imedina --user-email im411@cam.ac.uk --user-name Nacho --user-password`

Again, you do not have to write the password in the command line. Two passwords are requested now, first the admin password to gain privileges (this will be remembered 2 minutes soon), second the user password (users can change this password later)

##### Adding and indexing a VCF file

