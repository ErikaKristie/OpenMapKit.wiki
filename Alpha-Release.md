You can browse to this wiki on your phone and download these APKs directly. Simply find the APK in your file browser, and select it on your phone.

### ODK Collect

Since ODK Collect has been modified to work with OpenMapKit, you will need to install the following upadated APK of ODK Collect:

https://www.dropbox.com/s/z29h7x3yxgglb9b/ODKCollect_OSMv2.apk

We have an example _XForm_ that we have been developing against:

https://www.dropbox.com/s/dn2dum4w8y4oqqx/ona_osm_tag4.xml

Put this file in `odk/forms/` using _Windows Explorer_ or Mac's _Android File Transfer_.

### OpenMapKit

You can download the current build of OpenMapKit here:

https://www.dropbox.com/s/37yf6817ekrtjig/OpenMapKit_v0.7.apk
https://www.dropbox.com/s/j39bcbe0fsc0gxw/OpenMapKit_v0.6.apk
https://www.dropbox.com/s/zd91yljqnhdi4jr/OpenMapKit_v0.5.apk

### MBTiles

We have an example offline basemap in MBTiles format.

https://www.dropbox.com/s/ni89wjpwn9jtxa3/dhaka2015-01-02.mbtiles

In _Windows Explorer_ or Mac's _Android File Transfer_, put the MBTiles in `openmapkit/mbtiles/`.

### OSM XML

We also have two example OSM files to use. The smaller one loads immediately:

https://www.dropbox.com/s/0n11aeayxzj8bb9/dhaka_roads_buildings_hospitals_tiny.osm

This larger one takes several seconds to load:

https://www.dropbox.com/s/w45fc618hi2rl8q/dhaka_roads_buildings_hospitals_med.osm

Put one or both of these files in `openmapkit/osm/`. Whatever is in the directory will be loaded automatically.