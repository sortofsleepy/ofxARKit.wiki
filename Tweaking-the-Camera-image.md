~~(11/3/2017 - There may be a cross device solution now, not sure when [this](https://developer.apple.com/documentation/arkit/arframe/2923543-displaytransform) was added but will be looking to add this in the not too distant future.)~~

(11/9/2017 - I was dumb and forgot I already started to work that function in! 😝  - currently working towards matching the functionality in the Metal examples) 

With ARKit, Apple has taken no steps to provide a feed to the camera image that's getting processed and giving users an easy API to use to render that image. Sadly all of that work needs to be done by hand. (╯°□°）╯︵ ┻━┻

Not that it's bad or anything, part of me understands why, part of me also wondering why not, since, how much camera image manipulation does one expect to do in an augmented reality application anyways. 

ofxARKit provides a way to render that camera image, albeit with a few minor hitches if you're not on an iPhone. 

__General Notes__
* It would appear that ARKit will always be capturing new information at 1280x720. This appears to be the case regardless of device and orientation of the device.
* iPhone 6S and 7 are the only fully tested devices. They've been shown to re-render the image correctly without any need to make adjustments. It's assumed that other A9 equipped iPhones should perform the same.
* iPads have been partially tested, but not to the same extent due to lack of a device on hand. 
* given that, on iPads, there may be an odd offset of the camera image due to trying maintain the proper aspect ratio
* The current method gets us most of the way there, but it's been reported that on iPads, the image may still be off. 

__What do I do if I need to re-orient my camera image?__

Given that it's unlikely I'll be able to fully test on an iPad anytime soon, the ARCam class provides some helper methods to allow users to custom adjust the rendered camera image as necessary. 

* ` setCameraImagePosition(float xShift,float yShift);`
  * This allows you to set the x and y position of where the image gets rendered on screen. 

* `getCameraImageBounds()`
  * This returns an [`ofRectangle`](http://openframeworks.cc/documentation/types/ofRectangle/) that contains the dimensions calculations of the scaled camera image. You can use this to help calculate the correct x and y offsets. 

* `setCameraImageDimensions(float x, float y)`
  * If need be, this function will let you set custom dimensions for drawing the camera image. Note that things are set up currently to flip width/height values when in portrait. You can use `getImageCameraBounds` here as well to help figure out the correct dimensions to draw the camera image in. Also keep in mind `ofGetWindowWidth/ofGetWindowHeight` will return the current dimensions of the screen in points which may be helpful as well. 


__If I've solved this issue, will you accept my PR?__ 

If you happen to have an iPad capable of using ARKit and have figured out a better device independent way of correctly rendering the camera image all the time, by all means, yes! As long as it doesn't break anything, I'll be happy to accept any PRs









