## Concepts

[VLC](https://github.com/videolan/vlc) is a popular, multiplatform, open-source media player that can read a wide range of media. It comes with a bunch of plugins that allows it to perform many tasks beyond just playing a video.

VLC is an executable file, but all its features are available to application developers thanks to [libvlc](https://wiki.videolan.org/LibVLC/), a C library.

The goal of this project is to provide a .Net abstraction over libvlc, allowing you to embed (lib)VLC features into your WinForms or WPF applications. In most cases, you want to embed a media player in your app, so that you can play your last summer holidays movie or play a RTSP stream from you network security camera.

**Note:** Now that you are familiar with those concepts, it is important to remember that when you have any issue when using this library, for example a decoding failure, it is probably not Vlc.DotNet's fault.
Before posting any issue on this repository, please check with VLC before, and try upgrading the libvlc you are using.

## OK, but how do I create my app?

You will need 1 things:

- A XylonV2 NuGet package and its dependencies .

### Getting XylonV2

#### With NuGet :
[Official NuGet packages](https://www.nuget.org/packages/VideoLAN.LibVLC.Windows) - See [Documentation here](https://github.com/mfkl/libvlc-nuget)

### Installing XylonV2
Create a new project targetting the .net framework. Just install the NuGet package you picked above. The dependencies will automatically be pulled.

## Coding with...

[Samples projects can be found in the repository!](https://github.com/ZeBobo5/Vlc.DotNet/tree/develop/src/Samples)

### Initialize Motor and Modules
For all the functions to be executed correctly you must start a function. Otherwise, the API may fail, in functions such as the Antivirus Engine.

- c#
```cs
XylonV2.Modules.Initialization(); //Or XylonV2.Modules.Initialization("API Key");
```
- vb
```vb
XylonV2.Modules.Initialization(); //Or XylonV2.Modules.Initialization("API Key");
```

