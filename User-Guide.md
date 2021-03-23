## The Zones

## Camera Viewports

[Camera](https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Camera.MD)

## Networking

[Networking](https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Networking.MD)

## Audio

[Audio](https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Audio.MD)

## Build Settings: 

[Build Settings](https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/BuildSettings.MD)
- In the player settings, esure that "Resizeable Window" is checked.

## Testing at Home

[Testing](https://github.com/haleyrequa/UnityWallPackage/blob/main/Documentation/Testing.MD)

To run your app at home, you'll want to use a custom bat file to start your game. Then you can see the perspective through a single viewport

- In windows explorer, navigate to where your project was built, and create a new **start.bat** file in the same directory as your game's exe file.
- Use Notepad++ to edit your bat file.

```
start "YourApplicationName.exe" "YourApplicationName" -popupwindow -screen-fullscreen 0 -x 0 -y 0 -screen-width 971 -screen-height 710 -server -planar 0 -isPlanar -totalPanels 18 -totalPlanars 2
```

Bat Example: Center 3 MultiTaction Panels

Bat Example: Network Testing 