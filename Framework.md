~~ *Work in Progress and missing links* ~~

# Table of Contents
* [App](#App)
* [Modules](#Modules)
* [System](#System)
* [Graphics](#Graphics)
* * [Rendering](#Rendering)
* * [2D Drawing](#2D-Drawing)
* * [Fonts](#Fonts)
* * [Images](#Images)
* * [Models](#Models)
* [Input](#Input)
* * [Input State](#Input-State)
* * [Virtual Input](#Virtual-Input)
* [Audio](#Audio)
* [Utilities](#Utilities)

# [App](../blob/master/Framework/App.cs)
The App class is the central component of the Framework. It handles all the Modules as well as Startup, Shutdown, and Update events.

The only parts you generally need to worry about are adding and getting Modules, and starting the Application:
```cs
// Registers a new Module of the given ModuleType
App.Modules.Register<ModuleType>();

// Starts running the Application
App.Start("Title", 1280, 720);
```

To get Modules that have been registered, simply call `App.Modules.Get<ModuleType>`, or use one of the existing getters for core modules:
```cs
var system = App.System; // shortcut for App.Modules.Get<System>();
var graphics = App.Graphics; // shortcut for App.Modules.Get<Graphics>();
var input = App.Input; // shortcut for App.Modules.Get<System>().Input;
var audio = App.Audio; // shortcut for App.Modules.Get<Audio>();
```

# [Modules](../blob/master/Framework/Module.cs)
Modules plug into the App and have event callbacks. You can inherit from Module.cs to implement your own, which can then be registered to the App through `App.Modules.Register`.

There are a set of special Modules call [AppModule](../blob/master/Framework/AppModule.cs) which receive a few extra events (`ApplicationStarted` and `FirstWindowCreated`).

A simple implementation that logs output during the Update event could look like this:
```cs
public class MyModule : Module
{
    protected override void Update() 
    {
         Console.WriteLine(Time.DeltaTime);
    }
}
```

# [System](../blob/master/Framework/System/System.cs)
The System Module handles all Windowing and Input. The default System implementation can be accessed through `App.System`.

## [Window](../blob/master/Framework/System/Window.cs)
You can instantiate a new Window at any time from the Main thread, if `System.SupportsMultipleWindows` is true.

By default there is always one Window created at Startup, and it can be accessed through `App.Window`. Further Windows can be accessed through `System.Windows`, once they're created.

```cs
var window = new Window("Title", 1920, 1080);
window.OnRender += MyRenderMethod;
window.Fullscreen = true;
```

Note that unlike FrameBuffers, Windows can only be drawn to during their OnRender callback.

## [Monitor](../blob/master/Framework/System/Monitor.cs)
Monitors represent Desktop Monitors. They cannot be created or added, but can be accessed through `System.Monitors`

# [Graphics](../blob/master/Framework/Graphics)

## [Rendering](../blob/master/Framework/Graphics/Rendering)
The contents of the core Graphics Module, used for drawing things to the screen using the GPU. Not all of the classes are listed here, but the important ones for rendering are.
| Class | Details |
|---|---|
|[Graphics](../blob/master/Framework/Graphics/Rendering/Graphics.cs)|The Graphics Module|
|[Texture](../blob/master/Framework/Graphics/Rendering/Texture/Texture.cs)|A 2D Texture used for drawing. This can be loaded from a file and written to, or used within a Frame Buffer|
|[Mesh](../blob/master/Framework/Graphics/Rendering/Mesh.cs)|A Mesh which can be provided Vertices, Indices, and Instanced data. A Mesh is required in order to submit data to the Graphics for Rendering|
|[FrameBuffer](../blob/master/Framework/Graphics/Rendering/FrameBuffer.cs)|A 2D Frame Buffer to draw to. It can hold multiple Texture's within it for Color data, Depth buffers, etc|
|[Shader](../blob/master/Framework/Graphics/Rendering/Shader/Shader.cs)|A Shader used in rendering|
|[Material](../blob/master/Framework/Graphics/Rendering/Shader/Material.cs)|A Material used in rendering. It references a Shader and can set Uniform values (Parameters)|
|[VertexFormat](../blob/master/Framework/Graphics/Rendering/Vertex/VertexFormat.cs)|A VertexFormat used when submitting Vertices to a Mesh. An example of this can be seen in the [Batch2D class](../blob/master/Framework/Graphics/Drawing/Batch2D.cs#L18)|
|[RenderPass](../blob/master/Framework/Graphics/Rendering/RenderPass.cs)|A struct that details a single draw call, and which is passed to Graphics.Render in order to draw things|

## [2D Drawing](../blob/master/Framework/Graphics/Drawing)
The API implements several classes to handle 2D Drawing:
| Class | Details |
|---|---|
|[SpriteFont](../blob/master/Framework/Graphics/Drawing/SpriteFont.cs)|Used to render Bitmap Fonts. This can be created from a Font class, but it also has constructors to create fonts on the fly from font files.|
|[Batch2D](../blob/master/Framework/Graphics/Drawing/Batch2D.cs)|A 2D Sprite Batcher, used for drawing shapes, images, and text.|
|[Atlas](../blob/master/Framework/Graphics/Drawing/Atlas.cs)|A simple Atlas implementation that uses Subtextures|
|[Subtexture](../blob/master/Framework/Graphics/Drawing/Subtexture.cs)|An object which points to a specific rectangle within a Texture|

## [Fonts](../blob/master/Framework/Graphics/Fonts)
There are 2 Font classes, which use STB_TrueType to load Fonts from File or Stream:
| Class | Details |
|---|---|
|[Font](../blob/master/Framework/Graphics/Fonts/Font.cs)|Loads Font Files and parses their data|
|[FontSize](../blob/master/Framework/Graphics/Fonts/FontSize.cs)|Takes a given Font and is able to render each Character at a given size|

## [Images](../blob/master/Framework/Graphics/Images)
General utility functions for loading and parsing Images and image-related data:
| Class | Details |
|---|---|
|[Aseprite](../blob/master/Framework/Graphics/Images/Aseprite.cs)|Parses Aseprite Images|
|[Bitmap](../blob/master/Framework/Graphics/Images/Bitmap.cs)|An Image represented in an array of Color[] data, not held on the GPU|
|[Images](../blob/master/Framework/Graphics/Images/Images.cs)|A static class for loading various Image formats|
|[PNG](../blob/master/Framework/Graphics/Images/PNG.cs)|A PNG Parser|
|[Packer](../blob/master/Framework/Graphics/Images/Packer.cs)|A Texture Packer. This can be provided source images and it will pack them into single Textures|

## [Models](../blob/master/Framework/Graphics/Models)
General utility functions for loading and parsing 3D Models
| Class | Details |
|---|---|
|[WavefrontObj](../blob/master/Framework/Graphics/Models/WavefrontObj.cs)|Parses Wavefront .obj files|

# [Input](../blob/master/Framework/Input)
Implemented but not documented here yet.

## Input State
Implemented but not documented here yet.

## Virtual Input
Implemented but not documented here yet.

# Audio
Not yet implemented

# [Utilities](../blob/master/Framework/Utils)
| Class | Details |
|---|---|
|[Calc](../blob/master/Framework/Utils/Calc.cs)|Used for various Math and helper methods|
|[Ease](../blob/master/Framework/Utils/Ease.cs)|Easing methods|
|[Log](../blob/master/Framework/Utils/Log.cs)|Logging System that can output errors if the Application fails|
|[Mask](../blob/master/Framework/Utils/Mask.cs)|Generic bit mask helper struct|
|[Rand](../blob/master/Framework/Utils/Rand.cs)|Random Number utilities|
|[Time](../blob/master/Framework/Utils/Time.cs)|Static Time utilities, used for tracking Delta Time, Application up-time, etc.|