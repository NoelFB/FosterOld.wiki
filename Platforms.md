Platforms implement core Foster Modules (System, Graphics, and Audio). The Foster Framework is abstracted so that it doesn't care how the Modules are implemented. In this way, it should make it easier to swap out different Platforms without changing any Framework or User code (ex. using SDL2 instead of GLFW, or OpenGL instead of DirectX)

## System Module Implementations
The System Module is used to manage Windows and handle Input. The current implementations are:
* **GLFW**: Uses GLFW 3.0 for Windowing and Input devices
* **SDL2**: *(incomplete)*

## Graphics Module Implementations
The Graphics Module is used for rendering things to the screen and handling graphical resources (ex. Textures, Meshes, Shaders, etc). The current implementations are:
* **OpenGL**: Uses modern OpenGL for rendering
* **Vulkan**: *(incomplete)*

Currently Shaders must be written independently for each implementation. At some point I would like to streamline this, but it's a really tricky problem.

## Audio Module Implementations
This API is currently undefined and no implementations have been written.