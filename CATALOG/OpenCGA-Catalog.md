### Overview
A genomic data analysis platform need to keep track of different resources such as metadata of files, sample annotations or jobs. **OpenCGA Catalog** aims to collect and integrate all the information needed for executing genomic analysis. This information is organized in nine main entities: _users_, _studies_, _files_, _samples_, _datasets_, _cohorts_, _individuals_, _disease panels_ and _jobs_.

The main tasks of Catalog are to provide:
* Authentication and authorization to the different resources.
* A collaborative environment.
* File audit to keep track of files and metadata.
* Analysis and Jobs.
* Sample, individual and cohort annotation.
* Security.

All this information can be stored and retrieved using our Java and RESTful web services API.

### Data Models
This section describes the most relevant entities. For more detailed information about the data models such as Java source code, examples or the JSON Schemas you can visit **[[OpenCGA Catalog Data Models]]** page.

<!--
<a href="https://www.lucidchart.com/publicSegments/view/554c9ff4-dc18-416b-9eb5-62f10a0049ca/image.png">
<img src="https://www.lucidchart.com/publicSegments/view/554c9ff4-dc18-416b-9eb5-62f10a0049ca/image.png" width="50%">
</a>
-->
<a href="https://www.lucidchart.com/publicSegments/view/1b52eed0-51be-4335-aa19-dc11d9bc47f0/image.png">
<img src="https://www.lucidchart.com/publicSegments/view/1b52eed0-51be-4335-aa19-dc11d9bc47f0/image.png" width="50%">

The most relevant entities in OpenCGA Catalog are:
* User: Contains the data related to the user account.
* Project: Contains information of a project, covering as many related studies as necessary.
* Study: Main space set environment. Contain files, samples, individuals, jobs...
* File: Information regarding a submitted or generated file.
* Sample: Information regarding the sample. Closely related to file entity.
* Individual: Contain the information regarding the individual from whom the sample has been taken.
* Cohort: Group sets of samples with some common feature(s).
* :construction: Dataset: Group sets of files.
* Disease panel: Define a disease panel containing the variants, genes and/or regions of interest.
* Job: Job analysis launched using any of the files or samples.

<!--
### Authentication
Catalog uses a pluggable mechanism for authentication. Depending on the requirements of the project and the configuration of the organization, the different pluggins available are:

 * Catalog's own database
 * :construction: _LDAP_ :construction:
 * :construction: _Kerberos_ :construction:
-->

### [[Authorization]]
Catalog defines a set of groups of users for each Study and Access Control Lists (ACL) in different resources, providing a fully customizable authorization mechanism.

The resources that can define an ACL are File, Sample and Project. These ACLs are hierarchically read in order to determine the permission from a user over some data. 

Each entry of the ACL specify the actions that a set of users can perform with an specific resource. This set of users can either refer to a single user, a group or others.

- `<userName>` will define the ACL for a single user.
- `@<groupName>` will define the ACL for a group of users.
- `*` will define the default ACL for the rest of users for which no ACL was defined.

### File management

To preserve the consistency of the metadata over the set of files related to a project or a study, Catalog must have access to the files. This tracking could be done in several ways:

 * Copy or move the data into the "Catalog main directory" using the OpenCGA Catalog command line. From that moment, the data will be fully managed by Catalog, e.g., move, renaming, ...

<!-- TODO: Seguir editando x aqui -->

 * Synchronizing a study directory. When creating a Study, a study location URI can be defined. At the creation process, Catalog scans the folder and records the information to start tracking files. Any modification of this directory (and subdirectories) without notify Catalog will create an inconsistent state of the metadata.

 * Synchronizing a single file. The most flexible (and expensive) way of synchronizing data is the single file tracking. Providing the URI for a file or directory, it can be **linked** into Catalog. The only restrictions over this way of synchronizing are: The file have to be accessible to Catalog, and, if the file is renamed, moved or modified, Catalog have to be notified (**relink**).

To specify the physical location of a file, Catalog uses URI. With the different data managers (**IOManager**), Catalog can manage resources under different file protocols (specified by the URI schema): `file://` (**PosixIOMAnager**), :construction: `hdfs://` (**HdfsIOManager**), :construction: `i://` (**IRodsIOManager**), ...

##### Read files
All files can be used as input for analysis tools. Also, depending on some configurable thresholds, some basic read operations can be done using:

 * `grep`
 * `head`
 * `tail`

<!--
##### Modify files
Only for very small files, to edit txt files or similar.
 * From analysis tools
 * `diff` `patch`
 * `append`

-->
##### File life cycle

Catalog will contain a file entry for each tracked file from the study. Every file entry in catalog has a field “status” which represents the status of this tracking. 

Several changes have been made on the file life cycle between v0.5.0 and v0.6.0. Due to the v0.6.0 still is under development, more changes could happen.

###### v0.6.0

<a href="https://www.lucidchart.com/publicSegments/view/55521c1d-7498-4cac-b08a-743d0a00c0d0/image.png">
<img src="https://www.lucidchart.com/publicSegments/view/55521c1d-7498-4cac-b08a-743d0a00c0d0/image.png" width="50%">


 * **STAGED**              File entry has been created in catalog, but file is not ready. Has not related file.
 * **READY**               The file is correctly tracked.
 * **MISSING**             File is not accessible from catalog.
 * **TRASHED**             File marked for deletion. Will be deleted by the daemon.
 * **DELETED**             File no longer exists. Completely removed from the file system, but the file entry will remain.

 * **UNTRACKED**           The file is in the study folder, but doesn’t have a file entry in Catalog. This is not a real Catalog state because the files in this "status" are those without a file entry in Catalog (therefore, without status field). 


###### v0.5.0

<a href="https://www.lucidchart.com/publicSegments/view/554d31ad-d750-4d12-b2bf-270f0a00c2b4/image.png">
<img src="https://www.lucidchart.com/publicSegments/view/554d31ad-d750-4d12-b2bf-270f0a00c2b4/image.png" width="20%">

Historical states, not longer in usage:

 * **INDEXING**       	File is being indexed by OpenCGA-Storage. Removed in v0.6.0
 * **UPLOADING**       	File is being uploaded.  See “uploading files”. Replaced by **STAGED**
 * **UPLOADED**        	File uploaded but not completely reassembled. Replaced by **STAGED**
 * **DELETING**         File marked for deletion. Replaced by **TRASEHD**.
 

##### Upload files

:construction: The uploading process is designed to upload files using the REST API ...

##### Link external files

To synchronize a single file into Catalog without moving or coping it to a specific folder, the file have to be “_linked_” externally. With this action, the file entry will contain a URI to the external file. If the file pointed by the URI disappears (being moved, renamed, or deleted), the linked file status will change to **MISSING**. 

Deleting an external file will only delete the file entry, and will never delete the external file.

If a file externally synchronized if renamed or moved in Catalog won’t rename the original file name or position.

##### Check files in study folder

The study file checking performs two actions. 

First, for each **READY**, **MISSING** and **TRASHED** file in the study, checks if the file is accessible. 
Each **READY** file that loses the file tracking will be set to MISSING, and for those MISSING files that are newly accessible, will be set to **READY**.

The second operation will be the scan of the study folder, in order to find **UNTRACKED** files. This files will be reported, but not added to Catalog.

##### Resync study

If new files appear in the study folder, instead of adding each file manually one by one, the whole study can be synchronized. By doing this action, all the **UNTRACKED** files inside the study folder will be registered in Catalog.

##### Moving files
##### Index in OpenCGA-Storage
##### Deleting

The file deletion is made by two steps. First, the file is sent to the trash, renaming it to `.deleted_<date>_<file-name>` and the status to **TRASHED**. The trash is an intermediate status where files can be recovered ([#131](https://github.com/opencb/opencga/issues/131)) or purged. When the file is trashed, a deletion date can be specified. 

The daemon will work as a _garbage collector_, checking for each trashed file if the deletion date has expired. When this happens, the daemon will remove the file from the file system and change the file status to **DELETED**.

:construction: A **TRASHED** file which loses the file tracking, will change its status to **DELETED**.
Deleting an external file will never delete the original file.

:construction: _Optionally, a file can be can be locked to avoid deletions. To delete this files, first, the lock have to be opened. –DforceDelete=true to delete._


### Job tracker

##### Job life cycle

<a href="https://www.lucidchart.com/publicSegments/view/554fb52f-4bb0-450f-9354-63ad0a00de6b/image.png">
<img src="https://www.lucidchart.com/publicSegments/view/554fb52f-4bb0-450f-9354-63ad0a00de6b/image.png"  width="50%">
</a>

### [[Sample annotation]]

<a href="https://www.lucidchart.com/publicSegments/view/554ca520-a564-494c-9321-0e7e0a004a17/image.png">
<img src="https://www.lucidchart.com/publicSegments/view/554ca520-a564-494c-9321-0e7e0a004a17/image.png" width="50%">
</a>


### Implementation
Java and RESTful APIs
microservice in the future
MongoDB implementation (plugin postregsql) and collection schema