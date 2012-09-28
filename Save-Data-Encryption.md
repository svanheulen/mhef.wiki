Save data on the PSP is encrypted with a per-game key but that's easily circumvented on custom firmware with a plugin like Savegame Deemer. The problem with Monster Hunter save data is that the newest generations have their own layer of encryption inside the normal PSP encryption. They started doing this in 2nd G and on.

My guess is that they added this because Monster Hunter fans outside of Japan would get the Japanese version, since it came out so much earlier, and then convert their save data to the English version with Savegame Deemer once it came out. Now, with the extra encryption, each regional version of the game has a different encryption table. So for instance, the English version of Monster Hunter Freedom Unite can not decrypt the save data from Monster Hunter Portable 2nd G.

##Location of functions in Monster Hunter Portable 3rd
The save data encryption and decryption happens in the thread called `checksumThread` and the thread entry is at `0x0888f730` in memory.