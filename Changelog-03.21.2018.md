- commit 4f07e68f74b376ff20280144bbc5fc7d0f651390
- Merge: 460081f 7bcb41f
- Author: Andres Cuervo <andrescuervor@gmail.com>

Date:   Wed Mar 21 14:06:38 2018 -0700

    Merge pull request #43 from sortofsleepy/develop
    
    Merge develop branch 3/21/2018 into master

---
- commit 7bcb41f8202e4ebea5c67ade08c676dda98ec6cc
- Merge: 34ae3bd 460081f
- Author: Andres Cuervo <andrescuervor@gmail.com>

Date:   Wed Mar 21 12:52:28 2018 -0700

    Merge branch 'master' into develop

---
- commit 34ae3bd2402b5549523b7b4095dc028cf0b57010
- Merge: 4a5d968 477dcdc
- Author: Andres Cuervo <andrescuervor@gmail.com>

Date:   Wed Mar 21 12:30:06 2018 -0700

    Merge pull request #42 from sortofsleepy/fix-face-tracking-indices
    
    Add getFaces() + header fixes

---
- commit 477dcdc4249f761cc57411e2476ce8a2bbc51b83
- Author: Andres Cuervo <andrescuervor@gmail.com>

Date:   Wed Mar 21 12:06:45 2018 -0700

    Use #ifs to test for AR_FACE_TRACKING truthiness

---
- commit 89de9ade1ffee60a3260232dcd723b8dd409fc76
- Author: Andres Cuervo <andrescuervor@gmail.com>

Date:   Mon Mar 19 15:37:11 2018 -0700

    Clean up facetracking files

---
- commit 49d122aa7f0a9d36707e1b2403b38fa03a58d8fe
- Author: Andres Cuervo <andrescuervor@gmail.com>
- Date:   Thu Mar 15 15:19:35 2018 -07


    Add getFaces() + header fixes

---
- commit 4a5d9684d4043f125aeeeb4002ea1dca9a33c469
- Author: Joseph Chow <josephchow@C84-Filippo.home>

Date:   Sun Mar 11 16:10:53 2018 -0400

    add ifdefs around face tracking code to get around Apple oversight which would then require app submisisons to include a privacy policy

---
- commit 460081f9d5d8565bc200777af578817f931d596d
- Merge: b2323ec a846ca7
- Author: Joseph Chow <joe@xoio.co>

Date:   Sun Feb 18 08:13:38 2018 -0500

    Merge branch 'develop'
    
    # Conflicts:
    #       example-anchormanager/example-anchormanager.xcodeproj/project.xcworkspace/xcuserdata/joschow1.xcuserdatad/UserInterfaceState.xcuserstate
    #       example-basic/example-basic.xcodeproj/project.xcworkspace/xcuserdata/joschow1.xcuserdatad/UserInterfaceState.xcuserstate

---
- commit a846ca7d9cec8f65ac351f6ecb7f187d118a2de1
- Merge: 406ffc6 5caafc7
- Author: Joe <sortofsleepy@gmail.com>

Date:   Sat Feb 10 18:13:45 2018 -0500

    Merge pull request #35 from robotconscience/bug-fix-unassigned-var
    
    Bug fix for unassigned variable

---
- commit 5caafc7eb605b83aaa10e2f44b8d43c3247487c9
- Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 17:40:53 2018 -0500

    Bug fix for unassigned variable

---
- commit 406ffc6fce047ee60eb8f9fc3fdf4d0e70d102db
- Author: Joseph Chow <joseph_chow@apple.com>

Date:   Mon Jan 8 11:16:18 2018 -0800

    Update camera drawing methods to default to standard mesh based drawing. Adding a new function called `drawScaled` which renders the camera image as it did before, with the option to pass in new values on the fly for x,y,width and height.
    
    Done to try and fix an odd occasional drop in FPS. Reason for drop unknown but narrowed down to a potential OpenGL related issue

---
- commit 46c6894ec0c5b620a451161b930d4aa2921d3f07
- Author: Joe <sortofsleepy@gmail.com>

Date:   Thu Dec 14 17:46:19 2017 -0800

    remove old commented code

---
- commit c1dcc99172f1a08b1e57b141f8f30fe6c9e3b38c
- Author: Joe <sortofsleepy@gmail.com>

Date:   Thu Dec 14 17:45:45 2017 -0800

    add note about "isKindOfClass" method

---
- commit 0ce16ef224884db491e7b3309d35f907b1e9a59c
- Author: Joseph Chow <joseph_chow@apple.com>

Date:   Thu Dec 14 11:32:00 2017 -0800

    - Fix up example basic a bit better so it makes more sense. (Should address #30)
    - Correct minor issue with debug utils and not drawing a string at the correct x position.