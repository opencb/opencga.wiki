### Understanding the URL
The general structure of a OpenCGA RESTful URL call is:

```
http://HOST_URL/webservices/rest/{version}/{resource}/{id}/{endpoint}?{options}
```

Where **_HOST_URL_** is as follows **http://bioinfodev.hpc.cam.ac.uk/opencga**

Sections in braces are web service parameters, so they can be treated as variables.

**Quick example:**  
[`http://bioinfodev.hpc.cam.ac.uk/opencga/webservices/rest/v1/users/opencga/login?password=opencga`](http://bioinfodev.hpc.cam.ac.uk/opencga/webservices/rest/v1/users/opencga/login?password=opencga)

As is explained later in this documentation, this RESTful web service will **_login_** user **_opencga_**.

The available parameters are:
* **_version_**: indicates OpenCGA version to retrieve information from, data models and API may change between versions.
* **_resource_**: specifies the data type of what the user want to retrieve in the _**id**_ field. This can be one of _users_, _projects_, _studies_, _files_, _jobs_, _individuals_, _samples_, _variables_, _cohorts_ or _tools_, more information [here](OpenCGA-Catalog-Data-Models).
* **_id_**: the resource id we want to query.
* **_endpoint_**: these parameters must be specified depending on the nature of your input data. For example, if we want to query all files by a specific study (e.g. _1000genomes_) we should use the _studies_ resource and _files_ endpoint. More information [here](RESTful-Web-Services#resources-and-endpoints).
* **_options_**: these query parameters can modify the behaviour of the query (_exclude_, _include_, _limit_, _skip_ and _count_) or add some filters to some specific endpoints to add useful functionality.


##### Version
Versions are numbered as _v1_, _v2_, etc. At this moment we are heading to first stable version which is **_v1_**. However, when more versions are available in the future the latest stable version will be always coded as **_latest_**.


##### Resources and Endpoints
There are 10 different resources implemented:

|  Category  |  Description  |  Main Endpoints  |
|---|---|---|
| **_users_** | Different methods to work with _users_ | info, create, login, logout, ... |
| **_projects_** | _projects_ are defined for each user and contains _studies_  | info, create, studies, ...  |
| **_studies_** | _studies_ are the main component of catalog, the can be shared and contain _files_, _samples_ and _jobs_ | info, create, files, samples, jobs, variants, alignments, groups, ... |
| **_files_** | _files_ are added to the _study_ and can be indexed to be queried | info, create, index, share, ... |
| **_jobs_** | _jobs_ are tool executions that can be queued | info, create, ...  |
| **_individuals_** | _samples_ come from the _individuals_ | info, create, ... |
| **_samples_** | _samples_ are each of the experiment samples, typically matches a NGS BAM file or VCF sample | info, create, annotate, share, ... |
| **_variables_** | _variables_ annotate _samples_ with different information useful for data analysis | info, crate, ... |
| **_cohorts_** | these model a group of _samples_ that share some common properties, these are used for data analysis | info, create, stats, samples, ... |
| **_tools_** | bioinformatics _tools_ installed for data analysis | info, help, ...  |

For more detailed information about _resources_, _endpoints_ and _options_ OpenCGA has been documented using [Swagger](http://swagger.io/) project, it is available at:

http://bioinfodev.hpc.cam.ac.uk/opencga/webservices/


##### IDs
This is the query parameter and the type matches _resources_ path parameter, it represents the resource about we want to retrieve the information.

**NOTE**: In order to improve performance in many cases ID lists can be passed together in only one REST call separated by commas. Only 200 IDs are allowed.


### Swagger
[Swagger](http://swagger.io/) project has been set up and is available at:

http://bioinfodev.hpc.cam.ac.uk/opencga/webservices/