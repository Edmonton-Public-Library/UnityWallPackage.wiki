## The Zones
<details>
  <summary>Click to expand.</summary><br />

> The Wall consists of two sides, referred to as Zone A and Zone B. 
>
>
> **Zone A** is the larger side, and faces out toward the first floor customer service desk. It hosts our largest digital interactive applications, such as the Virtual Reef and Dino Zoo. 
>
> - This part of the wall is almost 20 feet tall and 40 feet wide.
> - It has 18 MultiTaction screens along the bottom. Each screen has infinite touch points, meaning that it doesn't matter how many people are touching it - or with how many hands - the screen can register all of them.
> - The top portion is made up of 260 LED screens.
> - It is controlled by 8 computers.
>
> ![alt text](https://github.com/EPLibrary/UnityWallPackage/blob/main/Documentation/Images/zonea.png?raw=true)
>
> **Zone B** is the smaller, back-facing side, and hosts a wider variety of applications.
>
> - It's a little smaller than Zone A - 15 feet tall and 15 feet wide.
> - It has 7 MultiTaction screens along the bottom.
> - It is controlled by 4 computers.
>
> ![alt text](https://github.com/EPLibrary/UnityWallPackage/blob/main/Documentation/Images/zoneb.png?raw=true)
</details>

## Screen Resolution
<details>
  <summary>Click to expand.</summary><br />

> ## Zone A
> The top LED portion 
</details>

### Multiple Virtual Machines
<details>
  <summary>Click to expand.</summary><br />


> The wall consists of several separate computers that make up the full scene, so there is actually a different instances of the game running on each machine. Each of these instances will display a viewport that is a cross-section of the full scene. Any physics objects or animations that pass between the different viewports must be networked.
> Each VM spans 3 MultiTactions, or 1 Planar screen. 
> Zone B is made up of 4 Virtual Machines:
>
> ![alt text](https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Images/VirtualMachines.PNG?raw=true)
> </details>
