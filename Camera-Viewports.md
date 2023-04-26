The wall is run by several computers, each one runs a separate instance of the game. Every instance of the game will only show a cropped viewport of the whole scene. It is recommended to familiarize yourself with the <a href="https://github.com/EPLibrary/UnityWallPackage/wiki/Wall-Specifications">wall specs</a> documentation prior to reading this page.

<p align="center"><img src="https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/ZoneA_DrawFullScreen.PNG?raw=true" alt="alt text" width="50%"></p>


## Chop.cs
> The Chop script is a helpful tool that will crop the camera according to the selected zone and screen. The camera modifications only happen at runtime.

## Setup

> * Add the Chop.cs script to your main camera in the scene. The script is located at Assets/Scripts/Tools/Chop.cs.
> * Make sure your camera is tagged as the MainCamera.

## Parameters
> The values set in the inspector will only affect the camera in the editor. In order to apply the values to a built executable, the game must be started with the proper <a href="https://github.com/EPLibrary/UnityWallPackage/wiki/Camera-Viewports#command-line-arguments">command line arguments</a>. 
>
> <table>
> <tr>
>   <td><b>Draw Zone</b></td>
>   <td><i>Boolean</i></td>
>   <td>Determines whether to draw a wireframe of the selected zone/display over the game view. The wireframe is only drawn in the editor, and will never be drawn at runtime.
> </tr>
> <tr>
>   <td><b>Editor Camera</b></td>
>   <td><i>Camera Enum</i></td>
>   <td>The selected viewport. At runtime, the camera will be cropped to display only this viewport.</td>
> </tr>
> </table>
>
> The images below show the screens associated with the **Camera Enum** viewport values. Note some Camera Enums may represent a range of screens (Example _ZoneA\_0\_2_ will be the first 3 MultiTactions on Zone A.)
> 
> <img src="https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/ZoneAViewPorts.png?raw=true" alt="alt text" height=268> <img src="https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/ZoneBViewPorts.png?raw=true" alt="alt text" height=187>
>

## Command Line Argument

> _-camera_<br />
> <table>
> <tr>
>   <td><i>ZoneA_Full<br /> 
> ZoneA_LED_0<br />
> ZoneA_LED_1<br />
> ZoneA_0_2<br />
> ZoneA_3_5<br />
> ZoneA_6_8<br />
> ZoneA_9_11<br />
> ZoneA_12_14<br />
> ZoneA_15_17<br />
> ZoneA_0<br />
> ZoneA_1<br />
> ZoneA_2<br />
> ZoneA_3<br />
> ZoneA_4<br />
> ZoneA_5<br />
> ZoneA_6<br />
> ZoneA_7<br />
> ZoneA_8<br />
> ZoneA_9<br />
> ZoneA_10<br />
> ZoneA_11<br />
> ZoneA_12<br />
> ZoneA_13<br />
> ZoneA_14<br />
> ZoneA_15<br />
> ZoneA_16<br />
> ZoneA_17<br />
> ZoneB_Full<br />
> ZoneB_LED<br />
> ZoneB_0_2<br />
> ZoneB_3_5<br />
> ZoneB_4_6<br />
> ZoneB_0<br />
> ZoneB_1<br />
> ZoneB_2<br />
> ZoneB_3<br />
> ZoneB_4<br />
> ZoneB_5<br />
> ZoneB_6</i></td>
> </tr>
> </table>
> Example command:
>
>         Start "Space" Space.exe -camera ZoneA_6_8

### Example

> In the image below, the user has selected the Camera Enum ZoneB_3_5 viewport. This represents the MultiTaction screens 3 to 5 on Zone B. The wireframe that is drawn in the scene tab shows all of Zone B, with the selected viewport highlighted in blue. When the game is in Play mode, the camera will automatically be cropped to show the selected viewport. Note, in the games tab you'll want to select the correct aspect ratio to match the viewport, or else things will look skewed.
>
> <img src="https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/ChopExampleInspector.png?raw=true" alt="alt text" width=400><br />
> <img src="https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/ChopExampleScene.png?raw=true" alt="alt text" width=400><img src="https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/ChopExampleGame.png?raw=true" alt="alt text" width=400>