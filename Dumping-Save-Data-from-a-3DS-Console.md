Original page: <https://web.archive.org/web/20240304193608/https://github.com/citra-emu/citra/wiki/Dumping-Save-Data-from-a-3DS-Console>



## How to Transfer 3DS Save Data to Citra


There are multiple ways to transfer 3DS save data to Citra in a usable form, but the important thing to note is that whatever tool used to get the save data off of the 3DS supports exporting *expanded* save data. Save data lives in Citra's emulated SD card directories (`user/sdmc/Nintendo 3DS/000...0/000...0/title/[game-TID-high]/[game-TID-low]/data/00000001/`).


### threeSD


[threeSD](https://github.com/zhaowenlan1779/threeSD) is a tool written to help import data from your 3DS for Citra more conveniently.


Refer to threeSD [Quickstart Guide](https://github.com/zhaowenlan1779/threeSD/wiki/Quickstart-Guide) for importing your installed titles, updates, DLCs, save data, extra data, system files, etc. Note that you'll still need a hacked 3DS with GodMode9 to obtain your keys so that threeSD can decrypt the data on your SD card.


### Checkpoint


As the supported way of transferring save data, [Checkpoint](https://github.com/BernardoGiordano/Checkpoint) is easy to install and use.


#### Required tools


* A 3DS with [boot9strap](https://3ds.guide/) installed
* [Checkpoint](https://github.com/BernardoGiordano/Checkpoint/releases).
* SD card reader (preferred), or a way to use wireless file transfer


#### Installing Checkpoint


1. Download Checkpoint from the link above.
2. For cia installation, transfer the cia file to the SD card and install it with a cia installer such as [FBI](https://github.com/Steveice10/FBI/releases). For Rosalina-based Homebrew Launcher, transfer the 3dsx file to `/3ds/` on the SD card. **Hax-based Homebrew Launchers are not supported by Checkpoint**.


#### Transferring Save Data


1. Open Checkpoint. If this is the first time launching Checkpoint, it may take a considerably longer than usual depending on the amount of installed titles.
2. Highlight the game you want to dump by navigating to it with the D-pad.
3. Press A and select `Backup` on the bottom screen. You will be prompted `Yes` or `No`. Select `Yes` by pressing A.
4. You will have the option to name the save folder. Name it whatever you want or use the name given to it. Press `OK` on the bottom screen.
5. The top screen will flash a message `Success! Progress correctly saved to disk`. Exit out of Checkpoint.
6. Transfer all files located in `/3ds/Checkpoint/saves/[Game Name]/[Folder created in Step 4]` to the computer.
7. Place the files in Citra's emulated SD card's save directory. You can open the save directory by right-clicking on a game in Citra and clicking "Open Save Data Directory". If the directory doesn't exist, start the game once and the directory will be created.


##### Example diagram showing the correct location of New Super Mario Bros. 2 save data in Citra's [User Directory](/web/20240304193608/https://github.com/citra-emu/citra/wiki/User-Directory).



```
"User directory"
└── sdmc
    └── Nintendo 3DS
        └── 00000000000000000000000000000000
            └── 00000000000000000000000000000000
                └── title
                    └── 00040000
                        └── 0007ae00
                            └── data
                                └── 00000001
                                    └── BigRedSave.dat

```


