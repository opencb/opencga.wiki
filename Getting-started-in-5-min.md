### Preparation

Download or pull the version you want to try, you can build the application from sources executing:

`mvn clean install -DskipTests`

Copy the application (or the content of _build_ folder) into the installation directory, by default and in this
tutorial this is _/opt/opencga_

You check that all the command lines (CLIs) work fine by executing them with _-h_ parameter, this should print the help. The CLIs are in the _bin_ folder: _opencga-admin.sh_, _opencga-analysis.sh_ and _opencga.sh_

### Indexing a VCF file

