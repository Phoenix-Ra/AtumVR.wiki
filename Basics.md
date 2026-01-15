## Contents

1. [How library is organized](#how-library-is-organized)
2. [Entry point](#entry-point)

## How library is organized

AtumVR is split into three Gradle modules:

- **api** — Public-facing interfaces and structure. Also includes utility/helper classes used across the project.
- **core** — The actual VR implementation and runtime logic.
- **example** — A reference project to help you get started. You typically **should not** depend on this module.

## Entry point

The entry point of the library is `VRProvider`.

### `VRProvider`

AtumVR is designed around provider implementations:

- `VRProvider`
  - `XRProvider` (OpenXR)
  - `OpenVRProvider` *(planned)*

`VRProvider` is an **abstract** class that manages the VR lifecycle and provides a unified pipeline for:

- rendering
- input updates
- session/state handling

Your application integrates VR by creating a provider implementation based on XRProvider or OpenVRProvider(planned) and calling its pipeline methods in the correct order.

### `VRState`

Each provider has an associated state object:

- `VRState`
  - `XRState` (OpenXR)
  - `OpenVRState` *(planned)*

`VRState` represents the current VR session status (for example: *initialized*, *active*, *running*, *focused*).  
You’ll use it often, especially in applications that support both VR and non-VR modes.

### Implementing a provider

To use AtumVR, you typically provide an implementation of `VRProvider` abstract class (XRProvider or OpenVRProvider(planned)) and wire it to your app

You will require to implement methods that create handler object for rendering, input and state, 
based on abstract classes from "core" module:

- `XRRenderer`
- `XRInputHandler`
- `XRState`

Feel free to override any of their logic if needed

### Running the VR pipeline

Once your provider is created and initialized, call these methods in the appropriate places in your render loop:

- `preRender()`
- `render()`
- `postRender()`

Make sure the provider is initialized **before** entering the render loop.

More details and integration examples are covered in the next pages of the **Basics** section.