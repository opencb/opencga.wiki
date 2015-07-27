### Overview

There are two main ways of querying loaded data from OpenCGA Storage using Command Line Interface (CLI), these CLIs are:
* **opencga.sh**: a _top-level_ CLI for querying data using OpenCGA Catalog.
* **opencga-storage.sh**: a _low-level_ CLI for querying data using variant attributes such as region, gene, annotation or genotypes.

Both CLIs accept similar functionality and parameters for querying by variation attributes such as region, annotation or stats. The main difference between them is that top-level CLI can make use of _OpenCGA Catalog_ and therefore use that information for making more complex queries such as querying by family or sample annotations.

They can be found in _$OPENCGA_HOME/bin_ folder.

### Using _opencga-storage.sh_


