Development Guide for Visual FSharp Tools
=========================================

The solution `vsintegration\src\Deployment.sln` contains the source of the Visual FSharp Tools extension

Some good reference implementation of the project system, using same shared c# codebase of visualfsharp:

- https://github.com/tunnelvisionlabs/MPFProj10
- http://pytools.codeplex.com/ in the directory `Common/Product/SharedProject/`
- http://nodejstools.codeplex.com/ (derived from pytools) in the directory `Common/Product/SharedProject/`

## Visual Studio extension development

A list of features/hints useful to write/debug/test a VS extension

### Experimental Instance of Visual Studio

To safeguard your Visual Studio development environment, the Visual Studio SDK can provides 
alternative Visual Studio instance that you can use to experiment. 
You can start Visual Studio by using the experimental instance with

    devenv.exe" /RootSuffix MyExp

In this case, `MyExp` identifies a location with a particular suffix, for example `12.0MyExp` 
rather than `12.0`

This feature is used when Start Debugging of Deployment.sln

#### Reset the instance

You can use the `CreateExpInstance` utility located in directory `C:\Program Files (x86)\Microsoft Visual Studio 12.0\VSSDK\VisualStudioIntegration\Tools\Bin`

    CreateExpInstance /Reset /VSInstance=12.0 /RootSuffix=MyExp

Once the cleanup is performed, the next experimental instance you launch will find itself in a clean environment. 

[more info](https://msdn.microsoft.com/en-us/library/dd875761.aspx)

### How to investigate Rebuilding in Visual Studio when nothing has changed

set the registry key

    [HKEY_CURRENT_USER\Software\Microsoft\VisualStudio\12.0\General] 
    "U2DCheckVerbosity"=dword:00000001 

In the Output window (Build pane) VS will display diagnostic information about why it chose to rebuild a given project

[more info on msdn](http://blogs.msdn.com/b/kirillosenkov/archive/2014/08/04/how-to-investigate-rebuilding-in-visual-studio-when-nothing-has-changed.aspx)

### The Activity Log

Use for troubleshooting of an existing visual studio version (or experimental) enabled with `/log` devenv command line argument

[more info](http://blogs.msdn.com/b/visualstudio/archive/2010/02/24/troubleshooting-with-the-activity-log.aspx)
