Today we are getting together _Release 1_ for testing and evaluation by Red Cross and Ona. This will be worked on further throughout the day, so expect a better version to be posted.

You can browse to this wiki on your phone and download these APKs directly. Simply find the APK in your file browser, and select it on your phone.

### ODK Collect

Since ODK Collect has been modified to work with OpenMapKit, you will need to install the following upadated APK of ODK Collect:

https://www.dropbox.com/s/iqdrw3vd4kvtrsi/ODKCollect_OSMv1.apk

We have an example _XForm_ that we have been developing against:

https://www.dropbox.com/s/4znr0pboda5ar3n/ona_osm_tag3.xml

Put this file in `odk/forms/` using _Windows Explorer_ or Mac's _Android File Transfer_.

### OpenMapKit

You can download the current build of OpenMapKit here:

https://www.dropbox.com/s/r6t14yogdiyeuav/OpenMapKit_v1.apk

We will most likely be renaming OpenMapKit to something else, like **OSM Tagger**. 

### MBTiles

We have an example offline basemap in MBTiles format.

https://www.dropbox.com/s/0vgkkgtcnwpjzs1/dhaka2015-01-02.mbtiles

In _Windows Explorer_ or Mac's _Android File Transfer_, put the MBTiles in `openmapkit/mbtiles/`.

### OSM XML

We also have two example OSM files to use. The smaller one loads immediately:

https://www.dropbox.com/s/j0nsb7ib7hq7d33/dhaka_roads_buildings_hospitals_tiny.osm

This larger one takes several seconds to load:

https://www.dropbox.com/s/fcs0g0w9ajsx33z/dhaka_roads_buildings_hospitals_med.osm

Put one or both of these files in `openmapkit/osm/`. Whatever is in the directory will be loaded automatically. 

We are currently implementing a progress bar that will show these files loading. A selection UI allowing the user to determine which OSM files are loaded would also make sense.
