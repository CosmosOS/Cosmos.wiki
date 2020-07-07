> **File Allocation Table (FAT)** is a computer file system architecture and a family of industry-standard file systems utilizing it. The FAT file system is a legacy file system which is simple and robust. It offers good performance even in light-weight implementations, but cannot deliver the same performance, reliability and scalability as some modern file systems. It is, however, supported for compatibility reasons by nearly all currently developed operating systems for personal computers and many mobile devices and embedded systems, and thus is a well-suited format for data exchange between computers and devices of almost any type and age from 1981 up to the present.


Referenced from [File Allocation Table](https://en.wikipedia.org/wiki/File_Allocation_Table)<br>
FAT types are:
* FAT12
* FAT16
* FAT32
* ExFAT (Not supported by Cosmos)


FAT is under construction, and there are definitely issues right now, but here's how to set it up:

Cosmos is currently working on FAT. Almost done.
## Using FAT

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
public string[] ReadLines(string FileAdr) // Returns the lines of text in string[].
{
     string[] FileRead;
     FileRead = File.ReadAllLines(FileAdr);
     return FileRead;
}

public string ReadText(string FileAddr) // Returns the file in a single string.
{
    string f_contents = "";
    f_contents = File.ReadAllText(FileAddr);
    return f_contents;
}

public byte[] ReadByte(string FileAdr) // Returns the read file in bytes.
{
     byte[] FileRead;
     FileRead = File.ReadAllBytes(FileAdr);
     return FileRead;
}
```
### Getting all files and folders from address
```C#
// All of this could also be replaced with `return Directory.GetFiles(Adr);`
public string[] GetDirectories(string Adr) // Adr means path.
{
    string[] Files = new string[Directory.GetFiles(Adr).Length];
    if (Files.Length > 0)
        Files = Directory.Files(Adr);
    else
        Files[0] = "No files found.";

    return Files;
}

public string[] GetDirectories(string Adr)
{
    string[] Directories = new string[Directory.GetDirectories(Adr).Length];
    if (Directories.Length > 0)
        Directories = Directory.GetDirectories(Adr);
    else
        Directories[0] = "No directories found.";

    return Directories;
}
```

### Other System.IO methods

You can use most System.IO methods (File.WriteAllText(), Directory.CreateDirectory(), etc), and it should be straightforward to set up. The above methods prove that it's just as simple in Cosmos to access the filesystem as in normal .NET, besides the fact that you have to initiate the FAT driver first in Cosmos.

## Using Virtual File System (VFS)

### Initiating the VFS

First, we should create and initialize an instance of the VFS, this will initialize the partition and files-system lists, as well as register the new VFS.
This is essential for using the VFS.

We start with creating global CosmosVFS, this line should appear outside of any function, and before the BeforeRun() function.  

```C#
CosmosVFS fs = new Sys.FileSystem.CosmosVFS();
```

To initiate the VFS, add this to your kernel's BeforeRun():

```C#
fs.Initialize();
```

After the initialization process is done, a message like this would apper on your screen:
![Initialize](https://raw.githubusercontent.com/CosmosOS/Cosmos/59b797255514dd1b6360163289a1ee5309522fd6/Docs/articles/System/images/File%20System%20Initialize.PNG)

This message is printed by the initialize method and it provides info about the file system.

After our VFS has been initialized, we can use more interesting functions, lets go over some of them:

## Get available free space.

We use this function to get the size of the available free space in our file system, in bytes.

```C#
long available_space = fs.GetAvailableFreeSpace("0:/");
Console.WriteLine("Available Free Space: " + available_space);
```

![Free Space](https://raw.githubusercontent.com/CosmosOS/Cosmos/59b797255514dd1b6360163289a1ee5309522fd6/Docs/articles/System/images/File%20System%20Free%20Space.PNG)

You have probably noticed the "0:/" argument passed to this function, this is the id of the drive that we want to get available free space of.
Cosmos using DOS drive naming system and this is why we use "0".

## Get file system type.

This will let us know what is the file system type that we are using.

![System Type](https://raw.githubusercontent.com/CosmosOS/Cosmos/59b797255514dd1b6360163289a1ee5309522fd6/Docs/articles/System/images/File%20System%20Type.PNG)

```C#
string fs_type = fs.GetFileSystemType("0:/");
Console.WriteLine("File System Type: " + fs_type);
```

## Get files list.

We start by getting the directory entrys list, using:

```C#
var directory_list = fs.GetDirectoryListing("0:/");
```

Once we have it, we can get the names of our files:

```C#
foreach (var directoryEntry in directory_list)
{
    Console.WriteLine(directoryEntry.mName);
}
```

![Files List](https://raw.githubusercontent.com/CosmosOS/Cosmos/59b797255514dd1b6360163289a1ee5309522fd6/Docs/articles/System/images/File%20System%20Files%20List.PNG)

## Read all the files in a directory.

This one is more tricky,
We need to get a directoryEntryList, find files in the list and print the content to the screen.

of course, we start with geting the directory listing;

```C#
var directory_list = fs.GetDirectoryListing("0:/");
```

Now we can go through our list, and and print the txt file content.

```C#
try
{
    foreach (var directoryEntry in directory_list)
    {
        var file_stream = directoryEntry.GetFileStream();
        var entry_type = directoryEntry.mEntryType;
        if(entry_type == Sys.FileSystem.Listing.DirectoryEntryTypeEnum.File)
        {
            byte[] content = new byte[file_stream.Length];
            file_stream.Read(content, 0, (int)file_stream.Length);
            Console.WriteLine("File name: " + directoryEntry.mName);
            Console.WriteLine("File size: " + directoryEntry.mSize);
            Console.WriteLine("Content: ");
            foreach (char ch in content)
            {
                Console.Write(ch.ToString());
            }
            Console.WriteLine();
        }
    }
}
catch(Exception e)
{
    Console.WriteLine(e.ToString());
}
```
![Read File](https://raw.githubusercontent.com/CosmosOS/Cosmos/59b797255514dd1b6360163289a1ee5309522fd6/Docs/articles/System/images/File%20System%20Read%20File.PNG)

## Read specific file.

Now we will read specific file from a path.  
As usual, we do it in a try catch block.

```C#
try
{
    var hello_file = fs.GetFile(@"0:\hello_from_elia.txt");
    var hello_file_stream = hello_file.GetFileStream();

    if (hello_file_stream.CanRead)
    {
        byte[] text_to_read = new byte[24];
        hello_file_stream.Read(text_to_read, 0, 24);
        Console.WriteLine(Encoding.Default.GetString(text_to_read));
    }
}
catch (Exception e)
{
    Console.WriteLine(e.ToString());
}
```

We use the GetFile() method, which returns a file from a path.  
Next we open a stream to the file and check if we can read it.  
The last thing we do is reading from the stream, we use Read() method, which write the stream to a byte array.

![Read Specific File](https://raw.githubusercontent.com/EliaSulimanov/Cosmos/4f0ad210fe0651d608b540e07e019d8c6ca1810f/Docs/articles/System/images/File%20System%20Read%20Specified%20File.PNG)

Notice that there is no much difference between this and [read all the files in a directory](https://github.com/CosmosOS/Cosmos/wiki/FAT-FileSystem#read-all-the-files-in-a-directory).  
Actually the difference is by using GetFile() instead of GetDirectoryListing(), as the first returns single DirectoryEntry, and the second returns DirectoryEntryList.

## Write to a file.

Now we will write to an existing file.  
Writing to a file is almost the same as reading from a file.  
Always remember, we should use try catch block.  

```C#
try
{
    var hello_file = fs.GetFile(@"0:\hello_from_elia.txt");
    var hello_file_stream = hello_file.GetFileStream();

    if (hello_file_stream.CanWrite)
    {
        byte[] text_to_write = Encoding.ASCII.GetBytes("Learning how to use VFS!");
        hello_file_stream.Write(text_to_write, 0, text_to_write.Length);
    }
}
catch (Exception e)
{
    Console.WriteLine(e.ToString());
}
```

Again we use the GetFile() method, which returns a file from a path.  
Next we open a stream to the file and check if we can write to it.  
The last thing we do is writing to the stream, we use Write() method, which write a byte array to the stream.  

## Create new file.
Reading and writing is working on existing files, but it's much more useful to write to our own files.
let's jump right into it:

```C#
try
{
    fs.CreateFile(@"0:\hello_from_elia.txt");
}
catch (Exception e)
{
    Console.WriteLine(e.ToString());
}
```

This would create new, empty file (its size is 0 bytes), we can write to it by using [this method](https://github.com/CosmosOS/Cosmos/wiki/FAT-FileSystem/_edit#write-to-a-file).  
Now we can [check our files list](https://github.com/CosmosOS/Cosmos/wiki/FAT-FileSystem#get-files-list) and see our new file in it:  

![Create File](https://github.com/EliaSulimanov/Cosmos/blob/4f0ad210fe0651d608b540e07e019d8c6ca1810f/Docs/articles/System/images/File%20System%20Create%20File.PNG)


## Warnings!

 - **The virtual file system won't work unless you change the .vmdk file of your VM to [this](https://github.com/CosmosOS/Cosmos/raw/master/Build/VMWare/Workstation/Filesystem.vmdk) if you are on VMware and [this](https://github.com/CosmosOS/Cosmos/raw/master/Build/HyperV/Filesystem.vhdx) if you are on Hyper-V (currently nothing has been done for VirtualBox so far, RIP).**
 - *Path styles*: Cosmos uses a DOS-like path style, where each filesystem has it's own drive letter. However, in Cosmos, drive letters are numeric and zero-based, i.e, the first filesystem will be 0:\.
 - *No GPT or USB support*: Cosmos' FAT driver doesn't support GPT partition schemes, so, if you have a FAT partition set up on your PC's hard drive, and Cosmos doesn't automatically pick it up, your drive has a GPT partition scheme, and there is nothing you can do about it unless you want to reinstall your main OS, and say goodbye to everything on the drive. Cosmos also does not support USB, so you can't just plug in a flash-drive and have it recognized. This is because there are multiple interfaces and different versions of each to interact with USB and it's a bit complicated.
 - **DON'T USE THIS ON REAL HARDWARE. IT COULD DAMAGE ALL YOUR DATA, FILES AND OTHER. BETTER USE VMWARE OR BOCHS, MOST EFFICENT AND SAFEST WAYS TO DEBUG AND ENJOY YOUR OS.**

If you cannot compile because it cannot find FAT, install the DevKit.