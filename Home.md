# About
Paragliding and sailplane pilots need to avoid flying into airspaces.  Airspaces are described in a country's [Aeronautical Information Publication (AIP)](http://en.wikipedia.org/wiki/Aeronautical_Information_Publication).  For Belgium, the AIP can be found at [Belgocontrol's website](http://www.belgocontrol.be/) (Shortcuts -> AIS Meteo Briefing -> AIP Aeronautical Information, note that you have to register first!).  As far as I have found, the best file format to store airspaces is the [OpenAir file format](http://www.winpilot.com/usersguide/userairspace.asp) because the information from the AIP can quite easily be converted to OpenAir syntax because there is an almost one-to-one mapping between what is described in the AIP and the syntax of OpenAir files.

To get the airspaces from an OpenAir file onto a Garmin device as an extra (possibly transparent) map (not as tracks!) or to visualize them in MapSource, the best way I have found is to translate the OpenAir file to a file in [Polish Format](http://www.cgpsmapper.com/download/cGPSmapper-UsrMan-v02.5.pdf), which can then be compiled into an .IMG file with [cGPSmapper](http://www.cgpsmapper.com/) (TODO: this website seems no longer functional, find new official location of cGPSmapper).  Finally, the .IMG file can be installed in MapSource and/or uploaded to your Garmin device.

I have currently found two tools that can convert files in OpenAir format to Polish Format:

* oa2gm: http://buteo.szm.com/oa2gm/ (disadvantage: DA record types seem not supported...)
* some scripts from http://www.penguin.cz/~ondrap/paragliding.php

I have found neither of these satisfying and decided to write my own tool, partly to freshen up my C++ programming skills and to learn some new tools like git, CMake, the Boost library and maybe Qt for an eventual graphical user interface.

My ultimate goal is to create a well-written, open source, user-friendly command-line tool to translate OpenAir files into other file formats.

# More information
* [[Compiling-oaconvert]]
* [[Generating-airspace-maps]]
* [[Installing-the-airspace-maps]]

# Have questions?
1. Read the [[Frequently-Asked-Questions]] first.
2. The main support channel for oaconvert is the [oaconvert Google group](http://groups.google.com/group/oaconvert).  If you have a question related to oaconvert, you can ask it there.  Bug reports and feature requests are also highly appreciated!

# We need your help!
To make this project really successfull, we need more volunteers to help us out with lots of different things.  Please read the [[We-need-your-help!]] page if you're wondering how you can contribute to this project.