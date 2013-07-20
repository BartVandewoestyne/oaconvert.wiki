# Compiling and using oaconvert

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
3. To compile the program and the unit tests, simply run ``make``.  After compilation, the executable (``oaconvert``) is located in the ``src`` directory

## Using oaconvert to convert OpenAir files to other formats
### Converting individual files
1. First change into the src directory where the oaconvert executable is located:

        cd src

2. To generate a Polish file (with .mp extension), run the program as

        ./oaconvert -o my_output.mp ../openair/your_openair_file.txt

    To generate a GPX file (with .gpx extension), run the program as

        ./oaconvert -o my_output.gpx ../openair/your_openair_file.txt

    To generate a KML file (with .kml extension), run the program as

        ./oaconvert -o my_output.kml ../openair/your_openair_file.txt

### Converting all maps from the OpenAir directory at once
1. Change into the ``utils`` directory where the ``extract_maps.sh`` is located:

        cd utils

2. Run the ``extract_maps.sh`` script to generate combined OpenAir, Polish and GPX files:

        ./extract_maps.sh

3. Once the ``extract_maps.sh`` script has finished, you can find the generated files in the build directory:

        cd ../build/
        ls

4. To also generate files for your Garmin device, change into the ``cgpsmapper`` directory and run the ``create_garmin_maps.sh`` script with the TYP-file of your choice as argument (e.g. ``typ_file_rene.txt``) :

        cd ../cgpsmapper/
        ./create_garmin_maps.sh typ_file_rene.txt

   All files starting with ``type_file_`` are TYP-files that you can use.

5. In Windows, open the ``create_setup.nsi`` NSIS installer script with [HM NIS EDIT](http://hmne.sourceforge.net/) and run it to create a Windows installer.

6. If you don't need a Windows installer, you can also simply create a .zip file containing all the necessary files by running the ``create_zip_package.sh`` in the ``utils`` directory:

        cd ../utils/
        ./create_zip_package.sh

## Viewing the generated files
1. To check your file in Polish format you can open it with [GPSMapEdit](http://www.geopainting.com/).  To test the GPX file, you can use [QLandkarte GT](http://www.qlandkarte.org/).  To view the KML file, use [Google Earth](http://www.google.com/earth/).