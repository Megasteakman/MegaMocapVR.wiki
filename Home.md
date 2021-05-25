# VRMocap

![](https://imgur.com/UtWMMcS)

### Introduction

This project is a motion capture and Vtuber solution for Unreal Engine using SteamVR tracked objects to drive humanoid characters.  Currently the project is designed to work with the following hardware using Live Link:

* Vive Trackers (2-7 per body)
* Index Controllers (other controllers require additional inputs to be set up)
* iPhone 10 and up (for facial tracking)

The skeletal meshes designed to work with the rig are:
	
* Metahumans
* Character Creator 3+
* UE4 Mannequin


This framework heavily relies on SteamVR, Live Link and Control Rig, so the Unreal Engine editor is required for operation.

### Brief Overview

Most functionality is put into the VRMocap_PlayerPawn_BP.  If a humanoid, skeletal mesh is in the level with a MocapActor_Component set to ‘Is Active Mocap Target,’ that character will add itself to the Player Pawn.  Running the game mode, you can calibrate your tracker positions to the character’s skeleton by lining up your body with the in-game character.  The MocapActor_Component contains a VRMocapActorRigProfile_Enum, which will inform the VRMocap_PlayerPawn_BP of the bone names to use in calibration, which can be altered to fit your humanoid character.  After finishing Calibration Mode, the location and rotation of LiveLinked SteamVR trackers will be cast from the VRMocap_PlayerPawn_BP to the actor’s animation blueprint and control rig.

### First Time Set-Up

This project was built using Unreal Engine 4.26.2.  It is untested for any other version.  To use the program, you will need to install the following plugin-ins:


* Live Link
* Control Rig
* Blueprint Utilities
* SteamVR

Import the VRMocap folder into your UE4 Project.  In the root of that folder, you will see two important actors blueprints for making your scenes:

![](https://imgur.com/dqacrCo)

VRMocap_PlayerPawn
VRSpectatorCam

Optionally, you can right click on VRMocap_EditorWidget and select ‘Run Editor Utility
 Widget’ to bring up a custom menu that shows debug information, extra commands and a helpful interface that allows a person stationed at the computer to control the scene.

![](https://imgur.com/Jlw5mKL)

You can either change your game mode to Mocap_GameBase_BP to spawn in as the VRMocap_PlayerPawn_BP, or drag the VRMocap_PlayerPawn_BP into a scene and set it to auto possess Player 0.  

![](https://imgur.com/LxTI3tA)