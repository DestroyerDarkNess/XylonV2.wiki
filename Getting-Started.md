## Concepts

[Xylon](https://github.com/DestroyerDarkNess/XylonV2) is an open-source antivirus API that can do a wide range of things. It comes with a bunch of plugins that allow you to do many tasks beyond just parsing a file.

The objective of this project is to provide a series of useful tools for the development of your .Net application on security / maintenance issues for your PC.

**Note:** Now that you are familiar with those concepts, it is important to remember that when you have a problem using this library, for example a crash and alert from your antivirus solution, it is probably not XylonV2's fault.
Before posting any problems in this repository, consult my discord beforehand and try to update the library you are using.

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

