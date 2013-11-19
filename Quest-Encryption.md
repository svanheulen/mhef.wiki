Quests from the DLC website and stored in the [DATA.BIN](DATA.BIN Encryption) file are encrypted in Monster Hunter Freedom Unite, Monster Hunter Portable 2nd G and Monster Hunter Portable 3rd.

###Format
The encrypted quest data has a header containing four 16 bit integer XOR cipher seeds, followed by the 32 bit integer size of the quest data, followed by the 20 byte SHA1 hash.

###Encryption
First a hash is made of the unencrypted quest data including a salt string. Then the size of the quest data and the hash are added to the header of the quest data. Next an XOR cipher is applied to everything using random XOR seeds. Finally the unencrypted XOR seeds are added to the header.

###Game Functions
The quest data decryption is handled by a thread named `checkSumThread`.
