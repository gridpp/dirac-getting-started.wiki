##Introduction
The **user metadata** functionality of the DIRAC system allows you to add information _about_ the data to the files that you upload to the grid. To be precise, metadata values can be associated with the the **Logical File Name** (LFN) registered in the **DIRAC File Catalog** (DFC). One may then query the DFC to find LFNs matching search criteria based on these metadata values.

The basic DIRAC metadata functionality is covered in [this DIRAC tutorial](https://github.com/DIRACGrid/DIRAC/wiki/DataManagementAdvanced). Much of the metadata functionality can be accessed via the command line using the File Catalog Client:

```
dirac-dms-filecatalog-cli
Starting FileCatalog client

File Catalog Client $Revision: 1.17 $Date: 
            
FC:/>
```

However, when dealing with large numbers of files and sophisticated metadata schema, you'll probably want to use some sort of scripting language to manage your data. Fortunately, we can use the **DIRAC Python API** to do this. This guide will take you through the basics of using this to upload files, add metadata, and find files with metadata queries using a real-world example from the [CERN@school programme](http://cernatschool.web.cern.ch).

##Setup DIRAC

##Setup the CERN@school example code

##Add the user metadata indices to the DFC

##Upload the sample data

##Add the metadata

##Perform a metadata query

##Useful links

* [The DIRAC metadata tutorial](https://github.com/DIRACGrid/DIRAC/wiki/DataManagementAdvanced);
* [CERN@school homepage](http://cernatschool.web.cern.ch).