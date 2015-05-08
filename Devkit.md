# Important Notes
- Visual Studio Express is not supported for building the COSMOS DevKit from source.
- [Older releases(Codeplex versions)] If you have previously installed a user kit, please uninstall it first.
- Because of the system requirements of Visual Studio 2013, Vista and older are not supported.

# Prerequisites
Each of these must be installed first before you can build the COSMOS DevKit from source. These steps only need to be performed once, not on each build.
- Visual 2013 (Any version except Beta, Express, Team, and Shell).
- .NET Framework 4.5.
- SQL Server Express 2012 LocalDB ([32-bit](http://download.microsoft.com/download/8/D/D/8DD7BDBA-CEF7-4D8E-8C16-D9F69527F909/ENU/x86/SqlLocaLDB.MSI)/[64-bit](http://download.microsoft.com/download/8/D/D/8DD7BDBA-CEF7-4D8E-8C16-D9F69527F909/ENU/x64/SqlLocalDB.MSI)).
- Inno Quick Start Pack [32/64-bit](http://www.jrsoftware.org/download.php/ispack.exe).
- VMWare Player (Free) [32/64-bit](http://vmware.com/download/player/) or Workstation.

## Optional
- VMware VIX API 1.11 [32/64-bit](http://www.vmware.com/download/download.do?downloadGroup=VIX-API-1110)

# Getting the source
Once you have all the prerequisites, you may download download the source using one of the following methods:

| File Type | Stable | Dev |
|---|---|---|
| .zip | [v2015-01-30](https://github.com/CosmosOS/Cosmos/archive/v0.20150130.zip) | [Latest-zip](https://github.com/CosmosOS/Cosmos/archive/master.zip) |
| .tar.gz | [v2015-01-30](https://github.com/CosmosOS/Cosmos/archive/v0.20150130.tar.gz) | [Latest-tar]() |
| git clone | N/A | [Open in GitHub tool](https://github.com/CosmosOS/Cosmos.git) |

# Building
1. If you edited the Cosmos DevKit source using *Cosmos.sln*, be sure to set solution config to **Debug x86**.
2. Make sure Visual Studio is **NOT running**.
3. In the root directory of the DevKit files you downloaded earlier, run *install.bat*.
4. Re-run Visual Studio and rebuild your project.