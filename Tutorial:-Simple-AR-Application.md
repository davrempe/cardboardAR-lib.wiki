![](https://github.com/davrempe/cardboardAR-lib/blob/master/samples/images/Screenshot_20160725-192801.png)

This tutorial will take you through setting up the simplest possible augmented reality application: just showing the back-facing camera view to the Google Cardboard user. You can view the code for this tutorial [here](https://github.com/davrempe/cardboardAR-lib/tree/master/samples/SimpleArApp). I assume you have already gone through the [Quick Start Guide](https://github.com/davrempe/cardboardAR-lib/wiki/Quick-Start-Guide), so if you haven't already please do.

> Note: before doing this tutorial, you should clone [this project](https://github.com/davrempe/card-bone-viz) and run it > at least once. Due to a [current issue](https://github.com/davrempe/cardboardAR-lib/issues/1) with the library, this app
> will create a configuration file that the library needs to run properly.

After going through the Quick Start Guide, your project should contain an empty activity, and have all the necessary libraries set up with the correct dependencies. Go ahead and run the app as is. You may need to enable USB debugging on your device if you haven't used it for development before, a simple Google search will resolve that issue. A successful run will just be the typical default Android Studio empty activity, but if any errors occur, you should revisit the Quick Start Guide and make sure everything is set up correctly. If the app crashes right after launching, you most likely don't have the camera and storage permissions enabled on the device your using (see [this section](https://github.com/davrempe/cardboardAR-lib/wiki/Quick-Start-Guide#android-manifest-setup) of the Quick Start Guide for more info). 

After you have a running empty activity, continue below.

## A Simple Augmented Reality App ##

The best way to create a simple AR app using GAR, is to extend the [_GarActivity_](https://github.com/davrempe/cardboardAR-lib/blob/master/cardboardarlibrary/src/main/java/com/informatics/lehigh/cardboardarlibrary/GarActivity.java) class. Every application using GAR will contain at least one activity where this is the case. This activity takes care of many things every AR app will need and allows easy modification by implementing required methods and overriding others. 

Under the hood, _GarActivity_ will connect to the device's back facing camera, send this camera feed to the device display to be rendered in stereo, send the camera feed to one other surface that is easily accessible for image processing purposes (like marker tracking), as well as render any augmented 3D objects by calling its _drawObjects_ method (which should be overridden by any subclasses).

So let's see how to properly derive from _GarActivity_. I will assume for this tutorial that the empty activity in your project is called "MainActivity" although this may not be the case. You can get rid of any methods that are in the empty activity, we truly want an ***empty*** activity. 

First, we must extend _GarActivity_, so our class declaration should look like `public class MainActivity extends GarActivity`. This will cause some squiggly red lines to show up, because we need to implement abstract methods from the superclass. In this case there is only one method that is absolutely required to override, which is the previously mentioned _drawObjects_ method. Since for this very simple application we don't actually want to draw any objects, we'll will just override the method with a return statement:
```
@Override
protected void drawObjects(float[] view, float[] perspective) {
    return;
}
```

Now let's try running the application. You should see that it builds and launches just fine, but only the first frame seen when the application launched is shown to the user! This is due to the extra surface that the camera image is drawing to for image processing. It is expecting you to take the image from this surface, process it, and close it, before it can capture another frame from the back camera. But since we aren't doing any processing, the image is never getting closed, and thus no new images come in to show the user.

This can be fixed very easily by overriding a very useful method from _GarActivity_ called _setupCaptureSurfaces_. This method is called to create all the surfaces that the back-facing camera feed should be drawn to. This way you can easily provide one or many surfaces that you need for image processing or other purposes. By default, _GarActivity_ will create one surface that can be accessed by calling _getProcessingSurface_. For our purposes, we just want to display the camera feed rather than do any processing, so we can override the _setupCaptureSurfaces_ method to return an empty list of surfaces:
```
@Override
protected List<Surface> setupCaptureSurfaces() {
    return new ArrayList<>();
}
```

Now run the app again. This time you should see the back-facing camera feed displayed in stereo view and being updated in real time. That's it for this simple application. You've got a working application in only ~20 lines of code. In case you got lost, your class should now look like this:
```
public class MainActivity extends GarActivity {

    @Override
    protected List<Surface> setupCaptureSurfaces() {
        return new ArrayList<>();
    }


    /**
     * Draws the 3D scene to be laid over the current back-facing camera view.
     * These are the augmented portions of the application. This will be called
     * twice per frame, one for the left eye, and again for the right. Anything
     * drawn with an alpha value of 0.0 will be treated as background and filtered
     * from the final render to show the camera view in the background.
     *
     * @param view        The view matrix to use for eye being drawn.
     * @param perspective The perspective matrix to use for the eye being drawn.
     */
    @Override
    protected void drawObjects(float[] view, float[] perspective) {
        return;
    }
}
```
Again, there is a project provided in the samples directory of this repo that you can just open and take a look at if you're confused.

## More Control ##
GAR offers much more control over the processing and rendering pipeline than just the _drawObjects_ and _setupCaptureSurfaces_ methods. Check out the docs included in the repo for more info on the _GarActivity_ class and customization. 