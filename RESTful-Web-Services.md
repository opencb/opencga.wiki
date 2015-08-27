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
* **_options_**: this query parameters can modify the behaviour of the query (_exclude_, _include_, _limit_, _skip_ and _count_) or add some filters to some specific endpoints to add useful functionality.


##### Version
Versions are numbered as _v1_, _v2_, etc. At this moment we are heading to first stable version which is **_v1_**. However, when more versions are available in the future the latest stable version will be always coded as **_latest_**.


##### Resources and Endpoints
There are 10 different resources implemented:

|  Category  |  Description  |  Main Endpoints  |
|---|---|---|
| **_users_** | Different methods to work with _users_ | info, create, login, logout |
| **_projects_** | _projects_ are defined for each user and contains _studies_  | Gene, SNP, Transcript, Protein, Xref, ...  |
| **_studies_** | Regulatory category refers to all regulatory interactions involving transcription factors and microRNAs  | TFBSs, miRNAs  |
| **_files_** | Network category makes reference to all types of networks and pathways, including the protein interactome, the regulatory network and Reactome | Pathway  |
| **jobs** | Network category makes reference to all types of networks and pathways, including the protein interactome, the regulatory network and Reactome | Pathway  |
| **individuals** | Network category makes reference to all types of networks and pathways, including the protein interactome, the regulatory network and Reactome | Pathway  |
| **samples** | Network category makes reference to all types of networks and pathways, including the protein interactome, the regulatory network and Reactome | Pathway  |
| **variables** | Network category makes reference to all types of networks and pathways, including the protein interactome, the regulatory network and Reactome | Pathway  |
| **cohorts** | Network category makes reference to all types of networks and pathways, including the protein interactome, the regulatory network and Reactome | Pathway  |
| **tools** | Network category makes reference to all types of networks and pathways, including the protein interactome, the regulatory network and Reactome | Pathway  |

For more detailed information about _resources_, _endpoints_ and _options_ OpenCGA has been documented using [Swagger](http://swagger.io/) project, it is available at:

http://bioinfodev.hpc.cam.ac.uk/opencga/webservices/


##### Id
This is the query parameter, it is the feature or term about we want to retrieve the information (__resource__). Its type must correspond with the __subcategory__.

> NOTE: In order to improve performance, ID lists can be passed together in only one REST call separated by commas. Only 200 IDs are allowed. For larger queries user the CellBase client.

**Examples:**  
* [`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/genomic/region/3:1000-200000,X:35-459000,4:2334-5555/gene`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/genomic/region/3:1000-200000,X:35-459000,4:2334-5555/gene)  
* [`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2,BCL2/snp`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2,BCL2/snp)


##### Resources
Each Category and Subcategory can have different resources and actions allowed. They specify the type of result we want to obtain from the ID.

**Examples:**  
* [`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/transcript`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/transcript)  
* [`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/genomic/region/3:1000-200000/gene`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/genomic/region/3:1000-200000/gene)  
* [`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/genomic/region/3:100000-200000/snp`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/genomic/region/3:100000-200000/snp)
 
> NOTE: Resources must always be written in **singular**.

##### Filters and extra options
Filters and extra options can be added at the end of the REST query followed by `?`. They are optional and can be combined using the `&` sign. E.g:  
[`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/info?of=json&include=id,name,biotype`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/info?of=json&include=id,name,biotype)

These are the available filters and options:
* `output format`: coded as **of**, the only allowed value now is _json_ (default), others such as _protobuf_ are being developed. E.g.:  
[`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/info?of=json`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/info?of=json)
* `exclude`: name of the fields to be excluded in the output. E.g:  
[`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/info?exclude=transcripts`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/info?exclude=transcripts)
* `include`: name of the fields to be included in the output, the rest will be excluded. E.g:  
[`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/info?include=id,name,biotype`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/info?include=id,name,biotype)
* `limit`: maximum number of results to be returned. By default, all results are returned. E.g:  
[`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/snp?limit=3`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/snp?limit=3)
* `skip`: number of results to be skipped. By default, no result is omitted. E.g:  
[`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/snp?skip=50`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/snp?skip=50)
* `count`: get the number of results obtained. By default, false. E.g:  
[`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/snp?count=true`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/BRCA2/snp?count=true)

##### Help and metadata

The available main categories are listed at:  
[`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens)

And the available subcategories for a main category are listed at:
* [`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/genomic`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/genomic)
* [`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature)
* [`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/regulatory`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/regulatory)
* [`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/network`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/network)

Subcategories should specify the type of the _id_. Subcategories can be different for each category and are described within each of the categories mentioned above.

Each subcategory usage is shown by writing the subcategory name followed by **_/help_**, for example:

[`bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/help`](http://bioinfo.hpc.cam.ac.uk/cellbase/webservices/rest/latest/hsapiens/feature/gene/help)


### Swagger
[Swagger](http://swagger.io/) project has been set up and is available at:

http://bioinfodev.hpc.cam.ac.uk/opencga/webservices/