# On Darwin

```
% module load openmpi/2.0.1-gcc_6.2.0
% git clone --recursive git@github.com:laristra/flecsi-third-party.git
% cd flecsi-third-party/legion
% git checkout master
% cd ..
% mkdir build
% cd build
% ccmake ..
```
Disable Exodus and Scotch. Set the prefix to wherever you want to install.
```
% make (this will also install)
```
After you build, you can set the CMAKE_PREFIX_PATH environment variable to have CMake automatically search this path for dependencies.
```
% export CMAKE_PREFIX_PATH=/prefix/path/used/above
```

## Build FleCSI (refactor branch)

```
% git clone --recursive git@github.com:laristra/flecsi.git
% cd flecsi
% git checkout refactor
% git submodule update --recursive
% mkdir build
% cd build
% ccmake ..
```

