# CoreSmith: User's Guide

> CoreSmith is **in progress**: you can browse and select apps, but installing and uninstalling is not implemented yet.



## Downloads & Runtimes

Download the latest release from the [Releases page](https://github.com/RemusRigo/CoreSmith-VB.NET/releases).

Each release contains one folder per framework and architecture:

|Folder|Target Framework|Architecture|Required Runtime|
|-|-|-|-|
|`net4.8 x64`|.NET Framework 4.8|64-bit|[.NET Framework 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48) (included in Windows 10/11)|
|`net4.8 x86`|.NET Framework 4.8|32-bit|[.NET Framework 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48) (included in Windows 10/11)|
|`net8.0 x64`|.NET 8.0|64-bit|[.NET 8.0 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/8.0)|
|`net8.0 x86`|.NET 8.0|32-bit|[.NET 8.0 Desktop Runtime (x86)](https://dotnet.microsoft.com/download/dotnet/8.0)|
|`net10.0 x64`|.NET 10.0|64-bit|[.NET 10.0 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0)|
|`net10.0 x86`|.NET 10.0|32-bit|[.NET 10.0 Desktop Runtime (x86)](https://dotnet.microsoft.com/download/dotnet/10.0)|

> **Which one do I need?** On 64-bit Windows 10/11, use **x64**. The **net4.8** build runs without
> installing anything. For the .NET 8.0/10.0 builds, pick the version whose **Desktop Runtime** you
> already have installed, or install one from the links above.
> The plain ".NET Runtime" is not enough; those builds need the **Desktop** Runtime.

To check which runtimes are installed, run `dotnet --list-runtimes` and look for a `Microsoft.WindowsDesktop.App 8.x` or `10.x` line.



## Install

CoreSmith is portable: there is no installer.

1. Download and extract the release to a folder where you have write access, for example `D:\My Apps\CoreSmith\`.
2. Make sure `WingetDB.csv` is in the same folder as `CoreSmith.exe`.
3. Double-click `CoreSmith.exe`.

> If Windows blocks the file ("Windows protected your PC"), right-click `CoreSmith.exe` →
> **Properties** → check **Unblock** → **OK**, then try again.



## Usage

The list shows the apps from `WingetDB.csv`, grouped by category, with their name and winget ID.

* Check the apps you want.
* Click an app to see its description below the list.
* **Export** saves the checked apps to `test.json`; **Import** checks the apps saved in `test.json` again.



## The app list: WingetDB.csv

You can add your own apps to `WingetDB.csv`; it has 4 columns:

```
Name,Description,ID,Category
7-ZIP,File archiver,7zip.7zip,Archiver
```

The **ID** is the winget package ID; find it with `winget search <name>`.



## Uninstall

Delete the folder you created in step 1 of *Install*.
