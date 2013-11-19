All the Monster Hunter games for the PSP have a download option at the main menu where you can download new event and challenge quests. They're encrypted but they work on all regional variants of the same game.

##Download Process
When downloading event quests the files are not actually decrypted. The HTML form that triggers the download has a `CSUM` attribute that is used to check that the file was not corrupt while downloading. Once the quest file is verified it checks that a quest with the same file name doesn't already exist in the save data. If it does, you are asked if you'd like to overwrite it. Also, only the first ten characters of the quest file name are stored in the save data for later comparison.

##Size Limits
In Monster Hunter Portable 3rd there is a hard coded limit on the size of quest files at 0x6000 (24576) bytes. The save data that the quests are stored in is sized at 0x259000 (2461696) bytes, which leaves room for about 100 quests.

##Location of functions in Monster Hunter Portable 3rd
The key initialization function is at `0x0888DAE4`, the key update function is at `0x0888DB24` and the decryption function is at `0x0888DC48` in memory.