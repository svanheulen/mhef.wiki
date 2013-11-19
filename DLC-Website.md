Each of the Monster Hunter games for the PSP has it's own DLC website for downloading event [quests](Quest Encryption) and other content.

###User-Agent
To access the DLC website you must use the proper User-Agent for the given game, otherwise you will receive a 403 error from the server. For example, Monster Hunter Freedom Unite uses `Capcom Portable Browser v1.3 for MH_Portable_2nd_G` as the User-Agent.

###Downloading
To download a quest from the DLC website you must set the Referer properly and use a PUT request. Also each quest download link has a `CSUM` attribute that is used to verify the file on the PSP. You can calculate this checksum by summing every byte of the downloaded quest file and modding that value by 65536.
