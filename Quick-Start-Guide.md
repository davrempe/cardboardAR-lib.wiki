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

