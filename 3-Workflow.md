To get started, you will first want to create your survey as an XLSForm. XLSForm is a tool to simplify the creation of forms. Authoring is done in a human readable format using a familiar tool that almost everyone knows - Excel.Forms can be designed with Excel and XLSForm will convert them to XForms, a popular open form standard, that can be used with ODK tools. XLSform.org provides a great resource on how to design the forms.

*Useful notes:
- Forms do not have to be uploaded to Aggregate before they are used. They can be manually added to Collect. Simply place them in the /odk/forms folder on your Android device’s SD card.
- For a simpler, more user friendly form designer, try Build. For more powerful form designers, try Vellum, Kobo, or Enketo or PurcForms. 

# XLSForm Form Example

![](https://cloud.githubusercontent.com/assets/506078/7144405/1a1ae4a6-e29a-11e4-9467-ccc7404feaf5.png)

![](https://cloud.githubusercontent.com/assets/506078/7144404/1a195dc0-e29a-11e4-9034-9da6ea439c5f.png)

![](https://cloud.githubusercontent.com/assets/506078/7144403/1a194880-e29a-11e4-923a-f846cf81f379.png)

## Basic OpenMapKit Example Form

If you download this [Basic OpenMapKit Example](http://openmapkit.org/downloads/XLSForms/example_basic.xlsx) form, you can see a simple OSM question. This question is named `osm_building`. In the type column, it is defined to be `osm`. It also has a parameter of `building_tags`.

![osm question](https://cloud.githubusercontent.com/assets/556367/7404927/8fcfdbaa-ee9f-11e4-98a8-58b5a74e5433.png)

This parameter is referenced in the _osm sheet_, between choices and settings.

## OSM Sheet


An important feature of OpenMapKit is the addition of the `osm` question type. Rather than including a geographic point or shape directly in the data of a form, we instead have an `osm` question that refers to an OSM file that gets created in OpenMapKit.

This is particularly important for two reasons:

1. A survey about a specific, identifiable feature on a map is far more useful than a GPS point. There is no ambiguity about the __place__ you are surveying.

2. Surveys can directly enrich OpenStreetMap by systematically adding tags to OSM features. You can create easily accessible public tag information in OpenStreetMap in addition to your private, domain specific ODK survey data.

You can use all of the form functionality currently available in OpenDataKit, but now you can also add `osm` questions. An OSM question is a new "media type", which means that it functions in the survey in the same manor as a photo or video. When an `osm` question is specified in a survey, ODK Collect opens OpenMapKit, providing parameters for the tags to be entered for an OSM feature that you will select.

![osm sheet](https://cloud.githubusercontent.com/assets/556367/7404929/9418893c-ee9f-11e4-9249-b684ff33e16a.png)

The _osm sheet_ has three columns: list name, name, and label. This sheet defines the tagging parameters that will be sent to OpenMapKit.

![columns](https://cloud.githubusercontent.com/assets/556367/7406236/e86fcefa-eeb3-11e4-9b71-f90a0e3e593a.png)

__list name__ has two functions. 

1. It defines the set of tags that OpenMapKit will add to an OSM feature.

2. It defines the set of tag values selectable for a given OSM tag. _(optional)_

In the survey sheet, our `osm_building` question had a type parameter of `building_tabs`. In the osm sheet, we have several rows with the _list name_ of `building_tabs`. This is the set of OSM tags the user will answer in OpenMapKit.

The set of OSM tags has a _list name_ suffix of `_tags`. The values in the __name__ column are the tag keys that are recognized in OSM. The values in the __label__ column are the labels that will be presented to the user when entering values for the given OSM tag.

Often times we do not want the user directly typing in values for an OSM tag. Typing in a specific string value is error prone, and if there is a set of possible values that we want for a given tag, we want to present these values as a multiple choice question to the user.

Notice that one of the `building_tags` has the name `building`.

![building_tags](https://cloud.githubusercontent.com/assets/556367/7404922/8c1d221a-ee9f-11e4-8bd8-d289e85a1fa9.png)

We want to give the user multiple choices of values for a building tag. These are the corresponding tag value choices that will be presented to the user in OpenMapKit:

![value choices](https://cloud.githubusercontent.com/assets/556367/7404920/875f2386-ee9f-11e4-9d00-773eb8ac481b.png)

This step is optional, and if you do not provide a set of tag values, the user will manually type in a value for a given question.

Multiple Choice OpenMapKit Tag Question             |  Manual String Value OpenMapKit Tag Question
:-------------------------:|:-------------------------:
![multiple choice question](https://cloud.githubusercontent.com/assets/556367/7404896/31078528-ee9f-11e4-851f-a8943a66584b.png)  |  ![string value question](https://cloud.githubusercontent.com/assets/556367/7404898/37291566-ee9f-11e4-9f23-b5eee42bdfea.png)


# Configure XLSForm in ODK Form Server

ODK Collect renders forms into a sequence of input prompts that apply form logic, entry constraints, and repeating sub-structures. Users work through the prompts and can save the submission at any point. Finalized submissions can be sent to (and new forms downloaded from) a server. 
   2 	Select Get Blank Form to download blank forms you can fill out. By default, ODK Collect gets forms from a demo installation of ODK Aggregate we have at https://opendatakit.appspot.com.
   3 	The list of forms you see is from this demo server. Select a form that you want to enter data into. Widgets, New Widgets and Geo Tagger are good examples of forms.
   4 	You can then go back to the Main Menu and Fill Blank Form. When you are finished with the data entry, mark the data as finalized.
   5 	Now you can Send Finalized Fom. The data you send goes back to ODK Aggregate, so the results will appear at https://opendatakit.appspot.com.
   6 	To change ODK Collect preferences, press your device's dedicated Menu button when you are in the ODK Collect start screen. On Android 3.x and 4.x devices without a dedicated Menu button, the Menu button functions are accessed through the narrow vertical glyph of three-small-squares displayed in the top right of the menu bar.
Useful Notes
   • 	The Android emulator is slow and buggy. If you can deploy on a real Android device, we highly recommend that approach.
   • 	Once you are satisfied with how Collect works, you will likely want to setup your own private of Aggregate to store your own forms and data. Use these instructions.
   • 	Your application url must be given to Collect before it will get forms from and submit data to your copy of Aggregate. In Collect's Main Menu, press the Menu button. Select Change Settings to set https://my-app-id.appspot.com as the server URL.
   • 	If you are using the emulator to connect to a localhost Aggregate instance, your url will be http://10.0.2.2:8080. Read emulator networking help for more.
   • 	Forms you design do not have to be uploaded to Aggregate for them to be used. They can be manually added to the device. Simply place them in the /odk/forms folder on your Android device's SD card.
   • 	Like forms, data does not have to be sent to Aggregate. You write an HTTP post to any web server or use an offline processor like Kobo Post Processor. You can also retrieve them from /odk/instances folder on your Android device's SD card.
   • 	If you want to debug what Android or Collect is doing, install the Android SDK and adb logcat to get a trace.
   • 	Use the Android SDK's adb tool if you need to install/uninstall the ODK Collect APK file when you are without an Internet connection.
   • 	If you'd like to fill out forms in a web browser (say, on a laptop), try Enketo or PurcForms or TouchForms.
 


![](https://cloud.githubusercontent.com/assets/506078/7144402/1a193dea-e29a-11e4-8e37-6439f1a1c8c0.png)

![](https://cloud.githubusercontent.com/assets/506078/7144401/1a104474-e29a-11e4-89a1-6cbee9acdb44.png)

# Install Applications

[[ https://cloud.githubusercontent.com/assets/506078/7143724/e07ebd7a-e295-11e4-8c61-8730c4cf53cb.png | height = 600px]]

# Configure Form Server in ODK Collect App

[[ https://cloud.githubusercontent.com/assets/506078/7143725/e08011e8-e295-11e4-8df4-53db84657b5c.png | height = 600px]]

[[ https://cloud.githubusercontent.com/assets/506078/7143730/e0955940-e295-11e4-8152-f5128f0374f1.png  | height = 600px]]

[[ https://cloud.githubusercontent.com/assets/506078/7143729/e08654d6-e295-11e4-9bca-abbb9f074a80.png | height = 600px]]

# Download forms from ODK Form Server

[[ https://cloud.githubusercontent.com/assets/506078/7143731/e0964bde-e295-11e4-850b-b41c01306b51.png | height = 600px]]

[[ https://cloud.githubusercontent.com/assets/506078/7143732/e098c8a0-e295-11e4-871d-cdd6cc18747b.png | height = 600px]]

[[ https://cloud.githubusercontent.com/assets/506078/7143733/e099c5b6-e295-11e4-8143-c2854cf093c7.png | height = 600px]]

# Copy OSM Data to OMK App Directory

[[ https://cloud.githubusercontent.com/assets/506078/7143552/1cf3858e-e295-11e4-8c13-66cd77653a1e.png ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143550/1ccd2682-e295-11e4-8fc7-07327a62a3c1.png ]]


# Configure OSM Data in OMK App

[[ https://cloud.githubusercontent.com/assets/506078/7143739/e0b5c284-e295-11e4-894e-72a68e4d7373.png | height=600px]]

[[ https://cloud.githubusercontent.com/assets/506078/7143740/e0c38054-e295-11e4-83c7-84211150720e.png | height=600px]]

[[ https://cloud.githubusercontent.com/assets/506078/7143741/e0c3eb20-e295-11e4-8ae2-4b9e8dd615df.png | height=600px]]

[[ https://cloud.githubusercontent.com/assets/506078/7143743/e0c56306-e295-11e4-8f00-191cd286e070.png | height=600px]]

[[ https://cloud.githubusercontent.com/assets/506078/7143742/e0c46262-e295-11e4-9a87-eda6c4c94170.png | height=600px ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143745/e0dbe70c-e295-11e4-8859-d5aa4676cd32.png | height=600px ]]

# Start Blank form in ODK Collect

[[ https://cloud.githubusercontent.com/assets/506078/7143725/e08011e8-e295-11e4-8df4-53db84657b5c.png | height=600px ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143746/e10a4426-e295-11e4-857f-932854bfd6b1.png | height=600px ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143734/e09dfb36-e295-11e4-85b5-c6f7d9107b3c.png | height=600px ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143735/e0ab1320-e295-11e4-970a-2098b7d98b3c.png | height=600px ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143736/e0ab7f90-e295-11e4-9835-6eedc6beda0e.png | height=600px ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143737/e0ae9540-e295-11e4-8b4a-2a44d0e58618.png | height=600px ]]

# Continue Form in OMK App

[[ https://cloud.githubusercontent.com/assets/506078/7143738/e0aff584-e295-11e4-9438-0490e06decfd.png | height=600px ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143811/41619680-e296-11e4-94c7-6e6abbd6f1a9.png | height=600px ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143813/41672dac-e296-11e4-943c-a46cff5ec395.png | height=600px ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143814/4167b812-e296-11e4-9301-52f662c61f94.png | height=600px ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143816/416b2074-e296-11e4-9a77-87f3c998d6bc.png | height=600px ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143818/41749b54-e296-11e4-80d3-9fd211ac7d3c.png | height=600px ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143823/418bc694-e296-11e4-92c4-9acf989c95e9.png | height=600px ]]

# Complete Form in ODK Collect App

[[ https://cloud.githubusercontent.com/assets/506078/7143824/418dea64-e296-11e4-8939-3fc81b30facd.png | height=600px ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143825/418fd0d6-e296-11e4-9e9e-1e9c4af0ac77.png | height=600px ]]

# Upload Form Data in ODK Collect App

[[ https://cloud.githubusercontent.com/assets/506078/7143826/41946380-e296-11e4-9a4f-0c4ef0ed2e1e.png | height=600px ]]

# View Form Data on ODK Collect Server

[[ https://cloud.githubusercontent.com/assets/506078/7143554/1cf91ddc-e295-11e4-942f-a93bca246078.png ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143556/1cfcee76-e295-11e4-8283-c379aefc8b6d.png ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143551/1cccf11c-e295-11e4-9705-4645160deecc.png ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143548/1ccc1ce2-e295-11e4-93f7-77ddab11ead4.png ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143547/1ccb0190-e295-11e4-80ed-307093666fd2.png ]]

# Download Form OSM Data

[[ https://cloud.githubusercontent.com/assets/506078/7143546/1cc9a7d2-e295-11e4-9885-95314ce2c4f0.png ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143542/1c69f2a6-e295-11e4-9703-e07553d2989e.png ]]

# Validate/Verify OSM Data in JOSM

[[ https://cloud.githubusercontent.com/assets/506078/7143557/1d0137c4-e295-11e4-8afb-36f1adf6f80d.png ]]

[[ https://cloud.githubusercontent.com/assets/506078/7143559/1d20df84-e295-11e4-898e-86649034c55d.png ]]

# Upload OSM Data to OSM Planet

[[ https://cloud.githubusercontent.com/assets/506078/7143538/1c0c3e68-e295-11e4-884b-09c64e5b80aa.png ]]