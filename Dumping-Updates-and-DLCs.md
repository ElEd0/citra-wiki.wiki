Original page: <https://web.archive.org/web/20240229192420/https://github.com/citra-emu/citra/wiki/Dumping-Updates-and-DLCs>



## How to Dump Updates and DLCs from a 3DS System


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
3. Boot into GodMode9.


![GodMode9 root screen](images/68747470733a2f2f692e696d6775722e636f6d2f4f39514858774d2e706e67)


4. Press the (HOME) button and select `Title manager` by pressing (A).
5. Select `[A:] SD CARD`
6. Use the D-Pad to navigate to the DLC / update you want to dump. These are usually at the bottom of the search results.


* Quick tip: Using the left and right D-Pad buttons will let you navigate a large list quickly
* **Updates** - Title ID starts with `0004000e`
* **DLCs** - Title ID starts with `0004008c`


![GodMode9 Title listing](images/68747470733a2f2f692e696d6775722e636f6d2f43616a78347a722e706e67)


7. Select the Update/DLC.
8. Select `Manage Title...`.
9. Select `Build CIA (standard)`.


![AC:NL Welcome Amiibo, Build CIA (standard)](images/68747470733a2f2f692e696d6775722e636f6d2f77464f7a6464722e706e67)


10. Once the dump is complete, press (A) to continue.
11. Hold down (R) and press (START) to power off your 3DS.
12. Eject the SD card from the 3DS, and insert it in your computer.
13. Navigate to the `gm9/out` folder on your SD card.
14. Identify the title. The format of the file name [may be one of the following](https://github.com/d0k3/GodMode9/blob/ebf904a2c2f0d992a58698d09dd78f593db441c9/source/game/gameutil.c#L1853):


* `<Title ID> <Title Name> (<Product Code>) (<Region>).cia`
* `<Title ID> (<Product Code>).cia`


15. Copy the CIA to a folder on your computer.


You can now install the Update/DLC to Citra's emulated SD SYSNAND (`File > Install CIA...`).


##### There was an error with dumping


* Make sure you are using the [latest version of GodMode9](https://github.com/d0k3/GodMode9/releases/latest).
* Try re-downloading the title from the eShop.


##### Citra does not detect my DLCs.


* If you do not own all the DLCs for a game, you must use the [latest version of GodMode9](https://github.com/d0k3/GodMode9/releases/latest) as previous versions did not dump them correctly.



