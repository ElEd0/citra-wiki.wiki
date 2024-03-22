Original page: <https://web.archive.org/web/20240229064157/https://github.com/citra-emu/citra/wiki/Building-for-Windows>



## MSVC Build for Windows


### Minimal Dependencies


On Windows, all library dependencies are automatically included within the "externals" folder or can be downloaded on-demand. To build Citra, you simply need to install:


* **[Visual Studio 2022](https://visualstudio.microsoft.com/vs/)** - **Make sure to select C++ support in the installer**.
* **[CMake](https://cmake.org/download/)** - Used to generate Visual Studio project files.
![2](images/68747470733a2f2f692e696d6775722e636f6d2f625564557275412e706e67)
* **Git** - We recommend [Git for Windows](https://gitforwindows.org/).
![3](images/68747470733a2f2f692e696d6775722e636f6d2f4e61315972484f2e706e67)
* While installing Git Bash, you should tell it to include Git in your system path. (Choose the "Git from the command line and also from 3rd-party software" option.) If you missed that, don't worry, you'll just have to manually tell CMake where your git.exe is, since it's used to include version info into the built executable.


![4](images/68747470733a2f2f692e696d6775722e636f6d2f444f716f5a454c2e706e67)


### Cloning Citra in Git:


#### Master:



```
git clone --recursive https://github.com/citra-emu/citra.git
cd citra

```

#### Canary:



```
git clone --recursive https://github.com/citra-emu/citra-canary.git
cd citra-canary

```

![9](images/68747470733a2f2f692e696d6775722e636f6d2f4f55494a6c504d2e706e67)


*(Note: Citra by default downloads to `C:\Users\<user-name>\citra` (Master) or `C:\Users\<user-name>\citra-canary` (Canary)*


### Building


* Open the CMake GUI application and point it to the `citra` (Master) or `citra-canary` (Canary) directory.


![10](images/68747470733a2f2f692e696d6775722e636f6d2f4e3864363776612e706e67)


* For the build directory, use a `build/` subdirectory inside the source directory or some other directory of your choice. (Tell CMake to create it.)


![11](images/68747470733a2f2f692e696d6775722e636f6d2f336236426438692e706e67)


* Click the "Configure" button and choose `Visual Studio 17 2022`, with `x64` for the optional platform.


![12](images/68747470733a2f2f692e696d6775722e636f6d2f303066786f4f722e706e67)



```
* NOTE: If you get errors like "XXX does not contain a CMakeLists.txt file" at this step, it means you didn't use the `--recursive` flag in the clone step, or you used tools other than the git CLI. Please run "git submodule update --init --recursive" to get remaining dependencies.

```

* Click "Generate" to create the project files.


![14](images/68747470733a2f2f692e696d6775722e636f6d2f756a4f34314f6f2e706e67)


* Open the solution file citra.sln in Visual Studio 2022, which is located in the build folder.


![15](images/68747470733a2f2f692e696d6775722e636f6d2f76304d5263706c2e706e67)


* Depending on which frontend (SDL2 or Qt) you want to build or run, select "citra" or "citra-qt" in the Solution Explorer, right-click and "Set as Startup Project".


![16](images/68747470733a2f2f692e696d6775722e636f6d2f6b4a58427341632e706e67)
![17](images/68747470733a2f2f692e696d6775722e636f6d2f6f7541596963522e706e67)


* Select the appropriate build type, Debug for debug purposes or Release for performance (in case of doubt choose the latter).


![18](images/68747470733a2f2f692e696d6775722e636f6d2f673667593177562e706e67)


* Press F5 or select Build → Rebuild Solution in the menu.


![19](images/68747470733a2f2f692e696d6775722e636f6d2f456c4e354264532e706e67)


* NOTE: Please refer to [Common Issues](https://github.com/citra-emu/citra/wiki/Common-Issues) if any errors. If you did not find a solution feel free to ask us in the IRC channel: #citra @ [Freenode](https://webchat.freenode.net/).


## Clang Build with MSYS2


#### Prerequisites to install


* [MSYS2](http://msys2.github.io/)


Make sure to follow the instructions and update to the latest version by running `pacman -Syu` as many times as needed.


#### Install Citra dependencies


* Open the "MSYS2 Clang64" (clang64.exe) shell
* Download and install all dependencies using: `pacman -S mingw-w64-clang-x86_64-{gcc,qt6,cmake} make git`


#### Clone the Citra repository with git.


* `git clone --recursive https://github.com/citra-emu/citra.git`
* `cd citra`


#### Run the following commands to build Citra (dynamic linked build)



```
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j4
# test Citra out with
./bin/citra-qt.exe
```

##### Note! This build is not a static build meaning that you need to include all of the dlls with the exe in order to use it.


#### Building without Qt (Optional)


Doesn't require the rather large Qt dependency, but you will lack a GUI frontend.


* Pass the `-DENABLE_QT=no` flag to cmake



