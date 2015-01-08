# IDEAS Unit tests
This topic explains how to run the IDEAS unit tests. The instructions work on linux but should work on windows too.

## Download BuildingsPy:
First you need to download BuildingsPy from [https://github.com/lbl-srg/BuildingsPy](https://github.com/lbl-srg/BuildingsPy):
    ```git clone git@github.com:lbl-srg/BuildingsPy.git```

## Install BuildingsPy:
This package needs to be built and installed. Open terminal in the BuildingsPy directory and execute:

    ```python setup.py build```
    ```sudo python setup.py install```
this will install BuildingsPy.

## Run Unit test:
The unit tests can be run by opening terminal in the IDEAS root directory and executing the following commands:
    ```cd IDEAS```
    ```python RunUnitTests.py```