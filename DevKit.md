The DevKit is the source code of the UserKit where you can edit and change the code of Cosmos internal Drivers, etc. and where there are more recent updates than in the UserKit because they are changing every day.
<br>
## How to install DevKit
You need to get the whole source of Cosmos from GitHub and then run the install-VS2015.bat. In order to build it you need to have the following prerequisites installed:
<br>
* Visual Studio 2015
* Visual Studio 2015 SDK
* InnoSetup with the free Preprocessor Add-on
* VMWare VIX (Optional, recommended)
* .NET Framework 3.5 (you NEED .net 3.5 or you will get errors)
* Windows 7 ,8, 8.1 or 10.
<br>
After the installation, you will have a project full of Cosmos folders. You will need to create Cosmos boot project and also a kernel project (Or use the existing ones).

# Update for Visual Studio 2017 (Coming soon)
The DevKit is a UserKit compiled from the latest code in the master branch. It has the most recent features, and it allows you to make changes to the Cosmos source code.

## How to install the DevKit
Clone the repo (or download it as zip) and then run install-VS2017.bat. In order to build it you need to have the following prerequisites installed:
- Windows 7, 8, 8.1 or 10
- Visual Studio 2017
- Visual Studio 2017 Workloads: .NET Core Tools and Visual Studio Extension Development
- .NET Framework 4.6.2
- InnoSetup with the free Preprocessor Add-on
- VMWare Player or Bochs

After the installation, Cosmos.sln will be opened in Visual Studio, where you can edit the source code of Cosmos.