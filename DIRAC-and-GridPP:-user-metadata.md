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
Rather than use a trivial example to demonstrate the DIRAC user metadata functionality, we have used code from the [CERN@school Collaboration](http://cernatschool.web.cern.ch) to show how one might implement a metadata schema using a real-world example. Specifically, we will be using frames of data from the [Timepix hybrid silicon pixel detector](http://medipix.web.cern.ch) used with [CERN@school](http://cernatschool.web.cern.ch).

A **frame** of Timepix data contains charge measurements from a 256 x 256 grid of pixels, stored in a simple ASCII text file in the format:

```bash
X\tY\tC\n # pixel 1
X\tY\tC\n # pixel 2
#etc.
```
Each data file has an associated detector settings file (`.dsc`) that contains much of the metadata we will want to store (frame start time, end time, acquisition time, etc.). However, we will also use a number of Python wrapper classes to process the data files and extract additional metadata (such as the number of hit pixels in a frame).

You can clone the code used to do this with the following command:

```bash
cd $WORKINGDIR # note that this doesn't have to be your dirac directory.
git clone https://github.com/gridpp/dirac-getting-started.git
```

To check everything is working, you can run the unit tests as follows:

```bash
python cernatschool/test_dataset.py
.
----------------------------------------------------------------------
Ran 1 test in 0.033s

OK
```
and likewise for `cernatschool/test_frame.py`, `cernatschool/test_kluster.py` and `cernatschool/test_pixel.py`. Alternatively, **nose** may be used to perform all of the tests in one go:

```bash
nosetests 
....
----------------------------------------------------------------------
Ran 4 tests in 1.278s

OK
```
You may need to install the `numpy`, `scipy` and `matplotlib` Python modules if these are not already on your system. Logger output, describing what's going on in the code, may be viewed in the `log_*.txt` files that are generated when the unit tests are run.

##Add the user metadata indices to the DFC

##Upload the sample data

##Add the metadata

##Perform a metadata query

##Useful links

* [The DIRAC metadata tutorial](https://github.com/DIRACGrid/DIRAC/wiki/DataManagementAdvanced);
* [CERN@school homepage](http://cernatschool.web.cern.ch).