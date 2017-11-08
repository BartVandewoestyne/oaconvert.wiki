# Compiling oaconvert

## Tested platforms
The procedure below has been tested (and should work) on the following platforms:
* Cygwin 2.3.1 (64-bit installation) on Windows 7
* Ubuntu 15.04 (Vivid Vervet)
* CentOS 7 (CentOS 7 by default uses an older gcc version that does not have all the features that you need to build oaconvert.  See [[Setting up your gcc on CentOS 7]] for more information on how to setup a gcc version that is useable to compile oaconvert).

Please let us know if you succeeded in compiling oaconvert on other platforms too.

## Dependencies

Before you begin, it's good to know that in order to build oaconvert from source, you need some libraries and other software.  The things you'll definitely need are:

* a C++11 compliant C++ compiler
* GNU Make
* CMake
* Boost C++ Libraries (make sure to install both the library _**and**_ the development files)
* CppUnit

## Compiling oaconvert

1. Download the source code using your git client.
2. In the top-level directory, run ``cmake .`` which will generate the necessary Makefiles.
3. To compile the program and the unit tests, simply run ``make``.  After compilation, the executable (``oaconvert``) is located in the ``src`` directory.