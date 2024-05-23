## Contents
1. [Introduction](#introduction)
   1. [Requirements](#requirements)
2. [Windows Installation](#windows-installation)
3. [Linux Installation](#linux-installation)
4. [macOS Installation](#macos-installation)
5. [TROUBLE SHOOT](#trouble-shoot)
6. [Initialize Environment](#initialize-environment)
7. [Directory Structure](#directory-structure)

## Introduction
This guide provides precise instructions for installing the AAUSAT3 Simulator, outlining dependencies and setup procedures.

### Requirements
Before installing, ensure you have the following prerequisites:
- [SeDuMi](https://github.com/sqlp/sedumi) + Installation Guide at the bottom of the linked page.
- [YALMIP](http://users.isy.liu.se/johanl/yalmip/) + [Installation Guide](https://yalmip.github.io/tutorial/installation/).
- [AAUSAT3 library files](https://github.com/aausat/space_simulator/tree/Wiki-Version) (Make sure it is the Wiki-Version branch)
- MATLAB mex-compatible compiler:
    - [Visual Studio Professional Edition](https://visualstudio.microsoft.com/vs/professional/) (Windows)
    - GCC compiler (Linux)
    - [Microsoft Windows Software Development Kit](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) (Windows only)
    - Xcode or Command Line Tools (macOS only)
- MATLAB Add-Ons:
    - Simulink 3D Animation
    - Mapping Toolbox
    - Matlab2tikz

## Windows Installation
1. Install Visual Studio Professional Edition.
2. Install Microsoft Windows SDK.
3. Set up the mex compiler in MATLAB using the `mex -setup` command.
4. Set up the MATLAB compiler in MATLAB using the `mbuild -setup` command.
5. Install YALMIP.
6. Install SeDuMi.
7. Add paths to MATLAB.
8. Run the `install_sedumi` command from the SeDuMI folder.
9. Test YALMIP using `yalmiptest`.
10. Run `startup` (for mex-file recompilation, run `startup('mex')`).

## Linux Installation
1. Set up the mex compiler in MATLAB using the `mex -setup` command.
2. Set up the MATLAB compiler in MATLAB using the `mbuild -setup` command.
3. Install YALMIP.
4. Install SeDuMi.
5. Add paths to MATLAB.
6. Run the `install_sedumi` command from the SeDuMI folder.
7. Test YALMIP using `yalmiptest`.
8. Run `startup` (for mex-file recompilation, run `startup('mex')`).

## macOS Installation
1. Install SeDuMi
2. Install YALMIP
3. Add paths to MATLAB.
4. To build MEX files with only Command Line Tools, execute in Terminal: `defaults write com.apple.dt.Xcode IDEXcodeVersionForAgreedToGMLicense 12.0` (Replace 12.0 with your Xcode version.)
5. Set up the mex compiler in MATLAB using `mex -setup`.
6. Set up the MATLAB compiler in MATLAB using `mbuild -setup`.
7. Run `install_sedumi` in MATLAB (if unsuccessful, try `install_sedumi -rebuild`).
8. Test YALMIP using `yalmiptest`. (You will have to give permission to developer under 'Security & Privacy -> General' several times while its running!! Try to run the commando and give permission until it works. If you accidently delete something run the `install_sedumi -rebuild` again)
9. Run `startup` (for mex-file recompilation, run `startup('mex')`).

## TROUBLE SHOOT
If you have 'mex' issue or simulink that doesn't work then make sure you have the right mex compile path:
<img width="1241" alt="image" src="https://github.com/elomarjc/P8_ACDS/assets/55316370/d0de80eb-fe54-4a00-88f8-4a0ca383f199">

To see if it works do a mex-file recompilation, run `startup('mex')`. 

For MacOS you should get when it works:

<img width="306" alt="image" src="https://github.com/elomarjc/P8_ACDS/assets/55316370/5ca3f530-b12a-490e-ad24-4c4a5fa788a5">

## Initialize Environment
* You are now READY to use the library, visit the [How To Use](https://github.com/aausat/space_simulator/wiki/How-To-Use) page.

## Directory Structure

| Directory Name | Content Description |
| --- | --- |
| root | Files for ensuring simulation on various Matlab versions, magnetic field model data, and startup.m |
| lib | Simulink library with simulator components |
| lib/albedo_toolbox | Source model for albedo toolbox used in modeling by Dan Bhanderi, AAU |
| lib/pictures | Jpeg-files for Simulink block masks |
| lib/utils | Mex- and m-files for mathematical modeling of the satellite, sorted into subdirectories |
| misc | Miscellaneous script files for compiling mex-files, printing Simulink models, or illustrating vectors |
| design | Files for creating different actuators, estimators, and controllers |
| models | Various Simulink model files serving as templates for test cases |
| test | Simulink model files with specific controllers for evaluation |

You will mainly be using the Simulink library `lib/aausat3_lib.slx` and the Simulink models in the folder `test`. For detailed information on specific M-files, refer to individual files in respective directories. 