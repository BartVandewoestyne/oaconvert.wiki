# Displaying airspace maps with QLandkarteGT

Below is what I do to get my maps (which are in Polish Format) loaded into [QLandkarteGT](http://www.qlandkarte.org/).  I'm using cGPSmapper version 0093c (Sep 11 2007), which is the latest available version for Linux.

Step 1: change into the test directory:

    cd test;

Step 2: run the ``convert_examples.sh`` script:

    ./convert_examples.sh

Step 3: change into the cgpsmapper directory:

    cd ../cgpsmapper;

Step 4: run the make_map.sh script on your favorite Polish file:

    ./makemap.sh ../openair/belgium/belgium.mp

After this, you should have an .img, .reg and .TDB file which you can load in QLandkarteGT or MapSource.