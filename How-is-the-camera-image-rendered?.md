With ARKit, Apple has taken no steps outside of their own framework to provide a feed to the camera image that's getting processed and giving users an easy API to use to render that image. Sadly all of that work needs to be done by hand if you're building a custom renderer. (╯°□°）╯︵ ┻━┻

ofxARKit provides a way to render that camera image, by simultaneously utilizing Metal to process the camera image and transferring that information to the OpenGL side of things. 

There are some minor hiccups though to keep in mind. 

* When creating a new project, the `.metal` file that contains the shader for processing the camera image is for some reason, marked as a data file instead of a metal shader source. Also, the file is not included in the list of compiled sources. You'll have to change how XCode views that file as well as add it to the list of compiled sources. 
* At the moment, though rare, if an orientation change is occurring as the camera is just starting up, you will likely hit a GPU error and have to restart the app. 
* The converted texture is by default, inverted on the Y axis. If you grab the camera texture to use for something else, you'll have to make sure to flip the Y axis yourself as there doesn't appear to be a way to do it by default. 


