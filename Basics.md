## Contents
1. [General](#general)
2. [Main class](#main-class)


## General

AtumVR has 3 modules: api, core, example. 
Where API is used to determine how the code is organized and also a place for some useful utility and helper classes.
Core is a module where the actual logic is.
Example is a module that can be ignored as a dependency, its only goal is to help you get into the library.


## Main class

VRProvider - XRProvider - OpenVRProvider(later)
It is an abstract class that provides VR for you based on how you set it up. 
It holds all VR related and has methods to handle VR pipeline (rendering and input update)

Additionally, you should know about this one as well:
VRState - XRState - OpenVRState(later)
It is a part of VRProvider. 
Gives you a current state of VR session (initialized, active, running, focused)
It is the one that you will oftenly use especially in apps/games that are supporting both VR and non-VR environment.

