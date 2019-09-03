# Step 1. Install luajit 
Set the following window environment variables
`
key        value
* LUA_PATH= C:\torch\lua\?;X:/torch/lua/?.lua;X:/torch/lua/?/init.lua;;
* LUA_CPATH = C:\torch\install\?.dll; C:\torch\install\lib\?.dll;
* LUA_PATH = C:\torch\install\lua\?; C:\torch\install\lua\?.lua; C:\torch\install\lua\?\init.lua;; C:\torch\install\lua\?\?.lua
`

> git clone https://github.com/torch/luajit-rocks.git
> cd luajit-rocks
luajit-rocks> mkdir build
luajit-rocks> cd build
luajit-rocks\build> cmake .. -DCMAKE_INSTALL_PREFIX=C:\torch\install -DWITH_LUAJIT21=ON -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release 
luajit-rocks\build> nmake
luajit-rocks\build> cmake -DCMAKE_INSTALL_PREFIX=C:\torch\install -DWITH_LUAJIT21=ON -G "NMake Makefiles" -P cmake_install.cmake -DCMAKE_BUILD_TYPE=Release

