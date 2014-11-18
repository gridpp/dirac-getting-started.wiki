This guide presents a fully-worked example of using DIRAC for uploading, processing and analysing a dataset with the metadata functionality. The code and example dataset is taken from the CERN@school programme and provided with repository for convenience. The aim is that you can work through the example yourself before trying to use DIRAC with your own data.

##Prerequisites

In addition to DIRAC, make sure you have installed the `numpy`, `json` and `argparse` Python modules on your local system. You'll need these to run the scripts mentioned below.

##Uploading the test dataset - frames
Firstly we will need to upload some data. We have provided a test dataset in [testdata/ASCIIxyC](https://github.com/gridpp/dirac-getting-started/tree/master/testdata/ASCIIxyC). This is direct output from a measurement made of the radiation produced by one of William Crookes' notebooks using one of the CERN@school detectors. The data (`.txt`) represents the pixel (x, y) position and the counts measured in each one-second exposure (**frame**). There are also accompanying detector settings files (`.txt.dsc`) for each frame. You don't have to worry too much about what's going on here - the [CERN@school code provided](https://github.com/gridpp/dirac-getting-started/tree/master/cernatschool) provides Python wrapper classes and helpers for getting the data ready for the grid.

Once you have initialised your grid proxy with `dirac-proxy-init`, you can run the upload script. We will setup a few environment variables for convenience:

```bash
$ export MYLOCALOUTPUTDIR=tmp       # A directory for local output.
$ mkdir $MYLOCALOUTPUTDIR           # <- Create it.
$ export SITE=LCG.Glasgow.uk        # Your favourite grid site.
$ export SE=GLASGOW-disk            # Your favourite Storage Element.
$ export DFCOUTPUTDIR=diractesting  # The DFC path for the uploaded data.
```

```bash
$ python upload_frames testdata/ASCIIxyC/ $MYLOCALOUTPUTDIR 001 $SITE $SE $DFCOUTDIR
```
(**Note**: you may need to uncomment the `dirac.submit(j)` line in `upload_frames.py` - though it doesn't hurt to practise running the script without actually submitting the job first.)

##Adding the metadata - frames

##Processing on the grid - clusters from frames
_Clusters_ are groups of adjacent pixels found in a given frame that (generally) correspond to ionising radiation measured by the detector. As such it is useful to extract the clusters found in the frames, calculate their properties (e.g. size, linearity, etc.) and store them separately.

##A simple analysis