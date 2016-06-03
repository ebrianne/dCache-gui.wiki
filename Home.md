# Welcome to the dCache-gui wiki!

![](http://sciencepad.web.cern.ch/sites/sciencepad.web.cern.ch/files/logos/dCache-logo.png)
![](http://www.hep.manchester.ac.uk/calice/images/CALICE-Logo-2_shadow.png)
![](https://pr.desy.de/sites2009/site_pr/content/e223/e55123/DESY-Logo-cyan_ger.jpg)
___

## Information

This program has been developed by E. Brianne at DESY. This tools is used to upload testbeam data from the CALICE Collaboration directly to the dCache at DESY. 
A wiki is available [[here|http://flcwiki.desy.de/GridInstall]] to install the environment needed for the tools (Grid proxy, gfal-utils...)

___

## Requirements 

* CMake 2.6 minimum
* Qt version 5 minimum
* Doxygen (optional)
* Git (optional)
* Grid tools (gfal-utils and voms)

___

## Installation

Installation is simple. Get the latest version from git : https://github.com/ebrianne/dCache-gui.git
     git clone https://github.com/ebrianne/dCache-gui.git
Create a build folder :
     mkdir build
     cd build
Then do the build by typing :
     cmake -DCMAKE_INSTALL_PREFIX=<path/to/install> -DCMAKE_PREFIX_PATH=<path/to/Qt5> ..
     make
     make install