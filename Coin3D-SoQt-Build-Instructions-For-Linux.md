This page describes how to build Coin 3D SoQt for the Ubuntu 14.04 LTS operating system. These instructions have also been verified for the Ubuntu 18.04 LTS platform.

## Table of Contents

- [Build Dependencies](#build-dependencies)
  * [Qt Installation](#qt-installation)
  * [Coin3D Installation](#coin-3d-installation)
- [Download the Source](#download-the-source)
- [Configure the Build Directory](#configure-the-build-directory)
- [Build the SoQt Library](#build-the-soqt-library)
- [Install the SoQt Library](#install-the-soqt-library)

-----

## Build Dependencies
Install the required tools and development libraries:

~~~~
sudo apt-get install git g++ mesa-common-dev libglu1-mesa-dev freeglut3-dev autoconf autogen doxygen
~~~~

### Qt Installation

SoQt works with Qt version 4.8.7. Download ***qt-everywhere-opensource-src-4.8.7.tar.gz*** from [Qt Downlaods](https://download.qt.io/archive/qt/4.8/4.8.7/). Build and installation instructions can be found at Qt's web site: [Qt Documentation](http://doc.qt.io/qt-4.8/install-x11.html).

After installing Qt v4.8.7, set the QTDIR environment variable:

~~~~
export QTDIR=/usr/local/Trolltech/Qt-4.8.7
~~~~

### Coin 3D Installation

The Coin 3D libraries and header files should be built and installed prior to following these instructions. See [Coin3D Build Instructions For Linux](https://github.com/coin3d/Coin3D/wiki/Coin3D-Build-Instructions-For-Linux) for details.

## Download the Source
The Wizzer Works SoQt source code resides on Github (https://github.com/magic-lantern-studio/mle-SoQt). It is in a Git repository and the following command can be used to retrieve the source:

~~~~
git clone git@github.com:magic-lantern-studio/mle-SoQt.git coin3d-soqt-code
~~~~

Note that the master branch contains the source from the original SoQt v1.5.0 tar package. The master branch will not be modified unless it is necessary to be maintained (i.e. bug fixes) outside the scope of Magic Lantern.


## Configure the Build Directory
Build the libraries and distribution elements (i.e. documentation) in a separate directory. Be sure to enable the HTML and man page generation.

~~~~
mkdir coin3d-soqt-build
cd coin3d-soqt-build
../coin3d-soqt-code/configure --enable-html --enable-man
~~~~

## Build the SoQt Library
Build the SoQt library, libSoQt.so:

~~~~
make
~~~~

## Install the SoQt Library
To install the library, header files and documentation, do the following:

~~~~
make install
~~~~

The library will be installed in */usr/local/lib/libSoQt.so*. The header files will be installed in the */usr/local/include/Inventor/Qt* directory. HTML pages are populated in the */usr/local/share/doc/soqt/html* directory. The manual pages are installed into */usr/local/man*.