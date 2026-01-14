**_This wiki is under development. Some topics may be incomplete or missing._**

# Contents

1. [What is AtumVR?](https://github.com/Phoenix-Ra/AtumVR/wiki#what-is-atumvr)
2. [Current State](https://github.com/Phoenix-Ra/AtumVR/wiki#current-state)
3. [Plans](https://github.com/Phoenix-Ra/AtumVR/wiki#plans)

# What is AtumVR?

AtumVR is a Java library that simplifies VR game development in Java. It can be used either:

- directly in a Java-based game, or
- to add VR support to an existing game via a mod (when the game/modding platform allows it).

AtumVR uses **LWJGL** to access native VR APIs and currently supports **OpenXR only**.

This project is **not a full game engine**. Instead, it is intended to be a VR integration layer you can plug into your own engine or framework—so you don’t have to wrestle with low-level VR APIs directly.

# Current State

AtumVR is currently used primarily for developing **[Visor](https://github.com/VisorMod/Visor)** — a Minecraft mod that enables VR gameplay.

Until the major work on Visor is complete, AtumVR is in a maintenance-focused phase, and I’m not planning significant feature expansions (for example, **OpenVR** support).