Platform Modules implement core Foster Modules (currently [System](../blob/master/Framework/System/System.cs), [Graphics](../blob/master/Framework/Graphics/Rendering/Graphics.cs), and [Audio](../blob/master/Framework/Audio/Audio.cs)). The Foster Framework is abstracted so that it doesn't care how the Modules are implemented. This makes it easier to swap out different Platforms without changing any Framework or User code (ex. using SDL2 instead of GLFW, or OpenGL instead of DirectX)

## System Modules
The System Module is used to manage Windows and handle Input. The current implementations are:
* **[GLFW](../blob/master/Platforms/GLFW)**: Uses GLFW 3.0 for Windowing and Input devices
* **[SDL2](../blob/master/Platforms/SDL2)**: Uses SDL2 for Windowing and Input devices

## Graphics Modules
The Graphics Module is used for rendering things to the screen and handling graphical resources (such as Textures, Meshes, Shaders, etc). The current implementations are:
* **[OpenGL](../blob/master/Platforms/OpenGL)**: Uses modern OpenGL for rendering
* **[Vulkan](../blob/master/Platforms/Vulkan)**: *(incomplete)*

Currently Shaders must be written independently for each implementation. At some point I would like to streamline this, but it's a really tricky problem.

## Audio Modules
This API is currently undefined and no implementations have been written.