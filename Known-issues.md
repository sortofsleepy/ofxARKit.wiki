There are some known issues currently that appear to be out of my control. I may revisit things but for now, just assume that these things will not be addressed.  

__`UIInterfaceOrientationPortraitUpsideDown` and `UIDeviceOrientationPortraitUpsideDown`__
* Currently, it appears these events don't get properly triggered for some reason. openFrameworks will register that the event occurred, but does not appear to pass that through to the OS side of things and the actual event animation never happens. It's currently unclear as to what is causing this.