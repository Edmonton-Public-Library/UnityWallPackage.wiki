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
* It has two large cinematic screens on top called the Planar screens. The Planar portion is made up of 260 LED screens.

</td>    
    <td>

* Zone B is the smaller, back-facing side, and hosts a wide variety of applications. It's a little smaller.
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
    <th>Physical Size</th>
    <th>Image</th>
  </tr>
  <tr>
    <td>Zone A - Left Planar</td>
    <td>3200 x 2340</td>
    <td>14.11 PPI</td>
    <td>1.8 mm</td>
    <td>6048 x 4423 mm</td>
    <td align="center"><img src="https://github.com/EPLibrary/UnityWallPackage/blob/main/Documentation/Images/ZoneALeftPlanar.PNG?raw=true" alt="ZoneALeftPlanar"></td>
  </tr>
  <tr>
    <td>Zone A - Right Planar</td>
    <td>3200 x 2340</td>
    <td>14.11 PPI</td>
    <td>1.8 mm</td>
    <td>6048 x 4423 mm</td>
    <td align="center"><img src="https://github.com/EPLibrary/UnityWallPackage/blob/main/Documentation/Images/ZoneARightPlanar.PNG?raw=true" alt="ZoneARightPlanar"></td>
  </tr>
  <tr>
    <td>Zone B Planar</td>
    <td>2560 x 1440</td>
    <td>14.11 PPI</td>
    <td>1.8 mm</td>
    <td>4838 x 2722 mm</td>
    <td align="center"><img src="https://github.com/EPLibrary/UnityWallPackage/blob/main/Documentation/Images/ZoneBPlanar.PNG?raw=true" alt="ZoneBPlanar"></td>
  </tr>
  <tr>
    <td>Multitaction</td>
    <td>Full HD 1080 x 1920</td>
    <td>40.32 PPI</td>
    <td>0.63 mm</td>
    <td>680.4 x 1209.6 mm</td>
    <td align="center"><img src="https://github.com/EPLibrary/UnityWallPackage/blob/main/Documentation/Images/ZoneA1Multitaction.PNG?raw=true" alt="ZoneA1Multitaction"></td>
  </tr>
  <tr>
    <td>3 Multitactions</td>
    <td>Full HD 3240 x 1920</td>
    <td>40.32 PPI</td>
    <td>0.63 mm</td>
    <td>2041.2 x 1209.6 mm</td>
    <td align="center"><img src="https://github.com/EPLibrary/UnityWallPackage/blob/main/Documentation/Images/ZoneA3Multitactions.PNG?raw=true" alt="ZoneA3Multitaction"></td>
  </tr>
</table>
<br />


## Multiple Virtual Machines


The wall consists of several separate computers that make up the full scene, so there is actually a different instances of the game running on each machine. Each of these instances will display a viewport that is a cropped section of the full scene. Any physics objects or animations that pass between the different viewports must be networked. Each VM spans 3 MultiTactions, or 1 Planar screen. 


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
    <td align="center"><img src="https://github.com/eplibrary/UnityWallPackage/blob/main/Documentation/Images/VirtualMachinesA.PNG?raw=true" alt="VirtualMachinesA"  height=150></td>
    <td align="center"><img src="https://github.com/eplibrary/UnityWallPackage/blob/main/Documentation/Images/VirtualMachinesB.PNG?raw=true" alt="VirtualMachinesB"  height=150></td>
  </tr>
</table>
