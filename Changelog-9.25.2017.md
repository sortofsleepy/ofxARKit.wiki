__537c3a81b8dbec92fafffb5e90a7e83ecb9e245f__
* Remove perspective correction flag that was used for testing

__bb48aef96d812e6f69053719b1055aef199dc1ce__
* Merge branch 'develop'

__e986e3bbfbd74d271d0fbd56553be7b439b00dc9__ 
* update api to remove zoom level adjustment function - regenerate docs

__7d7a84cc3dc657fc19f96fbbe2c67b31d48c0c2d__
* Remove camera correction example - add orientation change events to anchormanager example

__f04812ba8a33cb36d6c0a7c56e61e50491f58808__
* Cleaning up some things + restore example

__31f8e49b3e9ef21dc6079dc0bc42b70dea05f6c1__ 
* Continue to fix up face up/down behavior for camera.

__6354c321c31a3c678710ed44b2098512e1e006e7__
* Fix inconstancies in the image cropping that can occur depending on how you start an ARKit app

__74dfdfd6f0b8f7ad93c5a68403f0081cf7923e54__ 
* Clean up scaling code - start to think about how to approach face up/down states

__ec8eebc3d9ab606d661a1a12c9b0abacd178e40d__
* More tweaks to scaling calculation for camera image.

__0bc180adb5aaadce4f277a4ff2bd4a3b5cfb4902__
* More tweaks to how to draw the camera image. - remove un-needed code from shader.

__c8685ce577f36f5f540dbeba051f61209bb1eb50__
* trying new way of drawing camera image

__853c5c8172aac70b4ef99d6242c29917fa64d883__
* Make sure viewport size is updated with orientation changes.

__5ac04e0cdb4d89643b7d262a45ce5830f18305de__
* fix pixelated camera image

__7102dbd220a108a2652ca3e84c13addf6350ac8a__
*  Clarify comments and update documentation to be more detailed(as well as include new functions)

__e1bec494637b2707d6450655e2a1127e8a81b819__
* Merge branch 'camera-correction' into develop

__8adb5b05551738ac4595c54cf27fadb4a6f09c43__
* Fix interface orientation settings to use a more robust method of detecting the new interface given the bizarre issues with the other method.

__6e3797672611f1d59292cb959c59054d2fad7767__
* Update comments a bit

__af0cd0ed111e84fd332e416c085c742c52234cf7__
* Bugfixes to camera and utils

__64e6b4de26dacdd1dd71f76e1a9c2e56dc9d4ec5__
* Clean up, tidying up and bug fixes of orientation and aspect ratio handling

__f06310edc7ba05c91d2854399643e8b835de4a50__
* revert example app change - oopsie

__6987ebd740333d4312166fd932dd58cd7395a722__
* Trying to come up with better way of dealing with compensating for image distortion.

75a5992b0c4f19e6fb919118daaaf04f8529e6b8 Update README.md

__91ca52dbc0678f6a30d578cdd718c64782ea27b2__
* Clarify readme

__1993f061a1cecc22d3a1200bf89447a72ff6c42b__
* ARCam + ARUtils changes.

__6eb4873bb9d206d299b39cd644d8e909008f3efa__
* Trying to address camera distortion again. Mostly in ARCam

__8d1e2f2ae940847da0501aadad4789f32b231d74__
* Change ARCam to create camera plane with openFrameworks calls to try and fix occasional gray screen

__c2512f01af679328075e30b543b894842abffa68__ 
* Hopeful fixes to occasional rotation glitches flipping the image + fix scaling code a bit since hack isn’t needed anymore.

__8c4d4a099b41f8a19d2f00be620295a1fbdc16ba__ 
* Move `trackingState` setting out of debug mode if statement

__75ced66f0e2054de76d05ae260ca2593489e100d__ 
* Add tracking state calls to allow users to get the processing status of ARKit. Misc cleanup as well.
