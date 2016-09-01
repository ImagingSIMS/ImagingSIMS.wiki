If you are trying to create a 3D rendering in ImagingSIMS, the version of SharpDX (the library used to implement 3D capabilities) used requires DirectX 11.1 to be installed. Windows 8, 8.1, and 10 all ship with this installed. However, if you are running Windows 7 or earlier, you may need to manually install d3dcompiler_47.dll. The file is located in the installation folder of ImagingSIMS, which can be opened from ImagingSIMS in the application menu and clicking "Open Installation Folder"

On 32-bit versions of Windows
* Copy [InstallationFolder]\Redist\x86\d3dcompiler_47.dll to C:\Windows\system\

On 64-bit versions of Windows
* Copy [InstallationFolder]\Redist\x86\d3dcompiler_47.dll to C:\Windows\SysWOW64\
* Copy [InstallationFolder]\Redist\x64\d3dcompiler_47.dll to C:\Windows\System32\

An alternative would be to install the Windows 10 SDK to your PC which contains the necesary DirectX files. The SDK can be downloaded from [here](https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk).

Try to create the rendering again and this problem should be resolved. If you have any further problems, please create an [issue](https://github.com/ImagingSIMS/ImagingSIMS/issues) or contact the developers.