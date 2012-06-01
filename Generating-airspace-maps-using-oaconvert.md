# Generating airspace maps using oaconvert

Step 1: compile oaconvert by following the instructions on [[Compiling-and-using-oaconvert]]

Step 2: change into the utils directory:

    cd utils

Step 3: run the ``extract_maps.sh`` script:

    ./extract_maps.sh

Step 4: change into the cgpsmapper directory:

    cd ../cgpsmapper

Step 5: run the makemaps_individual.sh script and pass it a TYP-file:

    ./makemaps_individual.sh Airspace_chessboard.txt

The Airspace_chessboard.txt is a TYP file where all your Garmin polygon and line types are defined.
After this step, all the map files (OpenAir, Polish format, KML, GPX, Garmin) are in the ../build directory.