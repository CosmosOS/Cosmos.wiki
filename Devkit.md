# Important Notes
- If you have previously installed a user kit, please uninstall it first. See [Older releases](https://github.com/CosmosOS/Cosmos/wiki/Older releases/)
- Because of the system requirements of Visual Studio 2015, Vista and older are not supported.

# Prerequisites
Each of these must be installed first before you can build the COSMOS DevKit from source. These steps only need to be performed once, not on each build.
- Visual Studio 2015 (Community edition is supported) [32/64-bit](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)
- .NET Framework 4.5 [32/64-bit](https://www.microsoft.com/en-us/download/details.aspx?id=30653)
- SQL Server Express 2012 LocalDB [32-bit](http://download.microsoft.com/download/8/D/D/8DD7BDBA-CEF7-4D8E-8C16-D9F69527F909/ENU/x86/SqlLocalDB.MSI)/[64-bit](http://download.microsoft.com/download/8/D/D/8DD7BDBA-CEF7-4D8E-8C16-D9F69527F909/ENU/x64/SqlLocalDB.MSI).
- Inno Quick Start Pack [32/64-bit](http://www.jrsoftware.org/download.php/ispack.exe).
- VMWare Player (Free) [32/64-bit](https://www.vmware.com/go/downloadplayer) or Workstation [32/64-bit](https://www.vmware.com/go/downloadworkstation).

## Optional
- VMware VIX API 1.11 [32/64-bit](http://www.vmware.com/download/download.do?downloadGroup=VIX-API-1110)

# Getting the source
[![Downloads](https://img.shields.io/github/downloads/CosmosOS/Cosmos/v0.20150130/total.svg)](https://github.com/CosmosOS/Cosmos/releases/tag/v0.20150130)

Once you have all the prerequisites, you may download the source using one of the following methods:

| File Type | Stable | Dev |
|---|---|---|
| .zip | [v2015-01-30](https://github.com/CosmosOS/Cosmos/archive/v0.20150130.zip) | [Latest-zip](https://github.com/CosmosOS/Cosmos/archive/master.zip) |
| .tar.gz | [v2015-01-30](https://github.com/CosmosOS/Cosmos/archive/v0.20150130.tar.gz) | [Latest-tar](https://github.com/CosmosOS/Cosmos/archive/master.tar.gz) |
| git clone | Clone (see for Dev) and then<br>```git reset --hard 90169ed``` | ```git clone https://github.com/CosmosOS/Cosmos.git``` |
| Github for Windows | N/A | [Open in app](github-windows://openRepo/https://github.com/CosmosOS/Cosmos) |

# Building
1. If you edited the Cosmos DevKit source using *Cosmos.sln*, be sure to set solution config to **Debug x86**.
2. Make sure Visual Studio is **NOT running**.
3. In the root directory of the DevKit files you downloaded earlier, run ```install-VS2015.bat```.
4. Re-run Visual Studio and rebuild your project.