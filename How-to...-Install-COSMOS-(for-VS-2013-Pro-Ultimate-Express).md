A few notes worth reading before you continue:
* **For VS2013 Express editions, see further down this page.**
* This guide covers both User-kit and Dev-kit. For user-kit only, only follow the user-kit instructions. For those installing Dev-Kit you must follow both the User-Kit and Dev-Kit instructions.

## How to... Install Cosmos for VS 2013 Pro/Premium/Ultimate

#### Difficulty: Easy

### Pre-requisite Software

**User-Kit**
* [VS2013 Pro/premium/Ultimate](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)
* [VMWare Player (free)](https://my.vmware.com/web/vmware/free#desktop_end_user_computing/vmware_player/7_0) or VMWare Workstation (not free)
* [VMWare VIX API](https://my.vmware.com/web/vmware/free#desktop_end_user_computing/vmware_player/7_0) - Drivers & Tools -> VIX SDK for Windows
    * **Required for all VMWare versions**
* [.Net Framework 4.5](https://www.microsoft.com/en-us/download/details.aspx?id=30653)

**Dev-Kit**
* [VS2013 SDK](https://www.microsoft.com/en-us/download/details.aspx?id=40758)
* [Inno](http://www.jrsoftware.org/isdl.php)

### Installing Cosmos

**User-kit**

1. Download the latest release of Cosmos (big purple button)
2. Wait for the download to complete then run the installer. Allow it to run as admin.
    * Make sure **VS2013 is NOT running** when you do this.
    * Make sure VMWare isn't running.
    * Make sure you aren't about to do a Windows Update restart or something similarly stupid...
3. Click "Next" then "Install"
    * (if you fail this step you should give up now...)
4. Wait for the install to progress. (**Tip:** At the end the installer may look like it is stalling, it is still doing something, just in the background)
5. When finished it will very obviously say it has finished and have a "Finish" button - click the "Finish" button.
6. Cosmos should now be installed. Follow other tutorials to find out how to create your first OS.

**Dev-kit**

1. You should have installed the User-kit already. If not, go back and read from the top of this page.
2. You should have installed the extra pre-requisite software. If not, go back and read from the top of this page. (This time, even read all the image's alternate texts! ;) )
3. Download the latest version of the Source Code from the Source Code tab (top of page).
4. Unzip the file to your chosen directory.
    * **Note:** There should be **no spaces** in the directory path!
5. Open a command prompt and "cd" to the root directory of the source.
6. Run "install.bat"
7. The dev-kit should compile, run the setup and then open VS2013.
    * If it failed, please ask in Dicussions not on the bottom of this tutorial.

## How to... Install Cosmos for VS 2013 Express editions

#### Difficulty: Easy

### Pre-requisite Software

**User-Kit**
* A VS2013 Express edition
* [VS 2013 Isolated Shell](http://www.microsoft.com/en-us/download/details.aspx?id=40764)
* [VS 2013 Integrated Shell](http://www.microsoft.com/en-us/download/details.aspx?id=40777)
* [VMWare Player (free)](https://my.vmware.com/web/vmware/free#desktop_end_user_computing/vmware_player/7_0) or VMWare Workstation (not free)
* [VMWare VIX API](https://my.vmware.com/web/vmware/free#desktop_end_user_computing/vmware_player/7_0) - Drivers & Tools -> VIX SDK for Windows
    * **Required for all VMWare versions**
* [.Net Framework 4.5](https://www.microsoft.com/en-us/download/details.aspx?id=30653)

**Dev-Kit**
* It is not possible to install dev-kit with VS2013 Express so far as we are aware.

### Installing Cosmos
* Follow the same instructions as for Pro/Ultimate **but note this:**
You should **not use the Express Edition Start menu link!** Cosmos does not work with the Express editions. Express editions must be installed only to provide the necessary language tools.

When you install VS 2013 Integrated Shell, it will create a **Start menu link** called **Visual Studio 2013** (unless you already have a higher version installed e.g. Pro/Premium/Ultimate). **Use this Start menu link!**

Here's a video to help! (click it)

[![Cosmos installation in VS Express](http://share.gifyoutube.com/mlzbna.gif)](http://www.youtube.com/watch?v=NNl8S2xOtdo)
