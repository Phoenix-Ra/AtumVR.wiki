## Contents

1. [How library is organized](#how-library-is-organized)
2. [Entry point](#entry-point)
3. [Lifecycle](#lifecycle)

## How library is organized

AtumVR is split into three Gradle modules:

- **api** — Public-facing interfaces and structure. Also includes utility/helper classes used across the project.
- **core** — The actual VR implementation and runtime logic.
- **example** — A reference project to help you get started. You **should not** depend on this module.

## Entry point

### `VRProvider`

AtumVR is designed around VRProvider implementations:
  - `XRProvider` (OpenXR)
  - `OpenVRProvider` *(planned)*

It is an entry point for your application to manage VR.


### `VRState`

Each provider has an associated VRState object:
  - `XRState` (OpenXR)
  - `OpenVRState` *(planned)*

`VRState` represents the current VR session status (for example: *initialized*, *active*, *running*, *focused*).  
You’ll use it often, especially in applications that support both VR and non-VR modes.

### Implementing a provider

To make your VRProvider implementation work properly,

you will require to implement methods that create handler object for rendering, input and state, 
based on abstract classes from "core" module:

- `XRRenderer`
- `XRInputHandler`
- `XRState`

Feel free to override any of their logic if needed

More details and integration examples are covered in the next pages of the **Start** section.


## Lifecycle

First, your provider has to be initialized.
If initialization was successful, its VRState will be "initialized".
You should check if it is.
Next, preRender(), render(), postRender() methods from VRProvider should be used in your app.
In short, they do 
It is necessary to send at least empty space for VR runtime to see your app is "active", otherwise it will be stuck in "initialized" state.
So, if you want to optimize, u can send empty space when in "initialized" state, and wait for "active" state. 
Don't make the rendering not happen at all while in "initialized" state.

If there is no issue, the VRState will be changed to "active" and it means your app is good and VR session is ready.
