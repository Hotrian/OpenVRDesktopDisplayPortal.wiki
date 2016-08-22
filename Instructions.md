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
### Selecting an Application

====
### Putting the Overlay where you want it

====
### Adjusting the Overlay's Size and Transparency

====
### Saving/Loading 'Profiles'

====
### Additional Settings