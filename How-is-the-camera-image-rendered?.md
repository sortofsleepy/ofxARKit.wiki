With ARKit, Apple has taken no steps to provide a feed to the camera image that's getting processed and giving users an easy API to use to render that image. Sadly all of that work needs to be done by hand. (╯°□°）╯︵ ┻━┻

ofxARKit provides a way to render that camera image, by simultaneously utilizing Metal to process the camera image and transferring that information to the OpenGL side of things. 

There are some minor hiccups though to keep in mind. 

* When creating a new project, the `.metal` file that contains the shader for processing the camera image is for some reason, marked as a data file instead of a metal shader source. Also, the file is not included in the list of compiled sources. You'll have to change how XCode views that file as well as add it to the list of compiled sources. 
* At the moment, though rare, if an orientation change is occurring as the camera is just starting up, you will likely hit a GPU error and have to restart the app. 
* The converted texture is by default, inverted on the Y axis. If you grab the camera texture to use for something else, you'll have to make sure to flip the Y axis yourself as there doesn't appear to be a way to do it by default. 


Old Notes (Consider this information outdated, leaving here for reference though)
======
(Note - these changes are reflected on `develop`)

With ARKit, Apple has taken no steps to provide a feed to the camera image that's getting processed and giving users an easy API to use to render that image. Sadly all of that work needs to be done by hand. (╯°□°）╯︵ ┻━┻

ofxARKit provides a way to render that camera image, albeit with a few minor hitches if you're not on an iPhone. 

__General Notes__
* It would appear that ARKit will always be capturing new information at 1280x720 **(note that 11.3 will bring more resolutions depending on your device)**. This appears to be the case regardless of device and orientation of the device.
* iPhone 6S and 7 are the only fully tested devices. They've been shown to re-render the image correctly without any need to make adjustments. It's assumed that other A9 equipped iPhones should perform the same.
* iPads have been partially tested, but not to the same extent due to lack of a device on hand. 
* given that, on iPads, there may be an odd offset of the camera image due to trying maintain the proper aspect ratio
* The current method gets us most of the way there, but it's been reported that on iPads, the image may still be off. 

__What do I do if I need to re-orient my camera image?__

By default - ARCam will render things using a VBO mesh while applying changes from ARFrame's `displayTransformForOrientation` function. If you need to make adjustments, ARCam class provides some helper methods to allow users to custom adjust the rendered camera image as necessary. 

* ` setCameraImagePosition(float xShift,float yShift);`
  * This allows you to set the x and y position of where the image gets rendered on screen. 

* `getCameraImageBounds()`
  * This returns an [`ofRectangle`](http://openframeworks.cc/documentation/types/ofRectangle/) that contains the dimensions calculations of the scaled camera image. You can use this to help calculate the correct x and y offsets. 

* `setCameraImageDimensions(float x, float y)`
  * If need be, this function will let you set custom dimensions for drawing the camera image. Note that things are set up currently to flip width/height values when in portrait. You can use `getImageCameraBounds` here as well to help figure out the correct dimensions to draw the camera image in. Also keep in mind `ofGetWindowWidth/ofGetWindowHeight` will return the current dimensions of the screen in points which may be helpful as well. 

* `drawScaled(int x, int y, float w, float h)` 
  * A new function for rendering. By default, the camera image will render just using a VBO mesh, this will allow you to alter the default drawing position as well as width and height using an FBO. The parameters are optional; if no parameters are passed in, the values used will be the values that were set using the above functions. 


__If I've solved this issue, will you accept my PR?__ 

If you happen to have an iPad capable of using ARKit and have figured out a better device independent way of correctly rendering the camera image all the time, by all means, yes! As long as it doesn't break anything, I'll be happy to accept any PRs









