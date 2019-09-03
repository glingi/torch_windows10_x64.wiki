Refer to https://github.com/torch/torch7/wiki/Windows#luajit-and-luarocks
# Step 1. Install softwares
1. Visual Studio 2015 (need sign in) : https://visualstudio.microsoft.com/ko/vs/older-downloads/
2. CMake : https://github.com/Kitware/CMake/releases/download/v3.15.2/cmake-3.15.2-win64-x64.msi
3. MinGW64 : https://sourceforge.net/projects/mingw-w64/

# Step 2. Install luajit 
Set the following window environment variables

```sh
* Key        Value
* LUA_CPATH  C:\torch\install\?.dll; C:\torch\install\lib\?.dll;
* LUA_DEV  C:\torch\install
* LUA_PATH  C:\torch\install\?; C:\torch\install\?.lua; C:\torch\install\lua\?; C:\torch\install\lua\?.lua C:\torch\install\lua\?\init.lua
```
Open "Window Command Prompt
```sh
> git clone https://github.com/torch/luajit-rocks.git
> cd luajit-rocks
luajit-rocks> mkdir build
luajit-rocks> cd build
luajit-rocks\build> cmake .. -DCMAKE_INSTALL_PREFIX=C:\torch\install -DWITH_LUAJIT21=ON -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release 
luajit-rocks\build> nmake
luajit-rocks\build> cmake -DCMAKE_INSTALL_PREFIX=C:\torch\install -DWITH_LUAJIT21=ON -G "NMake Makefiles" -P cmake_install.cmake -DCMAKE_BUILD_TYPE=Release
```
