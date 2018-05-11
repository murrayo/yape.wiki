Welcome to the yape wiki!

For now we're just using this space to lay out a rough roadmap of what we want to do and how to get there.

short time:
* make yape installable via PIP (I have a prototype of those changes in https://github.com/kazamatzuri/yape/tree/packaging)
* merge the docker integration in from (https://github.com/kazamatzuri/yape/tree/packaging)

medium time:
* init file for defaults (chart size, etc)
* add sar -d parsing/plotting
* add solaris pbuttons support
* select to chart only intreasting disks, eg (DB, WIJ, Journal), or All.
* default intelligent charts to combine key metrics, eg CPU + glorefs (+ interesting disks database r/s, w/s, await)


long time:
* remove separation of extract/graph
* more interactive UI that allows exploration of all the data at the same time, for that we need to:
   * load all the data from the different source into one storage and present that in a UI
   * use reduce to speed up visualization based on the resolution 