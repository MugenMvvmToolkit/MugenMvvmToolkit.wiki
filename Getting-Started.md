Typical MugenMvvm applications consist of two parts:

1. The core project - containing all the ViewModels, Services, Models code
2. The UI project - containing the Views and platform specific code for interacting with the core project.
However, other approaches are possible for instance a project where the two parts are united or project that has a multi core projects.

## The core project

The core project consists of:
- an application object that implements the [IMvvmApplication](https://github.com/MugenMvvmToolkit/MugenMvvmToolkit/blob/master/Core/MugenMvvmToolkit.Core(PCL_WinRT)/Interfaces/IMvvmApplication.cs) interface - typically in App.cs (Optional)
- one or more ViewModels - normally in a folder called ViewModels
- your Services, Models and 'business' code.

## The UI project

The UI project consists of:
- platform-specific application code.
- one or more Views
- UI code for controls, gestures, events, etc

## How the MugenMvvm application starts

Launching an application consists of several stages:
- the native Application will be started first
- during startup, the application must create a Bootstrapper class that is responsible for the creation and launch MugenMvvm application
	- the Bootstrapper will create the IoC container and provide an array of assemblies
	- then the Setup will call into the core project, construct an IMvvmApplication and will call Initialize on it (if you do not have the IMvvmApplication the Bootstrapper will create the default application)
	- during the Initialize your App will typically:
		- sets the current LoadMode (Runtime, RuntimeDebug, RuntimeRelease, etc) and creates the IModuleContext that will be used to filter and load modules
		- finds and loads all implementations of IModule interface (TODO ADD LINK TO MODULE DESCRIPTION) from assemblies that contain the App initialization code
		- provides the start view model type
- after this, the Bootstrapper will start presenting the start view model using databound view

## Platform specific code

TODO ADD