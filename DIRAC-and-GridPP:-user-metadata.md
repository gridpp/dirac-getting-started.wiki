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
You'll need a grid certificate, VO membership and a DIRAC UI to run these examples. You can find further instructions on the [[home|Home]] page. Make sure you know which sites (e.g. `LCG.Glasgow.uk`) you can run jobs on, and which Storage Elements (SEs) you have access to. You can find out the latter with the `dirac-wms-show-se-status` command:

```bash
dirac-wms-show-se-status
SE                       ReadAccess  WriteAccess  RemoveAccess  CheckAccess 
===============================================================================
ProductionSandboxSE      Active      Active       Active        Active      
BIRMINGHAM-disk          Active      Active       Active        Active      
GLASGOW-disk             Active      Active       Active        Active      
QMUL-disk                Active      Active       Active        Active      
LIVERPOOL-disk           Active      Active       Active        Active
```
You'll also need to create a proxy with `dirac-proxy-init -g <VO name>_user -M`, for example:

```bash
dirac-proxy-init -g cernatschool_user -M
Generating proxy... 
Enter Certificate password:
Uploading proxy for cernatschool_user... 
Proxy generated: 
subject      : /C=UK/O=eScience/OU=QueenMaryLondon/L=Physics/CN=tom whyntie/CN=proxy
issuer       : /C=UK/O=eScience/OU=QueenMaryLondon/L=Physics/CN=tom whyntie
identity     : /C=UK/O=eScience/OU=QueenMaryLondon/L=Physics/CN=tom whyntie
timeleft     : 23:59:59
DIRAC group  : cernatschool_user
path         : /tmp/x509up_u500
username     : t.whyntie
properties   : NormalUser 

Proxies uploaded: 
 DN                                                           | Group             | Until (GMT) 
 /C=UK/O=eScience/OU=QueenMaryLondon/L=Physics/CN=tom whyntie | cernatschool_user | 2015/03/23 12:01
```

##Setup the CERN@school example code

##Add the user metadata indices to the DFC

##Upload the sample data

##Add the metadata

##Perform a metadata query

##Useful links

* [The DIRAC metadata tutorial](https://github.com/DIRACGrid/DIRAC/wiki/DataManagementAdvanced);
* [CERN@school homepage](http://cernatschool.web.cern.ch).