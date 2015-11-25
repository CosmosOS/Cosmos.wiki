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
Under construction.
### Reading to file
```C#
public string[] ReadText(string FileAdr) //Returns the lines of text in string[].
{
     string[] FileRead;
     FileRead = File.ReadAllLines(FileAdr);
     return FileRead;
}
public byte[] Read(string FileAdr) //Returns the readed file in bytes.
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
## Warning/Achtung!
**DON'T USE THIS ON REAL HARDWARE. IT COULD DAMAGE ALL YOUR DATA, FILES AND OTHER. BETTER USE VMWARE, MOST EFFICENT AND SAFEST WAY TO DEBUG AND ENJOY YOUR OS.**
## FAT doesn't work!
Click Issues and say everything you know.
### I said, Under construction!