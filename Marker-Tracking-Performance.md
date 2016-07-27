This page lays out some tests run with the marker tracking part of the library. These compare multiple aspects of the library's marker tracking performance with respect to the processing resolution used. These tests all used the _CubeDetector_ for tracking purposes, and were run on a Samsung Galaxy S6 with Android 6.0.1. The markers used were 35 mm in size with 5 mm of padding. It's expected that results would improve with larger markers.

> Reminder: you can change the resolution of the default processing surface created using _GarActivity.setProcessingSurfaceResolution_.

## Processing Speed ##
The first test is the processing speed using different resolutions, which is reported in frames per second (FPS). This FPS is how many images were processed for marker detection each second, *not* how many were actually displayed.

![](https://github.com/davrempe/cardboardAR-lib/blob/master/samples/images/fps_res.png)

Not surprisingly, when processing lower resolution images the speed is much higher (~55 FPS). This speed drops drastically at 720p (~6 FPS), and is bad for any resolution higher than this. This isn't necessarily a problem, unless the lower resolution provides worse tracking than the higher ones, which isn't the case (see below).

## Maximum Tracking Distance ##
This test aimed to find the maximum distance at which a marker could be tracked using the various resolutions. The tracking cube was laid out on a table directly in front of the fixed Galaxy S6, and slowly moved directly back until the marker was no longer tracked. Here are the results:

![](https://github.com/davrempe/cardboardAR-lib/blob/master/samples/images/maxDist_res.png)

The higher resolution images tracked the marker only a few centimeters further than the lowest resolution image (56 cm to 53 cm). This advantage of the higher resolutions is definitely not worth the extra processing time necessary.

## Tracking Stability ##
This test was designed to determine whether the low resolution processing surface would cause more unstable tracking. In other words, would the tracked location of the marker be jittery due to the lower resolution? To test this, a marker cube was placed in a fixed orientation about 10 cm in front of the fixed Galaxy S6 device, and this orientation did not change across all resolutions. The tvec and rvec from 100 frames where the marker was detected were collected, and then their component-wise standard deviations were found. If a certain resolution was more jittery in its detection. then its standard deviation should be higher. 

> Note: the tvec and rvec are the return values of any marker detector. The tvec indicates the translation of the marker detected, and the rvec is the angle-axis representation of the rotation of the detected marker. For this test the rvec was converted to quaternion form.

The results of the test are as follows:

![](https://github.com/davrempe/cardboardAR-lib/blob/master/samples/images/tvec_res.png)

![](https://github.com/davrempe/cardboardAR-lib/blob/master/samples/images/rvec_res.png)

Every standard deviation for every resolution was extremely low, indicating that at any resolution the consistency of the tracking is relatively good. 

## Angle of Detection ##

This test has not yet been performed.