Original page: <https://web.archive.org/web/20240228215448/https://github.com/citra-emu/citra/wiki/Dumping-Installed-Titles>



## How to Dump Titles Installed to a 3DS System


#### Note on DLC and updates


The latest version of Citra now supports DLCs and updates. Please see [Dumping Updates and DLCs](/web/20240228215448/https://github.com/citra-emu/citra/wiki/Dumping-Updates-and-DLCs) on how to dump them.




---


### threeSD


[threeSD](https://github.com/zhaowenlan1779/threeSD) is a tool written to help import data from your 3DS for Citra more conveniently and it dumps all the needed files with one operaton, meaning you don't need to repeatedly dump your games or system software. If you get new games or DLC, those will need to be dumped again.


Refer to threeSD [Quickstart Guide](https://github.com/zhaowenlan1779/threeSD/wiki/Quickstart-Guide) for importing your installed titles, updates, DLCs, save data, extra data, system files, etc. Note that you'll still need a hacked 3DS with GodMode9 to obtain your keys so that threeSD can decrypt the data on your SD card.


### GodMode9


With the onset of sighax and boot9strap, the supported method of dumping games and system applications is GodMode9.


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


4. Press the (HOME) button and select `Title manager` by pressing (A).
5. Select either `[A:] SD CARD` or `[1:] NAND/TWL` depending on what you want to dump.


* **User Installed/eShop Titles**: `[A:] SD CARD`
* **System Titles**: `[1:] NAND/TWL`


![GodMode9 title list](images/68747470733a2f2f692e696d6775722e636f6d2f45584d456151792e706e67)


6. Select the title you want to dump.
7. Select `Manage Title...`.
8. Select `Dump CXI/NDS file`.


![Title management](images/68747470733a2f2f692e696d6775722e636f6d2f4f756d5a497a692e706e67)
![Finished dump](images/68747470733a2f2f692e696d6775722e636f6d2f4c4e34665772552e706e67)


15. Wait until the dump is completed, and then press (A) to continue.
16. Hold down (R) and press (START) to power off your 3DS.
17. Take out the SD card and insert into your computer.
18. Navigate to the `/gm9/out` folder on your SD card.
19. Identify the title. The format of the file name [may be one of the following](https://github.com/d0k3/GodMode9/blob/ebf904a2c2f0d992a58698d09dd78f593db441c9/source/game/gameutil.c#L1853):


* `<Title ID> <Title Name> (<Product Code>) (<Region>).cxi`
* `<Title ID> (<Product Code>).cxi`


20. Copy the CXI to a folder on your computer.


You can now use this ROM/image with Citra. You can open it directly from the menu bar (`File > Load File`) or add a folder containing all your dumps by double-clicking the + icon in the main Citra window or by double clicking on `Add New Game Directory`.


##### There was an error with dumping


* Make sure you are using the [latest version of GodMode9](https://github.com/d0k3/GodMode9/releases/latest).
* Try re-downloading the title from the eShop.



