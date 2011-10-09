# Installation and usage instructions

Note that the current status of oaconvert is experimental.  Although most of the OpenAir syntax already gets translated to Polish and GPX format, there is still a lot to do!  Stay tuned!

1. Download the source code using your git client.
2. In the top-level directory, run ``cmake .`` which will generate the necessary Makefiles.
3. To compile, simply run ``make``.  After compilation, the executable (``oaconvert``) is located in the ``src`` directory, so first change into the src directory:

        cd src;

4. To generate a Polish file (with .mp extension), run the program as

        ./oaconvert -o my_output.mp ../openair_examples/AirspaceBelgium2.txt

    To generate a GPX file (with .gpx extension), run the program as

        ./oaconvert -o my_output.gpx ../openair_examples/AirspaceBelgium2.txt

5. To check your file in Polish format you can open it with [GPSMapEdit](http://www.geopainting.com/en/).  To test the GPX file, you can use [QLandkarteGT](http://www.qlandkarte.org/)