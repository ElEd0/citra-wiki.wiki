Original page: <https://web.archive.org/web/20240304193553/https://github.com/citra-emu/citra/wiki/dumping-game-cartridges>



## How to Dump 3DS Cartridges for Citra


**You must have a 3DS for this; you cannot use a PC alone.**


#### Note on DLC and updates


Dumping a cartridge does not dump DLC and updates for that cartridge. Those are stored on the SD card. See [Dumping Updates and DLCs](/web/20240304193553/https://github.com/citra-emu/citra/wiki/Dumping-Updates-and-DLCs) for more information.




---


### GodMode9


With the onset of sighax and boot9strap, the supported method of dumping game cartridges is GodMode9.


#### Required tools


* [Latest version of GodMode9](https://github.com/d0k3/GodMode9/releases/latest)
* 3DS system with [boot9strap](https://3ds.guide/)
* SD card with enough space to hold the dump; 8GB or higher recommended
* SD card reader (preferred), or a way to use wireless file transfer


#### Instructions


1. Set up GodMode9 using the quick start guide [here](https://github.com/d0k3/GodMode9#quick-start-guide). boot9strap is recommended.
2. Put the SD card into the 3DS.
3. Boot into GodMode9 by holding (START) and pressing (POWER).


![GodMode9 root screen](images/68747470733a2f2f692e696d6775722e636f6d2f4f39514858774d2e706e67)


3. Select `[C:] GAMECART` by navigating using the D-Pad and pressing (A).
4. Select `[TitleID]_[version].trim.3ds`, then select `NCSD image options...`, then select `Decrypt file (0:/gm9/out)`.


![Dumping a cartridge](images/68747470733a2f2f692e696d6775722e636f6d2f433076784d61382e706e67)


5. Once this process completes, continue by pressing (A).
6. Hold (R) and press (START) to power off your 3DS.
7. Eject the SD card from the console and insert it in your computer.
8. Copy the .3ds file inside `/gm9/out/` to a folder on your computer.


You can now use this game with Citra. You can open it directly from the menu bar (`File > Load File`) or add a folder containing all your dumps by double-clicking the + icon in the main Citra window or by double clicking on `Add New Game Directory`.


##### There was an error with dumping


* Make sure you are using the [latest version of GodMode9](https://github.com/d0k3/GodMode9/releases/latest).



