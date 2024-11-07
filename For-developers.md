# Getting started

## build.gradle

There are only 2 major things you need to do, everything else is up to you:

- Add MCVR jar file to the project folder, then make it as a dependency.

- Use official Mojang Mappings.


## Main Class

To access full API functionality, you need to create a VR addon:

- Create your main class

- Add "VRAddon" class as an implementation for your main class

- Override method that is called once your mod is initialized by the mod loader (forge/fabric).

You need to add the following code for this method:
`VRAPI.prepareAddon(
                this
        );`

- Overrride "getAddonId" method and put the id of your mod there.

Done!
Now you can override "onAddonEnable" and place there a code that will modify the MCVR.
I suggest you to put there the initialization of your major mod classes. 


# Modifiable parts
On this section you gonna find info about MCVR parts that can be easily modified by addons.

Although, you can still make modifications via mixin, if the part you are looking for, currently is not supported by addons

## GUI
....

## VR input

....

## Rendering

....

## Network

....


# VR data

## Raw data

...

## Player pose and components

...
