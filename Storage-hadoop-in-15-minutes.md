This tutorial is just for testing purposes. The Hadoop Storage Engine is not production ready.


### Preparation
#### Preparing Hadoop
If you already have a working installation of hadoop, skip this step.

You can use one of the many available hadoop sandboxes provided by [Hortonworks](http://hortonworks.com/downloads/) or [Cloudera](http://www.cloudera.com/downloads/quickstart_vms/5-8.html) or downloading and installing manually the required Hadoop components: [Hadoop](http://hadoop.apache.org/), [Spark](http://spark.apache.org/), [HBase](http://hbase.apache.org/), [Phoenix](http://phoenix.apache.org/)

#### Preparing OpenCGA
Download or pull the version you want to try, you can build the application from sources executing:

```
mvn clean install -DskipTests -Dstorage-hadoop
```

Copy the application (or the content of build folder) into the installation directory, by default and in this tutorial this is **_/opt/opencga_**. You can customize some configuration parameters adding them to the compilation with `-D<param>=<value>`. Some interesting params are:

* `OPENCGA.INSTALLATION.DIR` for changing the installation directory.
* `OPENCGA.STORAGE.HADOOP.VARIANT.DB.HOSTS` to define the .... :construction: 
* :construction: 

To see the rest of the configurable parameters, check the **default-config** profile at the main [pom.xml](https://github.com/opencb/opencga/blob/develop/pom.xml#L531).

For example, to change the installation directory, execute:
```
mvn clean install -DskipTests -Dstorage-hadoop -DOPENCGA.INSTALLATION.DIR=${HOME}/opt/opencga/
```

Then, copy the build folder into the installation directory:

```
mkdir /opt/opencga
cp ./build/* /opt/opencga
``` 

Needless to say, the computer where opencga is installed must have access to the Hadoop cluster.

There are two ways to provide the configuration to connect to Hadoop. If the computer has installed the hbase command with the updated client configuration, nothing else is needed. This is the default for local hadoop installations.
In other case, we need to obtain the configuration files from the cluster hadoop. In this scenario, just copy the configuration files in a folder called `etc` folder in the installation directory.



<!--
You check that all the command lines (CLIs) work fine by executing them with -h parameter, this should print the help. The CLIs are in the bin folder: opencga-admin.sh, opencga-analysis.sh and opencga.sh
-->
### Indexing a VCF file