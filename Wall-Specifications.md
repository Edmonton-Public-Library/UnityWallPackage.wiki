## The Zones


The Wall consists of two sides, referred to as Zone A and Zone B. <br /><br />


<table width="50%">
  <tr>
    <th width="50%">Zone A</th>
    <th width="50%">Zone B</th>
  </tr>
  <tr>
    <td>

* Zone A is the larger side, and faces out toward the first floor customer service desk. It hosts our largest digital interactive applications, such as the Virtual Reef and Dino Zoo.
* This part of the wall is almost 20 feet tall and 40 feet wide.
* It has two large cinematic screens on top called the Planar screens. The Planar portion is made up of 260 LED screens.

</td>    
    <td>

* Zone B is the smaller, back-facing side, and hosts a wide variety of applications.
* It's a little smaller than Zone A - 15 feet tall and 15 feet wide.
* It has 7 MultiTaction screens along the bottom, and 1 large Planar screen on top.

    </td>
  <tr>
    <td align="center"><img src="https://github.com/EPLibrary/UnityWallPackage/blob/main/Documentation/Images/zonea.png?raw=true" alt="ZoneA"></td>
    <td align="center"><img src="https://github.com/EPLibrary/UnityWallPackage/blob/main/Documentation/Images/zoneb.png?raw=true" alt="ZoneB"></td>
  </tr>
</table>
<br />

## Screen Resolution

<table width="50%">
  <tr>
    <th>Screen</th>
    <th>Resolution</th>
    <th>Pixel Density</th>
    <th>Dot Pitch</th>
    <th>Image</th>
  </tr>
  <tr>
    <td>Zone A - Left Planar</td>
    <td>6400 x 2340</td>
    <td>14.11 PPI</td>
    <td>1.8 mm</td>
    <td align="center"><img src="https://github.com/EPLibrary/UnityWallPackage/blob/main/Documentation/Images/ZoneALeftPlanar.PNG?raw=true" alt="ZoneALeftPlanar"></td>
  </tr>
  <tr>
    <td>Zone A - Right Planar</td>
    <td>6400 x 2340</td>
    <td>14.11 PPI</td>
    <td>1.8 mm</td>
    <td align="center"><img src="https://github.com/EPLibrary/UnityWallPackage/blob/main/Documentation/Images/ZoneARightPlanar.PNG?raw=true" alt="ZoneARightPlanar"></td>
  </tr>
  <tr>
    <td>Zone B Planar</td>
    <td>3840 x 2160</td>
    <td>14.11 PPI</td>
    <td>1.8 mm</td>
    <td align="center"><img src="https://github.com/EPLibrary/UnityWallPackage/blob/main/Documentation/Images/ZoneBPlanar.PNG?raw=true" alt="ZoneBPlanar"></td>
  </tr>
  <tr>
    <td>Multitaction</td>
    <td>Full HD 1080 x 1920</td>
    <td>40.32 PPI</td>
    <td>0.63 mm</td>
    <td align="center"><img src="https://github.com/EPLibrary/UnityWallPackage/blob/main/Documentation/Images/ZoneA1Multitaction.PNG?raw=true" alt="ZoneA1Multitaction"></td>
  </tr>
  <tr>
    <td>3 Multitactions</td>
    <td>Full HD 3240 x 1920</td>
    <td>40.32 PPI</td>
    <td>0.63 mm</td>
    <td align="center"><img src="https://github.com/EPLibrary/UnityWallPackage/blob/main/Documentation/Images/ZoneA3Multitactions.PNG?raw=true" alt="ZoneA3Multitaction"></td>
  </tr>
</table>
<br />


## Multiple Virtual Machines


> The wall consists of several separate computers that make up the full scene, so there is actually a different instances of the game running on each machine. Each of these instances will display a viewport that is a cross-section of the full scene. Any physics objects or animations that pass between the different viewports must be networked.
> Each VM spans 3 MultiTactions, or 1 Planar screen. 
> Zone B is made up of 4 Virtual Machines:
>
> ![alt text](https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/VirtualMachines.PNG?raw=true)

<table width="50%">
  <tr>
    <th width="50%">Zone A</th>
    <th width="50%">Zone B</th>
  </tr>
  <tr>
    <td>It is controlled by 8 virtual machines.</td>
    <td>It is controlled by 4 virtual machines.</td>
  </tr>
  <tr>
    <td><img src="https://github.com/eplibrary/UnityWallPackage/blob/main/Documentation/Images/VirtualMachines.PNG?raw=true" alt="VirtualMachinesA"></td>
    <td><img src="https://github.com/eplibrary/UnityWallPackage/blob/main/Documentation/Images/VirtualMachines.PNG?raw=true" alt="VirtualMachinesB"></td>
  </tr>
</table>
