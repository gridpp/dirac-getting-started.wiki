This guide presents a fully-worked example of using DIRAC for uploading, processing and analysing a dataset with the metadata functionality. The code and example dataset is taken from the CERN@school programme and provided with repository for convenience. The aim is that you can work through the example yourself before trying to use DIRAC with your own data.

##Uploading the test dataset
Firstly we will need to upload some data. We have provided a test dataset in [testdata/ASCIIxyC](https://github.com/gridpp/dirac-getting-started/tree/master/testdata/ASCIIxyC). This is direct output from a measurement made of the radiation produced by one of William Crookes' notebooks using one of the CERN@school detectors. The data represents the pixel (x, y) position and the counts measured in each one-second exposure. There are also accompanying detector settings files for each frame. You don't have to worry too much about what's going on here - the [CERN@school code provided](https://github.com/gridpp/dirac-getting-started/tree/master/cernatschool) provides Python wrapper classes and helpers for getting the data ready for the grid.

##Adding the metadata

##Processing the test dataset

##A simple analysis