Currently, in order to use OpenCGA, you have to download the code and build it. This build process is handled with maven. If you want to compile it you will need [Java JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/index.html), [Apache Maven 3](https://maven.apache.org/download.cgi), [MongoDB 2](https://www.mongodb.org/downloads#previous) as default storage engine, and [Apache Tomcat 8](https://tomcat.apache.org/download-80.cgi) if you are going the web services.

Please note that Java 1.7 is already outdated, and eventually it will be mandatory to use java 8, which will be needed for OpenCGA 0.6.x. 

Stable releases are merged and tagged at **_master_** branch, you are encouraged to use latest stable release for production. Current active development is carried out at **_develop_** branch and need **Java 8**, only compilation is guaranteed and bugs are expected, use this branch for development or for testing new functionalities. Only dependencies of **_master_** branch are ensured to be deployed at [Maven Central Repository](http://search.maven.org/), **_develop_** branch may require users to download and install other active OpenCB repositories:
* _biodata_: https://github.com/opencb/biodata (branch 'develop')
* _datastore_: https://github.com/opencb/datastore (branch 'develop')
* _cellbase_: https://github.com/opencb/cellbase (branch 'develop')
* _hpg-bigdata_: https://github.com/opencb/hpg-bigdata (branch 'develop')

### Cloning
OpenCGA is an open-source and free project, you can download default **_develop_** branch by executing:

    $ git clone https://github.com/opencb/opencga.git
    Cloning into 'opencga'...
    remote: Counting objects: 20267, done.
    remote: Compressing objects: 100% (219/219), done.
    remote: Total 20267 (delta 105), reused 229 (delta 35)
    Receiving objects: 100% (20267/20267), 7.23 MiB | 944.00 KiB/s, done.
    Resolving deltas: 100% (6363/6363), done.

Latest stable release at **_master_** branch can be downloaded executing:

    $ git clone -b master https://github.com/opencb/opencga.git
    Cloning into 'opencga'...
    remote: Counting objects: 20267, done.
    remote: Compressing objects: 100% (219/219), done.
    remote: Total 20267 (delta 105), reused 229 (delta 35)
    Receiving objects: 100% (20267/20267), 7.23 MiB | 812.00 KiB/s, done.
    Resolving deltas: 100% (6363/6363), done.


### Build

OpenCGA can be compiled directly, just by executing `mvn install -DskipTests`, but some configuration files can be customized with the content of the file `~/.m2/settings.xml`.

This file is not needed for the installation, but makes easier to compile, install and configure at the same time the program, by filtering the resources files. Also, this information is used to run the tests. In that case, this file is required.

Here there is an example of a `~/.m2/settings.xml`:


    <settings>
        <profiles>
            <profile>
                <id>opencga-catalog-localhost-wiki</id>
                <activation>
                    <activeByDefault>true</activeByDefault>
                </activation>
                <properties>
                    <OPENCGA.INSTALLATION.DIR>/opt/opencga/</OPENCGA.INSTALLATION.DIR>
                    <OPENCGA.CATALOG.ROOTDIR>file:/home/myuser/.opencga/</OPENCGA.CATALOG.ROOTDIR>
                    <OPENCGA.CATALOG.DB.HOSTS>localhost:27017</OPENCGA.CATALOG.DB.HOSTS>
                    <OPENCGA.CATALOG.DB.DATABASE>catalog</OPENCGA.CATALOG.DB.DATABASE>
                    <OPENCGA.CATALOG.DB.USER></OPENCGA.CATALOG.DB.USER>
                    <OPENCGA.CATALOG.DB.PASSWORD></OPENCGA.CATALOG.DB.PASSWORD>
                    <OPENCGA.CELLBASE.VERSION>v3</OPENCGA.CELLBASE.VERSION>
                    <OPENCGA.CELLBASE.HOST>http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/</OPENCGA.CELLBASE.HOST>
                </properties>
            </profile>
        </profiles>
    </settings>

To achieve non-invasive behaviour, your `OPENCGA.CATALOG.ROOTDIR` path must exist, so create it yourself or point it towards your desired directory. Then, you can build OpenCGA by executing the following command from the root of the cloned repository:
  
    $ mvn clean install -DskipTests

Remember that **_develop_** branch dependencies are not ensured to be deployed at Maven Central, you may need to clone and install **_develop_** branches from OpenCB _biodata_, _datastore_ and _cellbase_ repositories. After this you should have this file structure in your `OPENCGA.INSTALLATION.DIR`:

    opencga/
    ├── tools
    ├── bin
    ├── conf
    └── libs

You can copy the content of the _build_ folder into the installation directory such as _/opt/opencga_.

    mkdir /opt/opencga
    cp build/* /opt/opencga

The updated list of configurable properties and their default values can be found in the main [pom.xml](https://github.com/opencb/opencga/blob/develop/pom.xml#L531).

### Testing
You can run the unit tests using Maven or your favorite IDE. Just notice that some tests may require of certain database back-ends such as MongoDB or Apache HBase and may fail if they are not available.

### Command Line Interface (CLI)
If the build process has gone well you should get an integrated help by executing:

    ./bin/opencga.sh --help

Head over [Command Line](https://github.com/opencb/opencga/wiki/Command-Line) for a further description of the CLI, or [Indexing Variant Data](https://github.com/opencb/opencga/wiki/Indexing-Variant-Data) for a quick CLI-based tutorial.

### Web Services
This is an optional interface to OpenCGA. If you want to use it, you have to install [Apache Tomcat](https://tomcat.apache.org/download-80.cgi) and deploy our `opencga.war`. To do this, just copy it from the compilation directory (where you downloaded the OpenCGA repo) into the Tomcat `webapps` directory:

    cp opencga-server/target/opencga.war $(path_to_tomcat)/webapps

`path_to_tomcat` is where you downloaded it, or probably `/var/lib/tomcat8` if you installed via apt-get. Then, you should be able to see the swagger page at `http://localhost:8080/opencga/`. See [Using RESTful web services](https://github.com/opencb/opencga/wiki/Using-RESTful-web-services) for a tutorial.

#### Configuring web services
Tomcat server will search the configuration files in the installation directory, by default _/opt/opencga/_
You can change them at compilation time.

If the installation directory is empty at compilation time, the web services will search for the environment variable `OPENCGA_HOME`.

