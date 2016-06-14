(Under construction)<br>
> **File Allocation Table (FAT)** is a computer file system architecture and a family of industry-standard file systems utilizing it. The FAT file system is a legacy file system which is simple and robust. It offers good performance even in light-weight implementations, but cannot deliver the same performance, reliability and scalability as some modern file systems. It is, however, supported for compatibility reasons by nearly all currently developed operating systems for personal computers and many mobile devices and embedded systems, and thus is a well-suited format for data exchange between computers and devices of almost any type and age from 1981 up to the present.


Referenced from [File Allocation Table](https://en.wikipedia.org/wiki/File_Allocation_Table)<br>
FAT types are:
* FAT12
* FAT16
* FAT32
* ExFAT (Not supported by Cosmos)


Cosmos is currently working on FAT. Almost done.
## Using FAT

FAT is under construction, and there are definitely issues right now, but here's how to set it up:

### Initiating the FAT driver

First you want to initiate the FAT driver so that Cosmos can get an idea of the filesystems on the PC. This will also make it so that most things in System.IO will work.

To initiate the driver, add this to your kernel's BeforeRun():

```C#
var fs = new Sys.FileSystem.CosmosVFS();
Sys.FileSystem.VFS.VFSManager.RegisterVFS(fs);
```

Now you're able to do the following:

### Read from a file
```C#
public string[] ReadLines(string FileAdr) //Returns the lines of text in string[].
{
     string[] FileRead;
     FileRead = File.ReadAllLines(FileAdr);
     return FileRead;
}

public string ReadText(string FileAddr) //Returns the file in a single string.
{
    string f_contents = "";
    f_contents = File.ReadAllText(FileAddr);
    return f_contents;
}

public byte[] ReadByte(string FileAdr) //Returns the readed file in bytes.
{
     byte[] FileRead;
     FileRead = File.ReadAllBytes(FileAdr);
     return FileRead;
}
```
### Getting all files and folders from address
```C#
public string[] GetFsFadr(string Adr) // Get Files From Address
{
    string[] Files = new string[256];
    if (Directory.GetFiles(Adr).Length > 0)
        Files = Directory.GetFiles(Adr);
    else
        Files[0] = "No files found.";
    return Files;
 }
public string[] GetDirFadr(string Adr) // Get Directories From Address
{
    var Dirs = Directory.GetDirectories(Adr);
    return Dirs;
}
```

### Other System.IO methods

You can use most System.IO methods (File.WriteAllText(), Directory.CreateDirectory(), etc), and it should be straightforward to set up. The above methods prove that it's just as simple in Cosmos to access the filesystem as in normal .NET, besides the fact that you have to initiate the FAT driver first in Cosmos.

## Warnings!

 - *Path styles*: Cosmos uses a DOS-like path style, where each filesystem has it's own drive letter. However, in Cosmos, drive letters are numeric and zero-based, i.e, the first filesystem will be 0:\.
 - *No GPT or USB support*: Cosmos' FAT driver doesn't support GPT partition schemes, so, if you have a FAT partition set up on your PC's hard drive, and Cosmos doesn't automatically pick it up, your drive has a GPT partition scheme, and there is nothing you can do about it unless you want to reinstall your main OS, and say goodbye to everything on the drive. Cosmos also does not support USB, so you can't just plug in a flash-drive and have it recognized. This is because there are multiple interfaces and different versions of each to interact with USB and it's a bit complicated.
 - Don't try this on real hardware if you actually do have an MBR partition-scheme and your main OS or other important thing stuff is sitting on it. **DON'T**. FAT in Cosmos is almost complete but there are issues and you may end up destroying something because of a bug. Stick to virtual machines until everything works.

## FAT doesn't work!

Remember, FAT in Cosmos still has rough edges so it won't work all the time, but if something happens, it's best to look in Issues to see if it's already reported, and if not, go ahead and report it (or, if you're smart, download the source code and try to fix it! And I mean, REALLY smart, like you know how FAT and Cosmos actually works. Who knows, you might even need X# knowledge, probably not though.)