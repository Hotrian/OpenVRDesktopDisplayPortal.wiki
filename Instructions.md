# This Document is Under Construction.

**The following is a list of instructions and controls for OpenVRDesktopDisplayPortal.**

====
### Quick Start
- Select an Application in the Top Left, as well as control the cropping and width/height of the target application
- Control the Overlay's position and rotation in the Bottom Left
- Control the Overlay's transparency, scale, and animation in the Bottom Right.
- Save and Load profiles in the Top Right.
- Advanced settings under "Additional Settings" button in the Top Left. Click again to close.

====
### Table of Contents

====
### Desktop Control Key
![example](http://i.imgur.com/dtFjbF8.png)

**Almost all elements will give you relevant hints if you hold your cursor over them.**

**All of the Input Fields can be adjusted by holding your cursor over them and using the Scroll Wheel.**

**The Sliders can also be adjusted using the Scroll Wheel.**

1. This doesn't do anything as of v1.0.6, but in future versions you will be able to select different "modes".
2. This Dropdown allows you to select the Target Application that will be mirrored into an Overlay in VR.
3. This Dropdown controls the Capture FPS. 24FPS should be sufficient for any video.
4. This Dropdown controls the Capture Mode. Currently only GDI Direct and GDI Indirect are enabled. Some applications can only be captured in GDI Indirect, but GDI Direct is recommended because it is faster.
5. This Panel controls the Position of the Overlay. The Input Fields are linked to the Sliders. Changing the value in the Input Field will recenter the Slider so that it ranges -2/+2 from the Input Field. From top to Bottom these are X, Y, and Z. Relative to facing forward in your play area, X is Left to Right, Y is Up and Down, and Z is Forwards and Backwards.
6. This Panel controls the Rotation of the Overlay. Like the Position panel, the Input Fields and Sliders are linked, however the Sliders range from -360 to +360, and they are not recentered when you use the Input Fields. From top to bottom these are Pitch, Yaw, and Roll.
7. This Dropdown controls the "Anchor Device". This allows you to switch the Overlay from being World Attached, Screen Attached, or Attached to one of the controllers.
8. This Dropdown controls the "Base Position" for Controller Overlays. This should make it easier to put Controller Overlays right where you want them.
9. This Button swaps the "Left" controller for the "Right" one when using a Controller Overlay. This has no effect except in OVRDDP; it does not swap the devices in SteamVR or any other game.
10. This Panel controls Saving and Loading Profiles. To save a new profile. select "New.." from the Dropdown and press Save. This will enable the lower controls which allow you to name the new profile and finalize saving. To Delete a profile, select it and press the Delete button Twice. Once to initiate the deletion process and again to Confirm.
11. This Input Field controls the Transparency of the Overlay where 0 is invisible and 1 is fully solid.
12. This Input Field controls the Scale of the Overlay in meters.
13. This Dropdown controls whether or not an Animation is being used. Animation occurs when you look directly at the Overlay from the front side.
14. This Input Field controls the end transparency when it is being animated.
15. This Input Field controls the end scale when it is being animated.
16. This Input Field controls the rate at which the transparency changes when it is being animated.
17. This Input Field controls the rate at which the scale changes when it is being animated.
18. This Button controls whether or not the size of the Target Application's window is locked. You can configure the size using the Input Fields marked as 21.
19. This Button opens the Additional Settings panels. See Below for more information on Additional Settings.
20. These Input Fields control the Crop settings for the Capture Region.

====
### VR Specific Controls
- If a Click API is enabled (see [Additional Settings](https://github.com/Hotrian/OpenVRDesktopDisplayPortal/wiki/Instructions#additional-settings) #1), you can aim at the overlay and pull the trigger to send a Left Click, click the Touchpad to send a Right Click, or click the Grips to send a Middle Click to the Target Application.
- If Grab is enabled (see [Additional Settings](https://github.com/Hotrian/OpenVRDesktopDisplayPortal/wiki/Instructions#additional-settings) #9) you can Grab the Overlay by touching it with your controller and pressing and holding the trigger on that controller. While Grabbing you can move/rotate the Overlay as well as start a Scale action.
- If Scale is enabled, you can Scale the overlay by first Grabbing it as mentioned in the last step, then holding the trigger on your other controller and moving the controllers further apart or closer together.

====
### Selecting an Application

====
### Putting the Overlay where you want it

====
### Adjusting the Overlay's Size and Transparency

====
### Saving/Loading 'Profiles'

====
### Additional Settings
![example2](http://i.imgur.com/KMfEPmG.png)

1. This Dropdown controls the Click API used when you aim at the Overlay in VR and pull the trigger. SendInput is the most reliable, and works on every application that has been tested, though OVRDDP must be launched as Admin to simulate clicks to some applications.
2. This Toggle controls whether or not the Target Application will be brought to the front when you aim at the Overlay in VR. This can be useful primarily in combination with 3.
3. This Toggle controls whether or not the Desktop Cursor is moved to match your aim in VR. In combination with 2, this allows for the Target Application to respond to your aim, such as highlighting buttons when you aim at them.
4. This Toggle controls whether or not the Desktop Cursor will be visible from VR. When this is Enabled, you can move your actual cursor over the Target Application and the cursor in VR will move to match it, as long as you are not currently aiming at the Overlay.
5. This Toggle controls whether or not the Target Application will be brought to the front when your actual cursor moves over it. This can help a lot with interacting with the window without removing the HMD, as it will always move to the top so you can click on it, instead of fumbling around with Alt+Tab until it is on top.
6. This Toggle controls whether or not the cursor will auto-hide when you stop moving the actual cursor for a few seconds, but it is still hovering over the Target Application.
7. This Toggle controls the Filter Mode used on the captured image. This can make the picture a lot smoother, and can make the Overlay look a lot nicer. 'Point' Filtering is the same as No Filtering.
8. This Dropdown controls the image used on the Backside of the Overlay. This can make the Overlay feel a bit more 'physical' as it has a front and backside. You may want to select "None" if your goal is to attach the Overlay to the backside of one of your controllers, that way when you turn it away from you it becomes completely invisible.
9. This Toggle controls whether or not the "Grab" action is enabled in VR.
10. This Toggle controls whether or not the "Scale" action is enabled in VR.
11. This Button controls the Color of the Outline of the Overlay when no other color is being used. You can use this to add an Outline to the Overlay so that it is a bit more visible. Click the Button to open the Color Picker.
12. This Button controls the Color of the Outline of the Overlay when you are aiming at it, or when your actual cursor moves over the Target Application if 4 is enabled.
13. This Button controls the Color of the Outline of the Overlay when one of your controllers is touching it, or when you are performing a "grab" action.
14. This Button controls the Color of the Outline of the Overlay when you are performing a "scale" action.
15. This Toggle controls whether or not Haptic Feedback will be used. If Enabled, the controller will rumble a bit when you aim at the overlay, when you touch it, and while you are scaling it.
