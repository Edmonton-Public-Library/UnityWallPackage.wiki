The wall is run by several computers, each one runs a separate instance of the game. Every instance of the game will only show a cropped viewport of the whole scene. It is recommended to familiarize yourself with the <a href="https://github.com/EPLibrary/UnityWallPackage/wiki/Wall-Specifications">wall specs</a> documentation prior to reading this page.

<p align="center"><img src="https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/ZoneA_DrawFullScreen.PNG?raw=true" alt="alt text" width="50%"></p>


## Chop.cs
The Chop script is a helpful tool that will crop the camera according to the selected zone and screen. It must be attached to the main camera in the scene. 

## Setup

Note, if you are using the EPLCamera prefab as your main camera, you will not need to follow these steps.
> * Add the Chop.cs script to your main camera in the scene. The script is located at Assets/Scripts/Tools/Chop.cs.
> * Add a child component to you Camera with the  

### Parameters
The values set in the inspector will only affect the camera in the editor. In order to apply the values to a built executable, the game must be started from a <a href="https://github.com/EPLibrary/UnityWallPackage/wiki/Testing#bat-files">bat files</a> that sets the proper <a href="https://github.com/EPLibrary/UnityWallPackage/wiki/Testing#camera-arguments">camera arguments</a>. 



<table>
<tr>
  <td><b>Zone</b></td>
  <td><i>Zone Enum</i></td>
  <td>Specifies which <a href="https://github.com/EPLibrary/UnityWallPackage/wiki/Wall-Specifications#the-zones">zone</a> the viewport should represent.</td>
</tr>
<tr>
  <td><b>Editor Display</b></td>
  <td><i>Integer</i></td>
  <td>The selected viewport. At runtime, the camera will be cropped to display only this viewport. 0 represents a full screen. 1 represents the first Planar in the zone, as the values increment they will cycle through each Planar, then each set of Multitactions from left to right.</td>
</tr>
<tr>
  <td><b>Draw Zone</b></td>
  <td><i>Boolean</i></td>
  <td>Determines whether to draw a wireframe of the selected zone/display over the game view. The wireframe is only drawn in the editor, and will never be drawn at runtime.
</tr>
<tr>
  <td><b>Draw Material</b></td>
  <td><i>Material</i></td>
  <td>The material used to draw the wireframe.</td>
</tr>
</table>

In the images below, the integers represent the associated **display** viewport values.

<img src="https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/ZoneAViewPorts.PNG?raw=true" alt="alt text" height=268> <img src="https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/ZoneBViewPorts.PNG?raw=true" alt="alt text" height=187>

### Example

The user selects the camera object in the scene to modify it in the inspector. On the Camera Matrix component, they selects Zone A, and sets the display value to 4. This represents the 4th viewport, which is the 2nd set of MultiTactions.
<br />When the game is run, the camera is cropped, and the game view only shows the selected display.

<img src="https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/ZoneA_DrawMT2.PNG?raw=true" alt="alt text" width=400> <img src="https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/ZoneA_RunMT2.PNG?raw=true" alt="alt text" width=400>