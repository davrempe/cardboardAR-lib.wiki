The following guide will walk you through setting up your development environment to use the Google Cardboard AR library (GAR) to create augmented reality applications for the Google Cardboard. This guide uses Android Studio, as no other IDE's have been tested yet. Follow the sections below in order to get everything up and running.

## Development Kits ##
First, make sure that you have the prerequisite Android SDK and NDK installed. 

GAR is built using the [Google VR SDK](https://developers.google.com/vr/android/get-started) which requires the following prerequisites:
* Version 23 of Android SDK.
* Gradle 23.0.1 or higher.
* A physical Android device running Android 4.4 (KitKat) or higher (all development was done on a Galaxy S6 running 6.0).

These updates can be done through Android Studio's SDK Manager. Since GAR also uses [OpenCV for Android](http://opencv.org/platforms/android.html), it's also necessary to have the Android NDK. This can also be installed through the SDK manager.

## Android Studio Project ##
### Starting New Project ###
If you are starting a new project, go to `File > New > New Project...` in Android Studio. Use the minimum SDK of 21 and just add an empty activity to the project. All other default settings should be fine. In the app's build.gradle, ensure that the compiled and target SDK version is 23.
### Adding to Existing Project ###
If you are going to use the GAR Library in an existing project, make sure that the minimum SDK in your app's build.gradle is at least 21, and that the compiled and target SDK is at least 23. 

## Getting the Repository ##
Clone the GAR Library repository to a directory of your choice using `git clone https://github.com/davrempe/cardboardAR-lib.git`. Keep track of what this directory is because we will need to link to this path when importing the library to your project.

## Importing the GAR Library ##
The GAR Library uses multiple other libraries for various functionality that must be imported alongside it. All these libraries are included as modules in this repository, so it is not necessary to download them separately. The libraries included with a short description are as follows:

1. The Google VR SDK (GVR), which GAR relies heavily on. We only use the "base" and "common" parts of the SDK, currently. 
2. [OpenCV 2.4.11 for Android](https://sourceforge.net/projects/opencvlibrary/files/opencv-android/2.4.11/). This is an open source computer vision library that is used by the later-introduced Aruco library for marker tracking. If you are building an augmented reality application, you will most likely need to use this library as well at some point, so even though it's a little heavy it's good to import. If you already have a different version of OpenCV, **you still need 2.4.11** as Aruco relies specifically on this version. 
3. The "min3drotation" module. This is part of the Aruco library.
4. [Aruco Library](http://www.uco.es/investiga/grupos/ava/node/26). This is used for marker tracking and creation. The library is an [Android port](https://github.com/sidberg/aruco-android) of the original C++ version. It has been modified for extended functionality from the original Android port at the previous GitHub link, so it's necessary to use the version provided in this repository.  
5. GAR Library. This is the actual augmented reality library that you, will be interfacing with most.

To import all these libraries into your project, you need to add the following code to the app's settings.gradle file:
```
include ':gvr-base'
project (":gvr-base").projectDir = new File("../../gvr-base")
include ':gvr-common'
project (":gvr-common").projectDir = new File("../../gvr-common")
include ':openCVLibrary2411'
project (":openCVLibrary2411").projectDir = new File("../../openCVLibrary2411")
include ':min3drotation'
project (":min3drotation").projectDir = new File("../../min3drotation")
include ':aruco'
project (":aruco").projectDir = new File("../../aruco")
include ':cardboardarlibrary'
project (":cardboardarlibrary").projectDir = new File("../../cardboardarlibrary")
```
**Note that the paths to the library directories will need to be changed.** They should point to the root directory of each module in this repository. That way you can pull down any new changes to the library and immediately have them in your project. The paths in the code above will work for a project in the "samples" directory of this repository.

## Resolve Dependencies ##
To use GAR in your app, you must add it as a dependency. Within Android Studio in the Android Project explorer on the left-hand side, on your app module `Right-Click > Open Module Settings`. Under the "Dependencies" tab, click the green plus sign on the right side, and choose "Module dependency". Choose "cardboardarlibrary" and hit "OK". Hit "OK" again and all your dependencies should now be properly set up. At this point you can use any GAR functionality, as well as that of Aruco, and OpenCV.

Alternatively, you can just add the line `compile project(':cardboardarlibrary')` in your app's build.gradle file in the "dependencies" section.

## Android Manifest Setup ##
To use all the functionality provided by the GAR Library, you must explicitly define the necessary permission for you application. We do this inside your app's "AndroidManifest.xml" file. After the package initialization, but before the <application> tag, we want to insert the following:
```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.NFC" />
<uses-permission android:name="android.permission.VIBRATE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />

<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />

<!-- Make accelerometer and gyroscope hard requirements for good head tracking. -->
<uses-feature android:name="android.hardware.sensor.accelerometer" android:required="true"/>
<uses-feature android:name="android.hardware.sensor.gyroscope" android:required="true"/>

<uses-feature android:name="android.hardware.camera" android:required="true"/>
<uses-feature android:glEsVersion="0x00020000" android:required="true" />
```
This allows our application to tell the device that we need the camera, as well as the ability to read and write from external memory. 

> Note: By default the device will not automatically enable these permissions, which may cause your application to crash
> if the user has not gone into the device settings and manually granted your application permissions. You can
> prompt the user to enable these permissions through a pop-up dialogue in your applications, though. Have a look
> at this [StackOverflow](http://stackoverflow.com/a/36766601) question for more details.

We also want to change a few things inside the <application> tag, to make sure the application appears correctly as a Google Cardboard application. In the <application> tag, we want our <activity> tag for the activity using GAR to look as follows:
```
   <activity 
        android:name=".MainActivity"
        android:screenOrientation="landscape"
        android:configChanges="orientation|keyboardHidden|screenSize" >
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
            <category android:name="com.google.intent.category.CARDBOARD" />
        </intent-filter>
    </activity>
```
The "android:name" field should be the name of your application's main activity for the augmented reality application (whatever activity extends GarActivity).

## Now What? ##
Your project should now be completely set up to create an augmented reality application for the Google Cardboard using the GAR Library.

From here you can get started coding! Check out the following tutorials for some help:
* [Simple AR App](https://github.com/davrempe/cardboardAR-lib/wiki/Tutorial:-Simple-AR-Application)
