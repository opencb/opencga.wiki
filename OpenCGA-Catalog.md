### Overview
A genomic data analysis platform need to keep track of different resources such as metadata of files, sample annotations or jobs. **OpenCGA Catalog** aims to collect and integrates all the information needed for executing genomic analysis, this information is organized in five main entities: _users_, _studies_, _file_, _jobs_ and _samples_.

The main tasks of the Catalog are to provide:
* Authentication and authorization to resources such as files or samples
* Collaborative environment
* File audit to keep track of files and metadata
* Analysis and Jobs
* Sample annotation
* Security

All this information can be store and retrieved using a Java or a RESTful web services API.

### Data Models
In this section you can find a brief description of the most relevant entities. For more detailed information about the data models such as Java source code, examples or the JSON Schemas you can visit **[[OpenCGA Catalog Data Models]]** page.

<a href="https://www.lucidchart.com/publicSegments/view/554c9ff4-dc18-416b-9eb5-62f10a0049ca/image.png">
<img src="https://www.lucidchart.com/publicSegments/view/554c9ff4-dc18-416b-9eb5-62f10a0049ca/image.png" onload="this.width*=0.7;this.onload=null;">
</a>

The most relevant entities in OpenCGA Catalog are:
* User: Contains all the data related to a user account.
* Project: Group of related studies.
* Study: Main work space set. Contain files, jobs and samples.
* File: Any submitted or generated file
* Job: Analysis jobs executed with the files from the study.
* Sample: Related with the files

### Authentication
Catalog uses a pluggable mechanism for authentication. Depending on the requirements of the project and the configuration of the organization, the different pluggins available are:

 * Catalog's own database
 * :construction: _LDAP_ :construction:
 * :construction: _Kerberos_ :construction:

### Authorization
Catalog defines a set of Access Control Lists in different elements, providing a full customizable authorization mechanism. The elements that contains ACLs are: Project, Study, File and Sample. These ACLs are hierarchically redden in order to determine the permission from a user over some data. The authorization for a specific action over an element requires that all the elements in the hierarchy accepts the action. Entries on the ACL of an element relates a specific user with the actions he can do. There is a special ACL entry (default) that is applied when do not exist an entry for a user. 


### File management

In order to preserve the consistency of the metadata over the set of files related to a project or a study, Catalog have to be able to have access to files. The tracking can be done by different ways:

 * Copy or Move data into the “Catalog main directory”, inside the specific study folder. From this moment, the data will be managed by Catalog, and all the file operations will be done by Catalog (move, renaming, etc…).

 * Synchronizing a study directory. When creating a Study, a study location URI can be defined. At the creation process, Catalog scans the folder and records the information to start tracking files. Any modification of this directory (and subdirectories) without notify Catalog will create an inconsistent state of the metadata.

 * Synchronizing a single file. :construction: The most flexible (and expensive) way of synchronizing data is the single file tracking. Providing the URI for a file or directory, it can be **linked** into Catalog. The only restrictions over this way of synchronizing are: The file have to be accessible to Catalog, and, if the file is renamed, moved or modified, Catalog have to be notified (**relink**).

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

###### v0.6-SNAPSHOT **Under development**

<a href="https://www.lucidchart.com/publicSegments/view/55521c1d-7498-4cac-b08a-743d0a00c0d0/image.png">
<img src="https://www.lucidchart.com/publicSegments/view/55521c1d-7498-4cac-b08a-743d0a00c0d0/image.png" onload="this.width*=0.7;this.onload=null;">


 * **STAGED**              File entry has been created in catalog, but file is not ready. Has not related file.
 * **READY**               The file is correctly tracked.
 * **MISSING**             File is not accessible from catalog.
 * **TRASHED**             File marked for deletion. Will be deleted by the daemon.
 * **DELETED**             File no longer exists. Completely removed from the file system, but the file entry will remain.

 * **UNTRACKED**           The file is in the study folder, but doesn’t have a file entry in Catalog. This is not a real Catalog state because the files in this "status" are those without a file entry in Catalog (therefore, without status field). 


###### v0.5.0

Historical states, not longer in usage:

 * **INDEXING**       	File is being indexed by OpenCGA-Storage. Removed in v0.6.0
 * **UPLOADING**       	File is being uploaded.  See “uploading files”. Replaced by **STAGED**
 * **UPLOADED**        	File uploaded but not completely reassembled. Replaced by **STAGED**
 * **DELETING**         File marked for deletion. Replaced by **TRASEHD**.
 
<a href="https://www.lucidchart.com/publicSegments/view/554d31ad-d750-4d12-b2bf-270f0a00c2b4/image.png">
<img src="https://www.lucidchart.com/publicSegments/view/554d31ad-d750-4d12-b2bf-270f0a00c2b4/image.png" onload="this.width*=0.7;this.onload=null;">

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
<img src="https://www.lucidchart.com/publicSegments/view/554fb52f-4bb0-450f-9354-63ad0a00de6b/image.png"  onload="this.width*=0.7;this.onload=null;">
</a>

### Sample annotation

<a href="https://www.lucidchart.com/publicSegments/view/554ca520-a564-494c-9321-0e7e0a004a17/image.png">
<img src="https://www.lucidchart.com/publicSegments/view/554ca520-a564-494c-9321-0e7e0a004a17/image.png" onload="this.width*=0.7;this.onload=null;">
</a>


### Implementation
Java and RESTful APIs
microservice in the future
MongoDB implementation (plugin postregsql) and collection schema