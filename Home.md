# About
Paragliding and sailplane pilots need to avoid flying into airspaces.  Airspaces are described in a country's [Aeronautical Information Publication (AIP)](http://en.wikipedia.org/wiki/Aeronautical_Information_Publication).  For Belgium, the AIP can be found at [Belgocontrol's website](http://www.belgocontrol.be/) (Shortcuts -> AIS Meteo Briefing -> AIP Aeronautical Information, note that you have to register first!).  As far as I have found, the best file format to store airspaces is the [OpenAir file format](http://www.winpilot.com/usersguide/userairspace.asp) because the information from the AIP can quite easily be converted to OpenAir syntax because there is an almost one-to-one mapping between what is described in the AIP and the syntax of OpenAir files.

To get the airspaces from an OpenAir file onto a Garmin device as an extra (possibly transparent) map (not as tracks!) or to visualize them in MapSource, the best way I have found is to translate the OpenAir file to a file in [Polish Format](http://www.cgpsmapper.com/download/cGPSmapper-UsrMan-v02.5.pdf), which can then be compiled into an .IMG file with [cGPSmapper](http://www.cgpsmapper.com/).  Finally, the .IMG file can be installed in MapSource and/or uploaded to your Garmin device.

I have currently found two tools that can convert files in OpenAir format to Polish Format:

* oa2gm: http://buteo.szm.com/oa2gm/ (disadvantage: DA record types seem not supported...)
* some scripts from http://www.penguin.cz/~ondrap/paragliding.php

I have found neither of these satisfying and decided to write my own tool, partly to freshen up my C++ programming skills and to learn some new tools like git, CMake, the Boost library and maybe Qt for an eventual graphical user interface.

My ultimate goal is to create a well-written, open source, user-friendly command-line tool to translate OpenAir files into Polish Format.

# Dependencies
* libboost1.42
* CMake 2.8 and later

# Installation and usage instructions

Note that the current status of oa2pm is experimental.  Although most of the OpenAir syntax already gets translated to Polish format (except DB record types), there is still a lot to do!  Stay tuned!

1. Download the source code using your git client.
2. In the top-level directory, run ``cmake .`` which will generate the necessary Makefiles.
3. To compile, simply run ``make``.  After compilation, the executable (``oaconvert``) is located in the ``src`` directory, so first change into the src directory:

        cd src;

4. To generate a Polish file (with .mp extension), run the program as

        ./oaconvert -o my_output.mp ../openair_examples/AirspaceBelgium2.txt

    To generate a GPX file (with .gpx extension), run the program as

        ./oaconvert -o my_output.gpx ../openair_examples/AirspaceBelgium2.txt

5. To check your file in Polish format you can open it with [GPSMapEdit](http://www.geopainting.com/en/).  To test the GPX file, you can use [QLandkarteGT](http://www.qlandkarte.org/)

# This project needs your help!

I am always looking for help on this project.  If you think you can help in any of these areas, feel free to contact me!

* Programmers with a very good knowledge of C++ programming and Design Patterns could help in writing and debugging the C++ code.
* People who are familiar with the KML file format or GPX files could help in writing the code for output to KML or GPX.
* People who understand the information in the AIP and who know what an OpenAir file is, could help in setting up OpenAir files for the Belgian airspace.
* People familiar with cgpsmapper could help in transforming the produced Polish format files to .img files and write instructions on how to put these on your Garmin device.