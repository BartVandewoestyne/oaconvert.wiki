1. What are the MAP-lines in the OpenAir file?

Each MAP-line in the comments of your OpenAir file indicates on which generated map this airspace should appear.  If you have for example the following in the comments of airspace_foo.txt:

    * Map list:
    *
    *   MAP WEEK           YES
    *   MAP WEEKEND        YES

Then airspace_foo will appear ONLY on the maps WEEK.xxx and WEEKEND.xxx (where xxx may be txt, gpx, kml, img or .mp).  For more technical details on how exactly the MAP-lines are processed, see the `extract_maps.sh` script in the utils directory.