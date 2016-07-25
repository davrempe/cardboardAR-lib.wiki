This tutorial will take you through setting up the simplest possible augmented reality application: just showing the back-facing camera view to the Google Cardboard user. You can view the code for this tutorial [here](https://github.com/davrempe/cardboardAR-lib). I assume you have already gone through the [Quick Start Guide](https://github.com/davrempe/cardboardAR-lib/wiki/Quick-Start-Guide), so if you haven't already please do.

After going through the Quick Start Guide, your project should contain an empty activity, and have all the necessary libraries set up with the correct dependencies. Go ahead and run the app as is. You may need to enable USB debugging on your device if you haven't used it for development before, a simple Google search will resolve that issue. A successful run will just be the typical default Android Studio empty activity, but if any errors occur, you should revisit the Quick Start Guide and make sure everything is set up correctly. If the app crashes right after launching, you most likely don't have the camera and storage permissions enabled on the device your using (see [this section](https://github.com/davrempe/cardboardAR-lib/wiki/Quick-Start-Guide#android-manifest-setup) of the Quick Start Guide for more info). 

After you have a running empty activity, continue below.

## A Simple Augmented Reality App ##

The best way to create a simple AR app using GAR, is to extend the [GarActivity](https://github.com/davrempe/cardboardAR-lib/blob/master/cardboardarlibrary/src/main/java/com/informatics/lehigh/cardboardarlibrary/GarActivity.java) class. Every application using GAR will contain at least one activity where this is the case. This activity takes care of many things every AR app will need and allows easy modification by implementing required methods and overriding others. 

Under the hood, GarActivity will connect to the device's back facing camera, send this camera feed to the device display to be rendered in stereo, send the camera feed to one other surface that is easily accessible for image processing purposes (like marker tracking), as well as render any augmented 3D objects by calling its drawObjects method (which should be overridden by any subclasses).

So let's see how to properly derive from GarActivity. I will assume for this tutorial that the empty activity in your project is called "MainActivity" although this may not be the case. You can get rid of any methods that are in the empty activity, we truly want an ***empty*** activity. 

First, we must extend GarActivity, so our class declaration should look like `public class MainActivity extends GarActivity`. This will cause some squiggly red lines to show up, because we need to implement abstract methods from the superclass. In this case there is only one method that is absolutely required to override, which is the previously mentioned drawObjects method. Since for this very simple application we don't actually want to draw any objects, we'll will just override the method with a return statement:
```
@Override
protected void drawObjects(float[] view, float[] perspective) {
    return;
}
```
