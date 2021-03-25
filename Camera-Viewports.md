The wall is run by several computers, each one runs a separate instance of the game. Every instance of the game will only show a cropped viewport of the whole scene. It is recommended to familiarize yourself with the <a href="https://github.com/EPLibrary/UnityWallPackage/wiki/Wall-Specifications">wall specs</a> documentation prior to reading this page.

<p align="center"><img src="https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/ZoneA_DrawFullScreen.PNG?raw=true" alt="alt text" width="50%"></p>


## CameraMatrix.cs
The Camera Matrix script is a helpful tool that will crop the camera according to the selected zone and screen. It must be attached to the main camera in the scene. 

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
  <td>Determines whether to draw a wireframe of the selected zone and display over the game view. The wireframe is only drawn in the editor, and will never be drawn at runtime.
</tr>
<tr>
  <td><b>Draw Material</b></td>
  <td><i>Material</i></td>
  <td>The material used to draw the wireframe.</td>
</tr>
</table>



The CameraMatrix.cs script will chop the camera into the selected viewport at runtime.
The user can select which display they would like to view. When the application is run, it will crop the camera matrix to only show the selected view port. 

<img src="https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/ZoneA_DrawMT2.PNG?raw=true" alt="alt text" width=400> <img src="https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/ZoneA_RunMT2.PNG?raw=true" alt="alt text" width=400>