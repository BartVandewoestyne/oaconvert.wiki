# Displaying airspace maps with QLandkarteGT

Below is what I try in order to get my maps (which are in Polish Format) loaded into [QLandkarteGT](http://www.qlandkarte.org/).  I'm using cGPSmapper version 0093c (Sep 11 2007), which is the latest available version for Linux.

Step 1: The Polish file of my detailed airspace map is called WEEK_BE_FRONT.mp and can be found [here](http://dl.dropbox.com/u/32340538/WEEK_BE_FRONT.mp).  I'm trying to convert it to an IMG file using:

    cgpsmapper -o 00000022.img WEEK_BE_FRONT.mp

Step 2: I create a so-called 'preview control file' with the following content

    [MAP]
    FileName=MyFileName
    MapsourceName=MyMapsourceName
    MapSetName=MyMapSetName
    CDSetName=MyCDSetName
    MapVersion=153
    ProductCode=10
    ID=00000001
    Levels=1
    Level0=13
    Level1=12
    [END-MAP]

    [FILES]
    IMG=00000022.img
    [END-FILES]

and i name this file ``mypreview.mp``.

Step 3: I try to create the final IMG and TDB file using

    cgpsmapper pv mypreview.mp

but I get the error:

    Processing files
    00000022.img
    POI info sorting
    Error E032: Layer 0 of the map cannot be empty.

If somebody could help me in solving this issue, please contact me.