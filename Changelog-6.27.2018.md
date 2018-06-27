commit b30e065efa5f16884c8e08bf03fd548ade68d21c

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 11:49:38 2018 -0500


    Added userdata to gitignore

***

commit e948144b0e8ecd0902bc74d248c1a4ec1cbd08ba

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 11:50:45 2018 -0500

    iOS 11.3 updates: camera res, autofocus, and multiple types of plane detection (WIP)

***

commit 49c5ba3991d53e5c4f721fee5fcedabfd041be51

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 11:51:17 2018 -0500

    Adding WIP vertical planes example. Need to test multi-type tracking—possible?

***

commit 6566c281c0b5c35e6029fd53598a1ba67073586f

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 11:57:33 2018 -0500

    Wrapping non-working-anyways plane geometry to fix errors on earlier iOS

***

commit 38d5f2467353fe1d9625ec9f49b37c0c28057148


Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 12:09:59 2018 -0500

    Bug fix for unassigned variable

***

commit e09d01d1185b500b3922037d2c8e8b2dedb1b7cf

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 12:10:33 2018 -0500

    Cleaning up example slightly

***

commit dfde8a93fa453476bd5c39bca6220d624f42049e


Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 12:11:15 2018 -0500

    Bug fix for unassigned variable

***

commit 0874143d494b8efe47deb759a1664d4bbef1cd2f

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 12:11:57 2018 -0500

    Removed some of my debugg logging

***

commit b45cfe41367f4cd03b0240e49f5df0ca53c8c406

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 12:17:20 2018 -0500

    Turning on 'shouldUpdatePlanes'

***

commit ce951252ec3f5e5a7a826e6041421d55c9c51718

Merge: 0874143 b45cfe4

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 12:21:27 2018 -0500

    Merge

***

commit b595d05732faf62ee5e00b91e2311e7a11a8764c

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 12:24:55 2018 -0500

    Remove a little more excessive logging

***

commit 07b08fc0c433359dbc89b1642edc9823b70a0a94

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 20:33:23 2018 -0500

    Getting started on image recognition example

***

commit fdffc5f2d8959647b8e4bf16b7556de56791af55

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 20:34:14 2018 -0500

    Confirmed plane detection works with both vert and horizontal at same time

***

commit a35f6a3b86db869b93c852f4a1955fe04426b244

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 21:47:59 2018 -0500

    Renamed plane example to be about showing off meshes

***

commit acfaed39bba1083caea4095ca59e44a8faabeebb

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 21:48:18 2018 -0500

    Meshes in Plane detection working

***

commit 478feecd63bd3dc80c470c8f865777eeedd05f8a

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 22:03:34 2018 -0500

    Working (basic) image recognition example

***

commit c882b3bed7ff524a50e83fd57c322b9e4d4bf9bf

Merge: 478feec a846ca7

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sat Feb 10 22:07:07 2018 -0500

    Merge in change from develop

***

commit 1b082cb8a1eb923a4d1ff45875594a4dd15b6533

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sun Feb 11 16:10:54 2018 -0500

    WIP cleanup of dead planes

***

commit d855240e79d55401c4e411f1692eaededf3a6dc9

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sun Feb 18 15:34:53 2018 -0500

    Added new methods to ImageAnchors, including methods to get names

***

commit af30feaeac93210192daabb3c6ae06c217cf0dc9

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sun Feb 18 15:35:51 2018 -0500

    Updated Image Recognition example to show how to get names, associate them with content

***

commit d3216a2e93bbadae0decb861f9ce9424245070d5

Author: Brett Renfer <brett@robotconscience.com>

Date:   Sun Feb 18 15:45:51 2018 -0500

    Added preprocessors for iOS version 11.3+

***

commit 20d38898521b708af4ccb21934dd489063836f65

Merge: a846ca7 d3216a2

Author: Joe <sortofsleepy@gmail.com>

Date:   Sun Feb 18 17:39:42 2018 -0500

    Merge pull request #38 from robotconscience/feature-11.3-stuff
    
    Feature 11.3 stuff

***

commit b500fa64dc07c2d248f48c891eb33d262796d266

Merge: 20d3889 4a5d968

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Sun Mar 11 16:42:47 2018 -0400

    Merge branch 'develop' into 11.3
    
    add ifdefs around face tracking code.
    
    # Conflicts:
    #       src/ARAnchorManager.h
    #       src/ARAnchorManager.mm
    #       src/ARObjects.h
    #       src/ARProcessor.mm

***

commit 3ef67e4ca1d9b35c1104f60aec160f6365cbcd64

Author: Joseph Chow <joe@xoio.co>

Date:   Sun Mar 18 20:30:23 2018 -0400

    beginnings of an asset catalog helper

***

commit d5aafddb2ebcba64b7ecbdaf73655d2a85c005e4

Merge: 3ef67e4 7bcb41f

Author: Joseph Chow <joe@xoio.co>

Date:   Sun Mar 25 20:08:32 2018 -0400

    Merge branch 'develop' into 11.3
    
    # Conflicts:
    #       example-anchormanager/example-anchormanager.xcodeproj/project.xcworkspace/xcuserdata/joschow1.xcuserdatad/UserInterfaceState.xcuserstate
    #       example-basic/example-basic.xcodeproj/project.xcworkspace/xcuserdata/joschow1.xcuserdatad/UserInterfaceState.xcuserstate
    #       src/ARProcessor.h
    #       src/ARProcessor.mm

***

commit bbcb47063296ce39e11bf20bc86c943964ac17b4

Author: Joseph Chow <joe@xoio.co>

Date:   Sun Mar 25 20:10:32 2018 -0400

    Just a touch more work on asset catalog builer
    
    - figure out better way of writing json into files
    - can figure out dimensions of pngs and jpgs
    - remove section for looking requirements
    - tweak messaging a little

***

commit 888dc4622a07cb83b4a3507b701d80259bae5606

Author: Joe <sortofsleepy@gmail.com>

Date:   Mon Apr 30 05:14:27 2018 -0400

    Finish things up finally + fix pathing issues.

***

commit 346c05d637a3116f68bd63788035f29e69623513

Author: Joe <sortofsleepy@gmail.com>

Date:   Mon Apr 30 05:15:26 2018 -0400

    add some new helper functions

***

commit 2e4c36562d6a83ab2e8333cc9c08d1b9d30f018f

Author: Joe <sortofsleepy@gmail.com>

Date:   Mon Apr 30 05:17:42 2018 -0400

    Update readme.md

***

commit 43ac534f776d509e1993d2a24540496b57764f7a

Author: ISHII 2bit <i@2bit.jp>

Date:   Mon May 7 22:40:48 2018 +0900

    add forgotten include...

***

commit ad68f696fea7b8e1dbe5db4b0e2e34a0aeeb9a0c

Author: ISHII 2bit <i@2bit.jp>

Date:   Mon May 7 22:49:40 2018 +0900

    add addon_config.mk
    
    import ARKit.framework automatically.

***

commit ea7e182534c07b7f805fa3232f7e3264eb5c8812

Merge: 7bcb41f 43ac534

Author: Joe <sortofsleepy@gmail.com>

Date:   Mon May 7 19:59:21 2018 -0400

    Merge pull request #46 from 2bbb/develop
    
    add forgotten include.

***

commit ea05734884c9fa77ac7e62243c56acfab7efc461

Author: Joe <sortofsleepy@gmail.com>

Date:   Mon May 7 20:03:10 2018 -0400

    Update addon_config.mk
    
    giving credit where credit is due!

***

commit d7d6724db1c449ce15cb2f0c385254235331c368

Merge: ea7e182 ea05734

Author: Joe <sortofsleepy@gmail.com>

Date:   Tue May 8 09:37:21 2018 -0400

    Merge pull request #48 from 2bbb/dev/addon_config.mk

***
    
    add addon_config.mk (PR for develop)

commit 88106e1fc2b76cc2d8a5afb1d5792638cff1bd49

Merge: d7d6724 2e4c365

Author: Joseph Chow <joe@xoio.co>

Date:   Sun May 13 19:37:57 2018 -0400

    Merge branch '11.3' into develop

***

commit bd5a6d4954692b14bc1e07e371e3e816b1269665

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Fri Jun 22 11:40:14 2018 -0700

    Starting to test and fix things up
    
    - remove some 11.3+ functions for now, not sure why they’re missing things, but maybe a bad merge earlier
    - start to fix up examples and ensure they can compile on 11.4+ and oF 0.10.0, starting by rebuilding example-basic

***

commit c19c183f8f0243aa6625b87a2e61b03c6fd6157e

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Sat Jun 23 12:14:56 2018 -0700

    - rebuild lighting and anchor manager examples (also fix lighting example not rendering correctly)
    - minor include addition to ARSessionSetup

***

commit 75ba945f726913bef82199ce48f74c6dc2110255

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Sun Jun 24 14:01:21 2018 -0700

    - finish re-building project examples (will get added with next commit. I screwed up here heh)
    - update ARProcessor with some missing methods.
    - update readme

***

commit a0c2b264371721c1fb4747377143ebef9b0fd906

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Sun Jun 24 14:02:37 2018 -0700

    adding additional files from last commit

***

commit 7c94a8dc37d1a3dfe2189336852f83df1b861003

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Sun Jun 24 15:36:00 2018 -0700

    starting to rebuild image recognition example

***

commit 7342e3fa638a9f879b87408febcf78360f8e398a

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Mon Jun 25 09:07:02 2018 -0700

    Whoops! Looks like I had to rebuild the image recognition example too (coulda swore it built yesterday)
    
    - rebuild image recognition example
    - add necessary functions to properly sort through image anchors
    - tested to verify image recognition works.

***

commit c38ef5988d0a781d5c4ce929ac1666266507a631

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Mon Jun 25 12:03:28 2018 -0700

    continuing to fix up code for image-recognition example, also updating some code that got broke during a merge
    a few months back in relation to image recognition + other areas.
    (refer to b500fa64dc07c2d248f48c891eb33d262796d266 for comparison)

***

commit 0622730e7a767adda2236665d65c0510add3cbeb

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Mon Jun 25 13:27:09 2018 -0700

    - better attribution
    - continuing to fix borked merge

***

commit 0e9eaaaff6a53ff30d2bd85ce102580e61b64f09

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Mon Jun 25 15:55:18 2018 -0700

    Update drawPlanes and finish up image recognition example
    
    - `drawPlanes` should be the default function to use when drawing planes now.
    - re-add readme for image recognition example with minor tweaks
    - finish up image recognition example so it works.

***

commit f49246ab25016c9d629ecb76c9c0de828fd24424

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Mon Jun 25 15:57:35 2018 -0700

    minor comment update

***

commit 7be3dec2665e4af932fdb7bd2cedaa50598e4841

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Mon Jun 25 16:00:18 2018 -0700

    finish fixing merge borking(I think)

***

commit bdfdfbfcb389b320e5e6f384f351677fd6bcd49c

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Wed Jun 27 13:48:18 2018 -0700

    final cleanup for now
    
    - remove mesh plane example(in hindsight this is probably a little redundant so removing for now)
    - re-generate docs
    - re-add updated readme for some examples
    - remove old projects.

***

commit dd6e6e40024258b63af285277133e756971ab733

Merge: 4f07e68 bdfdfbf

Author: Joseph Chow <sortofsleepy@gmail.com>

Date:   Wed Jun 27 13:54:04 2018 -0700

    Merge branch 'develop'
