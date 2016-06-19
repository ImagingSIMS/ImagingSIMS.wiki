The 3D rendering feature in ImagingSIMS is built using DirectX 11. If you are running ImagingSIMS on Windows 8, 8.1, or 10 no additional setup or files should be necessary. However, if you are using Windows 7, or you receive an error when trying to initialize a 3D rendering, such as "d3dcompiler_47.dll is missing" please do the following:
* On 32-bit Windows:
**Download D3DCompiler (x86) and copy to C:\Windows\System\
* On 64-bit Windows:
**Download D3DCompiler (x86) and copy to C:\Windows\System32\
**Download D3DCompiler (x64) and copy to C:\Windows\System\