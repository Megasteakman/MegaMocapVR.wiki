# VRMocap

![](https://i.imgur.com/UtWMMcS.png)

### Introduction

This project is a motion capture and Vtuber solution for Unreal Engine using SteamVR tracked objects to drive humanoid characters.  Currently the project is designed to work with the following hardware using Live Link:

* Vive Trackers (2-7 per body)
* HTC or Valve Base Stations (required to track the Vive Trackers)
* Index Controllers (other controllers require additional inputs to be set up)
* iPhone 10 and up (for facial tracking)

The skeletal meshes designed to work with the rig are:
	
* Metahumans
* Character Creator 3+
* UE4 Mannequin


This framework heavily relies on SteamVR, Live Link and Control Rig, so the Unreal Engine editor is required for operation.  Currently, the project works with Unreal Engine 4.27, although commits prior to 2021-09-19 should work on 4.26.

### Brief Overview

Most functionality is put into the VRMocap_PlayerPawn_BP.  If a humanoid, skeletal mesh is in the level with a MocapActor_Component set to ‘Is Active Mocap Target,’ that character will add itself to the Player Pawn.  Running the game mode, you can calibrate your tracker positions to the character’s skeleton by lining up your body with the in-game character.  The MocapActor_Component contains a VRMocapActorRigProfile_Enum, which will inform the VRMocap_PlayerPawn_BP of the bone names to use in calibration, which can be altered to fit your humanoid character.  After finishing Calibration Mode, the location and rotation of LiveLinked SteamVR trackers will be cast from the VRMocap_PlayerPawn_BP to the actor’s animation blueprint and control rig.

### First Time Set-Up

This project was built using Unreal Engine 4.26.2, and has branches for 4.27 and 5 preview 1.  The title of each commit will tell you what version is fully compatible with that submission.  To use the program, you will need to install the following plugin-ins:


* Live Link
* Live Link XR
* AR Kit
* Control Rig
* Full Body IK
* Blueprint Utilities
* SteamVR

Import the VRMocap folder into your UE4 Project's 'Content' folder using Windows Explorer.  Dragging the folder into Unreal Engine will not work.  Also, this folder needs to be in the root of the 'Content' folder: moving it may break references and cause the program to fail.  In the root of the VRMocap folder, you will see two important actors blueprints for making your scenes:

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

Now, add the animation blueprint that is appropriate to the character you are making (CC3, Metahuman or UE4 Mannequin).  You can find premade Anim BPs under the VRMocap/AnimBP’s folder.  Make sure the skeletal mesh in your blue print is set to 'Use Animation Blueprint) under Animation Mode.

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

* Left Foot
* Right Foot
* Pelvis
* Chest (Spine 03)
* Head
* Left Elbow
* Right Elbow
* Left Hand
* Right Hand

The Chest, Feet and Elbow trackers are optional, although the chest is recommended.  If you do not have Feet Trackers, the system will default to Upper Body Only Mode.  The function UpdateTrackersFromLiveLink in the VRMocap_PlayerPawn_BP will detect which trackers are active (or even if the HMD is being used), which will set bools for NoChestTracker, NoElbowTrackers and NoFeetTrackers.

NOTE:  Unfortunately, as of writing, Live Link has changed so invalid frames no longer will set these variables.  For now, delete any live link device names until the field reads 'None."  This will now trigger the NoChestTracker, NoElbowTrackers and NoFeetTrackers variables.

![](https://i.imgur.com/lit44g2.png)

Opening the VRMocap_PlayerPawn_BP will allow you to set persistent default values for what tracker will control which body part.  As long as you attach the same tracker to the same part of the performer’s body, you will not need to set these values again, and can power on and connect all Vive Trackers at once using Live Link in the future.

If you are using an iPhone to capture facial performance, update the Default Value in LiveLink_iPhone.  Below you can see a Glide Gear POV 100 DSLR Helmet Cam Rig with a magic arm and phone mount.

![](https://i.imgur.com/uBwD03O.png)

Now we are ready to calibrate and embody the character!  Run the game in editor.  If you wish to use the program with a VR HMD, launch the game with that option.

The VRMocap_PlayerPawn_BP is designed to enter Calibration Mode on Begin Play, although this can be changed by setting the VRMocap Player Enum during the Event Begin Play.

One of the most important functions in the Player Pawn is OnRep_VRMocapPlayer_Enum, which is called whenever the player pawn state changes modes.

![](https://i.imgur.com/2zcqJ5l.png)

Here you can see the flow that happens when changing states.  Different states also allow for new functionality for each button, so you can add features that are only accessible from different modes.

On entering Calibration Mode, the VRMocap_PlayerPawn_BP will teleport so that the user’s VR volume will center on the Actor in the level with an MocapActor_Component that has ‘Is Mocap Target’ Enabled.  The Player Pawn’s size will also be scaled to match the Mocap Actor’s height based on the PlayerHeight Float in VRMocap_PlayerPawn_BP.  

NOTE:  The PlayerHeight variable in the player pawn is saved when the actor completes calibration.  If the real actor is too large in relation to the virtual character, they can calibrate while on their tip-toes to force a larger PlayerHeight value, which will shrink them if they enter calibration again.

![](https://i.imgur.com/g5lRj2O.png)

The performer will now line up their trackers as closely as possible with the virtual actor’s body.  It is helpful to try to clip the trackers with the body, and then reverse slightly so that they rest on the surface similar to how they are placed on the real world actor.  This mode contains an onscreen UI that will turn more green the closer the Vive Trackers are to the bones they are meant to control.  If the performer is not facing the computer monitor when calibrating, you can change the rotation offset of the VR volume in the OnRep_VRMocapPlayer_Enum function.

![](https://i.imgur.com/PJ7oxDV.png)

NOTE:  If you have two operators, one person can press F8 to exit the spectator camera and enter a flycam pawn to get a closer look at the alignment of various parts.  The left joystick click on the index controller will also toggle a 'calibration camera sequence' that can help you line up with the character.

For a solo operator to calibrate, they must hold both ‘B’ Buttons down on the index controllers.  This saves the calibration for the player int and the character.  If tracker placement hasn’t changed, the actor can load this calibration and begin motion capture instantly on startup.

You are all ready to start making motion!

NOTE:  Currently, take recorder gives undesirable results when recording metahuman bodies.  For now, I would recommend putting metahuman heads on other rig's bodies.

### The Scene Locator


There are two different ways to capture motion using VRMocap.  When there is no active VRMocap_SceneLocator_BP in the level, the mocap actor will default to a mode that updates their Actor root based on their hip position.  While not one-to-one, this roughly mimics ‘in-place’ animations, and allows for forced locomotion and blending in and out of animations without the virtual actor popping back to their origin on playback.  The downside to this mode is there is some slight foot sliding.

If a VRMocap_SceneLocator_BP is active in the scene, the current mocap actor will update their root to match the transform of the locator.  This mode is root-motion, and is useful for keeping multiple actors spatially in sync.  Using this workflow, it would be easy to parent the actors to the locator and zero out their transforms if their position is ever lost, and animation can be done on the VRMocap_SceneLocator_BP to move the entire scene to a new location.

### In Game Controls

Controls are a work in progress, but functional for most uses.

Holding the ‘A’ Button on the Index Controller will pull up a Half Life Alyx inspired radial menu centered to the hand that called up the menu.  Moving your hand up, left, right or down and then releasing the ‘A’ Button will select different options depending on what hand is being used.

![](https://i.imgur.com/P1jv3OS.png)

Important functions for changing the mode are on the left hand, and camera switching is on the right hand.  If a camera mode is set to toggle between a socketed mode that follows a specific bone in the mocap actor and a static mode that warps to the bone location but then stays in that transform.

Holding Down the B-Button and Pressing either trigger will disable tracker control for the current actor and move the player to another actor to control.

Using the joystick on the right hand when in Actor Mode will add additional emotion to Metahuman and CC3 character’s blendshapes.

UP:  Surprised
LEFT:  Happy 
RIGHT: Sad
DOWN: Angry

Feel free to add your own controls, and customize the system to your liking.  If you wish to contribute additional functionality to the project, I welcome all submissions!

### The Sound Generator

Add this to your character, dog.

### CameraControl

Put a tracker on your camera with the LED light at the top and the vive logo facing away from you, and turn on the ‘tracker controlled’ bool.  Use an Xbox Controller to move your camera around the scene.

### Fixing Metahuman Recordings

If you find that the head or hands are offset during playback of your Metahuman recordings, you will have to change the 'Retarget Source' under the animation asset.

Navigate to the Animation folder under your recording's subscenes.

![](https://i.imgur.com/sbIjKSK.png)

Next, add the skeleton that your metahuman is using.  If you are unsure of what this is, open up your metahuman blueprint, highlight the 'Body' component and find the skeletal mesh under the details panel.  An example name is 'm_med_nrw_body'

![](https://i.imgur.com/lXChlqv.png)

### Fixing Strange Character Deformation (Metahumans, etc).
If your metahuman skeleton deforms when entering the character (or if any character visibly deforms when entering the character), then it could be a problem with the control rig's preview mesh.  The control rigs in VR Mocap often use the FBIK node, which is set to base its deformation based on the initial pose, and it appears the system gets it's initial pose from the preview mesh and not the skeleton using the blueprint.  

To fix this, open up the relevant control rig for your character under VRMocap/ControlRigs and select the Preview Scene Settings tab.  Under preview mesh, clear out the default and add in the skeleton that your model is using.  This typically is mostly and issue for Metahumans, as there is a great variety of skeleton sizes that the characters can come in as.
![](https://i.imgur.com/6vBOuq4.png)

### Roadmap and Closing Words
![](https://i.imgur.com/OdwBANp.png)

Thank you so much for your interest in this project!  Around 6 years ago I started learning to code with the intention of making filmmaking tools to use in Virtual Reality, and I’m finally proud to have accomplished this goal.  I think there are many things that can be added and improved to this framework, and I hope that I can add more functionality as my skills grow, but being a new developer I know that many things are currently beyond my current abilities.  That is why I am making this project open source so that others can use this tool and add to it so that it can become more useful to all of us!  If you make a cool feature, or decouple any systems to use a greater variety of hardware I would be honored if you submitted changes to this project.

Another reason I have made this project free is I have been inspired by the generosity of Epic Games.  Using the Unreal Engine and all the incredible tools Epic has made more affordable has made a huge impact on my art and my life.  Metahumans are also such an incredible gift, and with them currently being free it just feels right to make this free as well!

If you found this project useful and wish to help fund my Vive Tracker/VR Accessory buying addiction, you can support me on Kofi here: https://ko-fi.com/megasteakman

Also, if you have any relevant motion capture hardware you want me to support and can spare sending me a copy I can try to incorporate it into the framework.  Just send me a message!
