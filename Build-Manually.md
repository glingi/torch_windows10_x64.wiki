Please refer to  https://github.com/torch/torch7/wiki/Windows#luajit-and-luarocks
# Step 1. Install softwares
1. Visual Studio 2015 (need sign in) : https://visualstudio.microsoft.com/ko/vs/older-downloads/
2. CMake : https://github.com/Kitware/CMake/releases/download/v3.15.2/cmake-3.15.2-win64-x64.msi
3. MinGW64 : https://sourceforge.net/projects/mingw-w64/
- Set the following window environment variables
```sh
* Key     Value
- path    <mingw install path>\mingw64\bin
```
# Step 2. Install luajit 
1. Set the following window environment variables

```sh
* Key        Value
* LUA_CPATH  C:\torch\install\?.dll; C:\torch\install\lib\?.dll;
* LUA_DEV    C:\torch\install
* LUA_PATH   C:\torch\install\?; C:\torch\install\?.lua; C:\torch\install\lua\?; C:\torch\install\lua\?.lua C:\torch\install\lua\?\init.lua
```
2. Open "VS2015 x64 Native Tools Command Prompt"
```sh
> git clone https://github.com/torch/luajit-rocks.git

Cloning into 'luajit-rocks'...
remote: Enumerating objects: 2737, done.
remote: Total 2737 (delta 0), reused 0 (delta 0), pack-reused 2737
Receiving objects: 100% (2737/2737), 7.53 MiB | 4.63 MiB/s, done.
Resolving deltas: 100% (1759/1759), done.
Checking out files: 100% (950/950), done.

> cd luajit-rocks
luajit-rocks> mkdir build
luajit-rocks> cd build
luajit-rocks\build> cmake .. -DCMAKE_INSTALL_PREFIX=C:\torch\install -DWITH_LUAJIT21=ON -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release

-- The C compiler identification is MSVC 19.0.24215.1
-- The CXX compiler identification is MSVC 19.0.24215.
...
-- Configuring done
-- Generating done
-- Build files have been written to: C:/luajit-rocks/build
 
luajit-rocks\build> nmake

Microsoft (R) Program Maintenance Utility Version 14.00.24210.0
Copyright (C) Microsoft Corporation.  All rights reserved.

Scanning dependencies of target minilua
[  3%] Building C object luajit-2.1/CMakeFiles/minilua.dir/src/host/minilua.c.obj
minilua.c
...
[ 75%] Linking C static library luajit-static.lib
[100%] Built target luajit-static

luajit-rocks\build> cmake -DCMAKE_INSTALL_PREFIX=C:\torch\install -DWITH_LUAJIT21=ON -G "NMake Makefiles" -P cmake_install.cmake -DCMAKE_BUILD_TYPE=Release

-- Install configuration: "Release"
-- Installing: C:\torch\install/include/luaconf.h
...
-- Installing: C:\torch\install/./luarocks.bat
-- Installing: C:\torch\install/./luarocks-admin.bat
```
3. Create the following "cmake.cmd" file in "c:\torch\install" folder
```sh
if %1 == -E  (
cmake.exe  %* 
) else (
cmake.exe -G "NMake Makefiles" -DCMAKE_LINK_FLAGS:implib=libluajit.lib -DLUALIB=libluajit %*
)
```

# Step 3. Install lapack (linear algebra package)
1. Download labpack 3.7.0 here : http://www.netlib.org/lapack/#_lapack_version_3_7_0
2. Unzip here: C:/torch/install/lapack-3.7.0
3. Open "CMake GUI" and set Setting as follows
``` sh
[Where is the source code]    C:/torch/install/lapack-3.7.0
[Where to build binaries]     C:/torch/install/lapack-3.7.0/build	
[Add Entry]
Name : BUILD_SHARED_LIBS   Type : BOOL,   Value : ON
Name : CMAKE_GNUtoMS       Type : BOOL,   Value : ON
Name : LAPACKE             Type : BOOL,   Value : ON
Name : BUILD_TESTING       Type : BOOL,   Value : OFF
```
4. Select "Configure"
``` sh
[Specify the generator for this project]  MinGW Makefiles
[Specify native compilers]	
c/c++ compiler : <cmake install path>/mingw64/bin/x86_64-w64-mingw32-gcc.exe
fortran compiler : <cmake install path>/mingw64/bin/x86_64-w64-mingw32-gfortran.exe
```
5. Select "Generate"
6. Edit several files as follows : https://github.com/Reference-LAPACK/lapack/pull/107/files
7. Open "..\lapack-3.7.0\build\SRC\CMakeFiles\lapack.dir\link.txt" and add the following code at the end of "x86_64-w64-mingw32-gfortran.exe" line
``` sh
-Wl,--allow-multiple-definition
```
8. Build (it will take a few minutes)
``` sh
lapack-3.7.0\build> mingw32-make

Scanning dependencies of target blas
[  0%] Building Fortran object BLAS/SRC/CMakeFiles/blas.dir/isamax.f.obj
...
[ 99%] Building C object LAPACKE/CMakeFiles/lapacke.dir/utils/lapacke_ztr_trans.c.obj
[100%] Linking C shared library ..\bin\liblapacke.dll
Microsoft (R) Library Manager Version 14.00.24215.1
Copyright (C) Microsoft Corporation.  All rights reserved.

   Creating library ..\lib\liblapacke.lib and object ..\lib\liblapacke.exp
[100%] Built target lapacke
```
# Step 4. Reinstall Torch
1. Open "VS2015 x64 Native Tools Command Prompt"
```sh
> git clone https://github.com/torch/torch7.git
> cd torch7
```
2. Edit "..torch7/rocks/torch-scm-1.rockspec" as follows
``` sh
// specify lapack library paths
cmake -E make_directory build && cd build && cmake .. -DCMAKE_BUILD_TYPE=Release -DLUA=$(LUA) -DLUALIB=$(LUALIB) -DLUA_BINDIR="$(LUA_BINDIR)" -DLUA_INCDIR="$(LUA_INCDIR)" -DLUA_LIBDIR="$(LUA_LIBDIR)" -DLUADIR="$(LUADIR)" -DLIBDIR="$(LIBDIR)" -DCMAKE_INSTALL_PREFIX="$(PREFIX)"  -DBLAS_LIBRARIES=C:/torch/install/lapack-3.7.0/build/lib/libblas.lib -DBLAS_INFO=generic -DLAPACK_LIBRARIES=C:/torch/install/lapack-3.7.0/build/lib/liblapack.lib -DLAPACK_FOUND=TRUE && $(MAKE)
```
3. Build torch7
``` sh
torch7> luarocks make rocks\torch-scm-1.rockspec
```