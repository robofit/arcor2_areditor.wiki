In constrained industrial environments, where it might be hard or even impossible to reach certain poses within a workspace or when the user cannot work with the digital content due to occlusions, bad viewpoints, etc., there is a possibility to switch temporarily to a non-immersive virtual reality (VR mode), enabling the user to see the workspace from any angle and distance.

<img src="https://github.com/robofit/arcor2_areditor/wiki/images/tio-intro.jpg" width="1000"> | <img src="https://github.com/robofit/arcor2_areditor/wiki/images/vrmode.png" width="1000">
:-------------------------:|:-------------------------:

The switch to the VR mode can be done through the [AR-related settings](https://github.com/robofit/arcor2_areditor/wiki/Editor-(Common)#ar-related-settings) (VR Mode switch button) of the Main editor settings. 

[[/images/leftMenuMainSettings.png]] [[/images/mainSettingsMenuAR.png]]

A virtual counterpart of the real workspace is displayed (if its model exists and is integrated), otherwise detected planes along with all models present in the scene are displayed. A user can move the virtual camera using the three on-screen joysticks (one for moving the camera in the axis perpendicular to the ground, second for moving in the plane parallel to the ground, and third
for rotating the camera). On top of that, the virtual camera copies the motion of the physical tablet. That means the user can move the VR camera using the joysticks to the position where they want to operate and then continue the work by moving the tablet physically, just like when they are in AR.

[[/images/ar_vr_intro.jpg]]
