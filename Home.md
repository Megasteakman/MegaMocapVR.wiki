# VRMocap

![](https://i.imgur.com/UtWMMcS.png)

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

![](https://i.imgur.com/dqacrCo.png)

VRMocap_PlayerPawn

VRSpectatorCam

Optionally, you can right click on VRMocap_EditorWidget and select ‘Run Editor Utility
 Widget’ to bring up a custom menu that shows debug information, extra commands and a helpful interface that allows a person stationed at the computer to control the scene.

![](https://i.imgur.com/Jlw5mKL.png)

You can either change your game mode to Mocap_GameBase_BP to spawn in as the VRMocap_PlayerPawn_BP, or drag the VRMocap_PlayerPawn_BP into a scene and set it to auto possess Player 0.  

![](https://i.imgur.com/LxTI3tA.png)

Having this Player Pawn in your scene will allow you to easily change which Live Link XR tracked device will control the various goals of the character, as well as other public bools like ‘Debug Strings Hud On.’

Now you will need an actor.  Currently, the system is designed to work with Metahumans, Character Creator 3+ and the UE4 Mannequin.  To make a mocap ready actor, create a blueprint containing the skeletal mesh you wish to use, ensuring that it is facing forward in X.  You may need to make the skeletal mesh a child of another root object to obtain this orientation.

![](https://i.imgur.com/SWB0526.png)

Now, add the animation blueprint that is appropriate to the character you are making (CC3, Metahuman or UE4 Mannequin).  You can find premade Anim BPs under the VRMocap/AnimBP’s folder.

NOTE: If you are importing a CC3 character, make sure you use the preexisting iCloneCC3DefaultMale_Skeleton1, in VRMocap/Assets.


Next, add the MocapActor_Component to the blueprint, and chose from the dropdown which skeleton rig the character is using, if it is the Mocap Target (what character you currently want to drive with your steamvr tracked devices) and which player is meant to control the model (NOTE: Local Multiplayer is not currently functioning).

![](https://i.imgur.com/lWRq8Zk.png)

Now, add the VRMocap_SpectatorCamera_BP to the level in a location that gives you a full view of the actor in an unobstructed view.  This camera will be your viewport for calibration and operation of your character.

![](https://i.imgur.com/tEvTdcU.png)

On your first project set up, power up your Vive Trackers one at a time and connect to them using Live Link as an XR source.  This will allow you to note what Vive Tracker has what serial number, which we will be using on the VRMocap_PlayerPawn_BP.  Make a document of these and physically label your devices or the straps they are attached to.  

![](https://i.imgur.com/8SZv4Yn.png)

NOTE: Sometimes Live Link will not add a device if it is partially occluded or not valid at the time you add an XR source.  When adding sources, it is best to ‘Add’ when the person wearing the trackers is in the center of the playspace (or at the very least, not partially occluded by a desk).

![](https://i.imgur.com/BX3Y7FQ.png)

VRMocap uses control rig to attach goals to the VR tracked objects (vive trackers, controllers and/or HMD).  When calibrating, the system handles the offset that the tracker has to the desired goal automatically, but still it is advised to get the tracker as close as possible to where the relevant bone is on the real world actor.  Trackers can be placed on the front or back of the torso depending on what motion is needed.  The goals available are:

Left Foot
Right Foot
Pelvis
Chest (Spine 03)
Head
Left Elbow
Right Elbow
Left Hand
Right Hand

The Chest, Feet and Elbow trackers are optional, although the chest is recommended.  If you do not have Feet Trackers, the system will default to Upper Body Only Mode.  The function UpdateTrackersFromLiveLink in the VRMocap_PlayerPawn_BP will detect which trackers are active (or even if the HMD is being used), which will set bools for NoChestTracker, NoElbowTrackers and No Feet Trackers,

![](https://i.imgur.com/lit44g2.png)