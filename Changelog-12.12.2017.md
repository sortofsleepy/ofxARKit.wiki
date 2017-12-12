commit b2323ec607a265449e8dbb61fa7dfbc7beb0fea2

Merge: 3fece7d 5a90a0f

Author: Joseph Chow

Date:   Tue Dec 12 14:13:33 2017 -0800

    Merge branch 'develop'
    
    # Conflicts:
    #       example-basic/example-basic.xcodeproj/project.xcworkspace/xcuserdata/joschow1.xcuserdatad/UserInterfaceState.xcuserstate

***

commit 5a90a0fe1553105d1bbfa0dfc8ed8d034b19a26d

Author: Joseph Chow

Date:   Tue Dec 12 14:11:50 2017 -0800

    Cleaning up and finishing up face stuff. Should address #28 for the most part.
    
    - add more comments!
    - move documentation to `docs` folder and regenerate
    - update thumb
    - finish up face stuff, add built-in ofMesh for rendering
    - clean up ARSessionSetup and remove some un-necessary things.
    - add pass thru to Face updating in ARProcessor

***
commit d04201924475a6817b386421c31d4557a3021ccd

Author: Joseph Chow

Date:   Fri Dec 1 12:17:05 2017 -0800

    starting work on getting face data read

***
commit e12bef6e2cf46296a042de2c009216abb8088ea6

Author: Joe <sortofsleepy@gmail.com>

Date:   Mon Nov 27 16:23:24 2017 -0800

    Update README.md
***

commit 59c52d5e94fe273e3644ec434f153cf940542653

Author: Joe <sortofsleepy@gmail.com>

Date:   Mon Nov 27 16:18:48 2017 -0800

    Update README.md

***
commit 44ef5604ab7c0ffdde7dba7d89f79e54f0a8a9ac

Author: Joseph Chow

Date:   Sun Nov 19 14:26:22 2017 -0800

    Cleanup and taking first steps towards enabling face tracking.
    
    - Clean up debug utils so they can work properly. Include face tracking state in the content now.
    - Update and clean up ARSessionSetup so it’s a little easier to use and also supports enabling face tracking(on devices that support it). Re-work all examples to use ARSessionSetup as well.
    - update ARProcessor to initialize debug info class.

***

commit 20871eff7a092f185bd19c2ba4e0e3ff244ef63a

Author: Joseph Chow

Date:   Tue Nov 14 11:59:54 2017 -0800

    Clean up and some functionality updates
    
    - clean up some code.
    - add the ability to add a callback in anchor manager to run a function when a new plane is found and added.
    - flush out comments a bit more in ARProcessor.

***
commit d3218900d13842ddb6523f0511af8c6fcf6c94dc

Author: Joseph Chow

Date:   Mon Nov 13 21:07:59 2017 -0800

    Add call to allow user to force a particular interface orientation. This allows you to ensure that you’ll always be able to obtain the correct camera matrices, even if the device is locked to an orientation.

***
commit f39c0b931003f5268ba9df83e4e2766a069dd16e

Author: Joseph Chow

Date:   Mon Nov 13 20:56:30 2017 -0800

    Fixes to picking and examples
    
    - clean up picking a bit more, slowly but surly making progress.
    - fix up anchormanager example.
***

commit 02fb120480d09bf6d4a78458c1773e49d33948db

Author: Joseph Chow

Date:   Mon Nov 13 15:37:52 2017 -0800

    - refit camera image to draw into FBO
    - remove bullet example for now - turns out it builds in a simulator but not with a device (╯°□°）╯︵ ┻━┻ , need to figure out why that is.

***
commit 4aeb6144fda741502c57f219ef270db35649f277

Author: Joseph Chow

Date:   Sat Nov 11 17:03:40 2017 -0800

    Fix ofxBulletExample , anchor manager example, minor updates.
    
    - fix example-bullet so it actually compiles properly. Not sure why it wasn’t before.
    - continue cleaning up anchor manager example
    - add ARKit includes into ofxARKit.h
***

commit 4423407d7dcc0817c6f1a4c71de6ec2ea76c69a9

Author: Joseph Chow

Date:   Wed Nov 8 14:54:33 2017 -0800

    More fixes to various things. Also moving camera image drawing to straight mesh drawing
    
    - Camera image is no longer being drawn in an FBO, but instead being drawn directly like in the metal example
    In an attempt to come up with a multi-device fix for skewed and distorted camera image.
    - ARCam now has a `getTexture` function to retrieve the camera image as a texture if necessary.
    - turns out I flubbed on anchor manager example at some point and got things confused. Starting to fix that
    - continuing to fix point picking with anchors.

***
commit 8762ae5940935aabceeb855ac9a8f8e45f6af850

Author: Joseph Chow

Date:   Mon Nov 6 16:52:48 2017 -0800

    Working towards better screen->world coordinate anchor adding. (I know that makes the branch name confusing now :/ )

***
commit 87268828985df3970684ec73f893ea3467a89ca1

Author: Joseph Chow

Date:   Fri Nov 3 12:46:27 2017 -0700

    Making some adjustments to camera image - trying to follow example Metal based app.

***
commit c2ce449536ce27e3a80bf74bd069d87546076227

Author: Joseph Chow

Date:   Wed Nov 1 16:43:10 2017 -0700

    Add function to draw a specific plane from the planes currently being tracked.

***
commit d680044b028003470933484d1b5d7a57ecbba4bb

Author: Joseph Chow

Date:   Wed Nov 1 16:40:29 2017 -0700

    Start work on a new example. Minor tweaks to anchor manager
    
    - start working on a simple example with planes
    - adjust anchor manager so that you can limit the number of planes being tracked.
