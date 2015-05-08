# Important Notes
- Visual Studio Express is not supported for building the COSMOS DevKit from source.
- [Older releases(Codeplex versions)] If you have previously installed a user kit, please uninstall it first.
- Because of the system requirements of Visual Studio 2013, Vista and older are not supported.

# Prerequisites
Each of these must be installed first before you can build the COSMOS DevKit from source. These steps only need to be performed once, not on each build.
- Visual 2013 (Any version except Beta, Express, Team, and Shell).
- .NET Framework 4.5.
- SQL Server Express 2012 LocalDB (PH/PH).
- [Inno Quick Start Pack](http://www.jrsoftware.org/download.php/ispack.exe).
- VMWare [Player Free](http://vmware.com/download/player/) or Workstation.

# Getting the source
Once you have all the prerequisites, you may download download the source using one of the following methods:

| File Type | Stable | Dev |
|---|---|---|
| .zip | [v2015-01-30](https://github.com/CosmosOS/Cosmos/archive/v0.20150130.zip) | [Latest-zip](https://github.com/CosmosOS/Cosmos/archive/master.zip) |
| .tar.gz | [v2015-01-30](https://github.com/CosmosOS/Cosmos/archive/v0.20150130.tar.gz) | [Latest-tar]() |
| git clone | N/A | [Open in GitHub tool](https://github.com/CosmosOS/Cosmos.git) |

# Building
1. Make sure Visual Studio is **NOT running**.
2. In the root directory of the DevKit files you downloaded earlier, run *install.bat*.
3. Re-run Visual Studio and rebuild your project.