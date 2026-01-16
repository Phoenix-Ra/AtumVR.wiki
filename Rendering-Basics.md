## Contents

1. [Setting up handler](#setting-up-handler)
2. [Scene](#scene)

### Setting up handler

Lets make a renderer for your VRProvider.

Its actually pretty simple.

Create a class ExampleVRRenderer(call it however you want).
Then, make it extend XRRenderer.
Then, create its instance inside createRenderer() method of VRProvider.

XRRenderer already does most of the work, 
it only needs Scene object from you that will actually render you VR scene.
Also, you need to setup OpenGL context.
you can use built-in method to create OpenGL context for you using setupGLContext().
 Has to be used inside createRenderer() method of VRProvider.
Otherwise, you will have to override getWindowHandle() and provide your app's window handle.



### Scene

Now lets make a VR scene.

our goal is to draw the scene on framebuffer texture for left and right eyes.

XRScene is an abstract class we gonna extend from.

It has some built in logic, but I highly suggest to override it, to have full control over this part.
Otherwise, you can just use built-in logic by implementing onInit() - to initialize shader for example. and renderEyeTexture(EyeType).



