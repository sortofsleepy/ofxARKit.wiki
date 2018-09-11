commit 5b444bf7a77a5eb0a112948b67df8b36f85c693f

Merge: 51ca8cd 0c00065

Author: Joseph Chow <joe@xoio.co>

Date:   Tue Sep 11 05:30:02 2018 -0400

    Merge branch 'develop'

***

commit 0c00065615c8d4853420dfe9feb89a296770e802

Merge: 2195ceb 774bf99

Author: Joe <sortofsleepy@gmail.com>

Date:   Tue Aug 7 04:11:20 2018 -0700

    Merge pull request #60 from sortofsleepy/camera-refactor
    
    Camera refactor - using Metal based camera rendering now.

***
commit 774bf9985e4837c9ead0ed5fa0e1ebd6cfb4ebdf

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Sat Jul 28 10:18:08 2018 -0700

    Finish double checking most examples and ensuring new file structure + namespaces work. Add lighting related functions to ARProcessor. Also regenerate documentation.
***

commit 851ec914c799031ef186e9231b2356b467e42940

Author: Joe <sortofsleepy@gmail.com>

Date:   Fri Jul 27 15:19:27 2018 -0700

    Update README.md
***
commit a6ceba49be6854607e5f5091c8e9adb216cf24fa

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Fri Jul 27 15:15:52 2018 -0700

    - more cleanup work and re-adding old functionality.
    - start to update readme.
***
commit 07288720da4d2d50540c4f9935c0448b41d91b30

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Fri Jul 27 14:51:29 2018 -0700

    More cleanup and refactoring
    
    - add Metal related frameworks in addon config file
    - update name spacing so things make more sense and are less likely to conflict.
    - start to update anchor manager example

***
commit 0e46d6ee3bf70898e5ae871d24d52b3801494f12

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Fri Jul 27 10:40:28 2018 -0700

    cleaning up, Camera class now extends MetalCameraRenderer
***

commit c8e22e364fe9a3eadb80c3d97a42a83c24eaf559

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Fri Jul 27 09:20:10 2018 -0700

    starting to fix up viewport issues
***
commit 0a44480da007037bbfa66686ae024a7d52dcd306

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Thu Jul 26 17:50:32 2018 -0700

    clean up of MetalCam and moving shared pixel buffer creation code to another location cause it didn???t have to be in a loop as it turns out despite earlier testing.
***
commit 2d19894b5e6ec183ab3365ebd73f34040cc04b4f

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Thu Jul 26 17:28:38 2018 -0700

    Fixes to Metal based camera + starting to refactor examples to adjust to semi-new structure
    
    - fix how Metal based camera is rendering, setup separate MTLTexture using shared pixel buffer and render into that texture instead of the default.
    - adjust ARProcessor to use new camera
    - add Camera class for integrating       Metal based camera
***
commit 214dedf6fb1e27d9e8edaf566c5bf4e1581cc5ae

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Thu Jul 26 09:58:53 2018 -0700

    add MetalCam example
***
commit b7fcf4c5dcecac1c51746af3435696457f8db9c7

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Thu Jul 26 09:08:48 2018 -0700

    Add Metal based camera renderer + start to re-org things a little bit
***
commit 2195cebddffbb0043b5d0d7f431fbf28713c381c

Author: Sage Jenson <andrescuervor@gmail.com>

Date:   Thu Jul 19 19:46:09 2018 +0200

    Add getBlendShapes & toGlmMat4
***