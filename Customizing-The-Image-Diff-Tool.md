In **AtomSampleViewer**, the registry key `O3DE/External/DiffTool` defines the absolute path of the executable that should be used to compare screenshot results after running tests from the `Automation` menu.  
  
Here is a json snippet in `$HOME/.o3de/Registry/bootstrap.setreg`, that customizes the image diff tool to **WinMerge**:  
```json
{
    ... 
    "O3DE" : {
        "External": {
            "DiffTool": "C:/Program Files/WinMerge/WinMergeU.exe"
        }
    }
}
```
  
This registry key is not defined by default, so **AtomSampleViewer** will default to the following paths for each platform:
* Windows: `C:\\Program Files\\Beyond Compare 4\\BCompare.exe` [GetDefaultDiffToolPath_Impl](https://github.com/o3de/o3de-atom-sampleviewer/blob/4388c9c831c8e2f03b705f23353ff4738c800d6b/Gem/Code/Source/Platform/Windows/Utils_Windows.cpp#L21)
* Linux: `/usr/bin/bcompare` [GetDefaultDiffToolPath_Impl](https://github.com/o3de/o3de-atom-sampleviewer/blob/4388c9c831c8e2f03b705f23353ff4738c800d6b/Gem/Code/Source/Platform/Linux/Utils_Linux.cpp#L23)
* MacOS: `/usr/local/bin/bcompare` [GetDefaultDiffToolPath_Impl](https://github.com/o3de/o3de-atom-sampleviewer/blob/4388c9c831c8e2f03b705f23353ff4738c800d6b/Gem/Code/Source/Platform/Mac/Utils_Mac.cpp#L24)
  
All default paths mentioned above relate to a software called `Beyond Compare`.  
  