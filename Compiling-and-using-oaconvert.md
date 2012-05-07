# Compiling and using oaconvert

## Dependencies

Before you begin, it's good to know that in order to build oaconvert from source, you need some libraries and other software.  The things you'll definitely need are:

* a C++ compiler
* GNU Make
* CMake
* Boost C++ Libraries (make sure to install both the library _**and**_ the development files)
* CppUnit

## Installation and usage instructions

1. Download the source code using your git client.
2. In the top-level directory, run ``cmake .`` which will generate the necessary Makefiles.
3. To compile the program and the unit tests, simply run ``make``.  After compilation, the executable (``oaconvert``) is located in the ``src`` directory, so first change into the src directory:

        cd src;

4. To generate a Polish file (with .mp extension), run the program as

        ./oaconvert -o my_output.mp ../openair/your_openair_file.txt

    To generate a GPX file (with .gpx extension), run the program as

        ./oaconvert -o my_output.gpx ../openair/your_openair_file.txt

    To generate a KML file (with .kml extension), run the program as

        ./oaconvert -o my_output.kml ../openair/your_openair_file.txt

5. To check your file in Polish format you can open it with [GPSMapEdit](http://www.geopainting.com/en/).  To test the GPX file, you can use [QLandkarte GT](http://www.qlandkarte.org/).  To view the KML file, use [Google Earth](http://www.google.com/earth/).