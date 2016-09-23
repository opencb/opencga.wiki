### Overview

Dealing with a massive amount of files is not an easy task. Accessing the local file system might be slow sometimes, and can become a bottleneck when there is a vast quantity of files and their sizes start to grow as well. For these reasons and many others, Catalog keeps track of the file structure and registers the folders and files in their database. Some of the advantages of doing so are the following:

* Faster access to files.
* Users might add additional information, that is, adding custom annotations over the files.
* Catalog creates a different virtual file structure that does not have to be the same as in the file system. In fact, Catalog allows to group files or folders that can be placed in different paths within the file system into the same directory within the virtual Catalog file structure. This can be really convenient as explained in [Link and unlink](https://github.com/opencb/opencga/wiki/Catalog-File-Management#link-and-unlink) section.
* It makes easier managing which users will be authorised to see some of the files.


#### File status

Like explained before, Catalog will contain a file entry for each tracked file and folder from the study. Every file entry has a field "status" which represents the status of the entry. Valid status of a file entry are the following:

* **STAGE**: File entry has been created in Catalog, but the file is still not attached. This status only occurs when a user is uploading a file and should not last long.
* **READY**: General status of a file entry. Mean that everything is correct.
* **MISSING**: A file entry is set to missing when the file is no longer available or cannot be accessed from disk. If the file appears again, it will be set automatically to READY again.
* **TRASHED**: This status is similar to a file being in the rubbish bin. The file will no longer be returned although it will still be there. A file entry in this status can be safely restored again.
* **PENDING_DELETE**: This status is set when the user deletes a file. This status will remain until the file daemon :construction: starts the physical deletion. Next natural status would be DELETING.
* **DELETING**: This status is set when the running file daemon is actually doing the delete operation on disk. 
* **DELETED**: This status is set when the file has been completely removed from disk.
* **REMOVED**: This status is only valid for external files. If the user wants to get rid of a linked file or diretory, he will have to run the unlink operation and this status will be set.

A basic life cycle diagram can be found below:

<a href="https://www.lucidchart.com/publicSegments/view/23f6b924-ecfb-4c41-9505-e9b56189813a/image.png">
<img src="https://www.lucidchart.com/publicSegments/view/23f6b924-ecfb-4c41-9505-e9b56189813a/image.png" width="50%">

### Operations

#### Create, delete and restore

###### Create

###### Delete and restore

<a href="https://www.lucidchart.com/publicSegments/view/25777aef-66b7-4796-ac0a-e5dc560605b9/image.png">
<img src="https://www.lucidchart.com/publicSegments/view/25777aef-66b7-4796-ac0a-e5dc560605b9/image.png" width="75%">

The life cycle can be slightly different when working with external files ([linked](https://github.com/opencb/opencga/wiki/Catalog-File-Management#link-and-unlink)). For safety reasons, we don't allow deleting files that are not located within the Catalog boundaries unless the user is extremely sure of what he is doing adding an extra parameter as seen in the figure below. In this case, the status TRASHED would not be valid and is changed for REMOVED.

<a href="https://www.lucidchart.com/publicSegments/view/fbcf984a-967b-4d98-b006-2d57bc910ba4/image.png">
<img src="https://www.lucidchart.com/publicSegments/view/fbcf984a-967b-4d98-b006-2d57bc910ba4/image.png" width="75%">

#### Link and unlink

Each user has defined one single physical location where all the files and folders will be present by default. However, like it was mentioned in the overview, Catalog offers a new virtual file system by which users are allowed to place next to each other files and/or folders that are physically located in completely separated places within the file system. 

Let's imagine that the admin decided that all the files for the user _user1_ are going to be stored by default in /opt/opencga/user1. The _user1_ in the example has one project called _project_ and one study called _study_. 
Therefore, all the files that will be associated to that study of the user will be stored in /opt/opencga/user1/project/study by default.

However, that user has some vcf files in a concrete place of the cluster that he/she would like to use but don't want to move them. This action has been called **link**. By doing this, the user will be able to _link_ the external folder or files anywhere into the Catalog virtual environment. After that, every time the user will query those files, it will be as if they were in the path /vcfs/*. 

An example of this schema can be seen in the figure below.

<a href="https://www.lucidchart.com/publicSegments/view/5d2beffd-859b-4cb7-9755-802328d93f2f/image.png">
<img src="https://www.lucidchart.com/publicSegments/view/5d2beffd-859b-4cb7-9755-802328d93f2f/image.png">

Obviously, the user will be able to undo this action using the **unlink** action. This action will just remove the references to the files stored in Catalog so the /vcfs/ path could be used with something else but **it will not touch nor affect the physical files in any way**.

#### Share 
