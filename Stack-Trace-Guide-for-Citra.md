Original page: <https://web.archive.org/web/20240304193552/https://github.com/citra-emu/citra/wiki/stack-trace-guide-for-citra>



# Stack trace on Windows


* Download and install [Visual Studio 2015 Community](https://www.visualstudio.com/vs/community/).
* Download the [nightly build](https://github.com/citra-emu/citra-nightly/releases), [source code](https://github.com/citra-emu/citra-nightly/releases) and [debug symbols](https://ci.appveyor.com/project/citrabot/citra-nightly/build/artifacts) (**make sure they have the same commit hash**). If you've compiled your own [msvc build](https://github.com/citra-emu/citra/wiki/Building-for-Windows#msvc-build-for-windows), then skip this and the following step.
![1](images/687474703a2f2f692e696d6775722e636f6d2f384134375848702e706e67)
![2](images/687474703a2f2f692e696d6775722e636f6d2f343147394e51712e706e67)
* Extract them and place the .pdb files from the debug symbols into the nightly build folder.
* Run Citra and initiate the crash. If you've compiled your own msvc build, then run Citra from `./citra/build/bin/Release`.
* A message box will pop up, select Debug.
![3](images/687474703a2f2f692e696d6775722e636f6d2f673057487569512e706e67)
* Another message box will pop up, make sure "New instance of Microsoft Visual Studio 2015" is selected and select Yes.
![4](images/687474703a2f2f692e696d6775722e636f6d2f653269366942352e706e67)
* Visual Studio will start up and ask for the file in the source code. Find the file in the source code that you extracted. In this example, it's debug\_utils.cpp. This step is unnecessary if you've compiled yourself.
![5](images/687474703a2f2f692e696d6775722e636f6d2f3449684d72654f2e706e67)
* A message box will pop up, select Break.
![6](images/687474703a2f2f692e696d6775722e636f6d2f645066307a72632e706e67)
* Copy or screenshot the Call Stack. If the Call Stack window isn't showing, then select Debug -> Windows -> Call Stack. To maximize the window, right click on the Call Stack window and select Float, then maximize window icon.
![7](images/687474703a2f2f692e696d6775722e636f6d2f6f42497a466b332e706e67)
* Next to the Disassembly will be the file in the source code, screenshot the window.
![8](images/687474703a2f2f692e696d6775722e636f6d2f737a354b7178422e706e67)
* Upload the two screenshots in your issue report.



