## My Build Settings
- IDE: IntelliJ IDEA Community Edition 14
    - https://www.jetbrains.com/idea/download/
- JDK: 1.7
    - http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html
-  Android SDK: 21
    - https://developer.android.com/sdk/installing/index.html?pkg=tools

## Configuring the Project

### Project Settings
- Project SDK: JDK 1.7
- Android Module: Android API 21 Platform

### Project Structure
#### Core Module
This module contains the game's code.

- flappyB.java: _Main game file._
- TextureManager.java: _Contains all textures used in the game._
- SoundManager.java: _Contains all sounds used in the game._
- **Camera Package**
    - OrthoCamera.java: _Orthographic camera._
    - VirtualViewpoint.java: _Dependency of OrthoCamera._
- **Components Package**
    - Buttons.java: _Button class._
    - LilB.java: _Lil B class contains related methods._
    - Pipes.java: _Pipes class contains related methods._
- **Screen Package**
    - Screen.java: _Defines methods for screens._
    - ScreenManager.java: _Manages current screen._
    - MenuScreen.java: _Game menu._
    - **GameScreen.java**: _Main game screen, game's logic is contained in the render method._

#### Android Module
- assets/: Contains the game's assets.

**Modules other than the core contain device specific launchers.**

### Debugging: Launcher Configurations
These are the launcher configurations for debugging in IntelliJ.

#### Desktop
![Desktop Configuration](https://i.imgur.com/btmm9r6.png)

#### Android
I debug using a real Android phone connected to the computer.
![Android Configuration](https://i.imgur.com/KDzYnjN.png)

### Building for Production
LibGDX Wiki: https://github.com/libgdx/libgdx/wiki/Gradle-on-the-Commandline

**Note:** You will have to edit the link to JDK to reflect your setup in _local.properties_ and _gradle.properties_


## LibGDX Tutorial(s)
 - Game from Scratch: http://www.gamefromscratch.com/page/LibGDX-Video-Tutorial-Series.aspx