# Contents

1. [Getting started](https://github.com/Phoenix-Ra/AtumVR/wiki/For-developers#getting-started)
2. [Modifiable parts](https://github.com/Phoenix-Ra/AtumVR/wiki/For-developers#modifiable-parts)
3. [VR data](https://github.com/Phoenix-Ra/AtumVR/wiki/For-developers#vr-data)


# Getting started

## build.gradle

There are only two main steps you need to complete, and the rest is up to your development needs:

- Add the MCVR JAR file to your project folder and set it as a dependency.

- Use the official Mojang Mappings.


## Main Class

To access the full API functionality, you need to create and register a VR addon:

- Create your main class

- Implement the "VRAddon" class in your main class.

- Override the method that is called when your mod is initialized by the mod loader (Forge/Fabric).

Include the following code within this method:
`VRAPI.prepareAddon(
                this
        );`

- Overrride "getAddonId" method and provide the ID of your mod.

**Done!**
Now you can override "onAddonEnable" method and add any code that will modify MCVR as needed. 
It is recommended to initialize your main mod classes here.


# Modifiable parts
In this section, you will find information about which MCVR parts can be easily modified by addons.

Note: For any part not currently supported by addons, you can still make modifications using Mixins.

## GUI
....

## VR input

....

## Rendering

....

## Network

....


# VR data

MCVR receives data from the VR system and converts it into a structured format for ease of use. This section provides detailed explanations.

## Raw data

...

## Player pose and components

...
