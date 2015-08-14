You can browse to this wiki on your phone and download these APKs (application package files) directly. Simply find the APK in your file browser, and select it on your phone.

### ODK Collect

You will need to install the following upadated APK of ODK Collect:

http://openmapkit.org/downloads/ODKCollect/ODKCollectOSM_v0.3.apk

Currently, ODK Collect uses the Android platform, supports a wide variety of prompts (text, number, location, multimedia, barcodes), and works well without network connectivity.

*Note: There must be an external SDCard on the device. Most Android 4.x devices have one of these built-in. Older Android 2.x devices generally do not and require that one be installed (typically in a slot near your SIM card). If ODK Collect fails to start, it is likely because the SDCard has become unseated or is missing. Re-seat or install the SDCard and try again.

Downloading from Google Play
   From your device's application drawer, choose the Play Store.
   Search for "ODK" and choose "ODK Collect" from "Open Data Kit".
   Select that result and click the Install button. Click OK after viewing the security settings.
   Download the Zxing Barcode Scanner using the same method.
Downloading from Web
   From your device's application drawer, choose Settings, then Applications. Make sure Unknown sources is checked.
   Return to the application drawer and choose Browser. Navigate to downloads/download-category/collect/ and download ODK Collect vN.N.N.apk
  In the download window, you will see ODK_Collect_vN.N.N.apk. Select it to download the file. On older devices, the APK will automatically install after you approve the security settings. On newer devices, you must go to the download list, rename the file to restore the .apk extension (the extension will have been renamed to .man during the download process), then click on it to install it.
 If you would like to use the barcode scanning capabilities, you should find and install the Zxing Barcode Scanner in the market, or at https://github.com/zxing/zxing.
Using the Application
 ODK Collect will appear in your application drawer. Select it to launch the application.

### OpenMapKit

You can download the most current version of OpenMapKit here:

http://openmapkit.org/downloads/OpenMapKit/OpenMapKit_v0.9.apk

### MBTiles

Here is an example of an offline basemap in MBTiles format.

https://www.dropbox.com/s/ni89wjpwn9jtxa3/dhaka2015-01-02.mbtiles

In _Windows Explorer_ or Mac's _Android File Transfer_, put the MBTiles in `openmapkit/mbtiles/`.

### OSM XML

Here are two example OSM files to use. The smaller one loads immediately:

https://www.dropbox.com/s/0n11aeayxzj8bb9/dhaka_roads_buildings_hospitals_tiny.osm

This larger one takes several seconds to load:

https://www.dropbox.com/s/w45fc618hi2rl8q/dhaka_roads_buildings_hospitals_med.osm

Put one or both of these files in `openmapkit/osm/`. Whatever is in the directory will be loaded automatically.