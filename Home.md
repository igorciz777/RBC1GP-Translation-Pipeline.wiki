> [!WARNING]  
> I will stop updating the wiki as it's probably useless anyway, use the discussion tab if you need to know about something that is not listed here.

## RACING BATTLE -C1 GRAND PRIX- Translation Pipeline
Pipeline for translating the game RACING BATTLE -C1 GRAND PRIX- for the PlayStation 2.

### Introduction
This project aims to explain the process of replacing various text in RBC1GP.

You will need basic computer skills but no experience in reverse engineering or hex editing is required.

Basic knowledge of Japanese (at least reading Hiragana and Katakana) is recommended.

***

Text in this game is split into these categories:
* String files with offsets (Menu text, BBS, Super Autobacs, Daily TOPICS)
* String files with fixed length (Rivals, Song names, Special Event info)
* Text in the executable (Pause menu, BBS categories, "NEW GAME" on title screen)
* Text in the textures (Buttons, Team boss names)
* Text in the cutscenes (Quest mode intro, RP,SP,DP mode intros, etc.)

Each file type and how to edit them is explained at [Files](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/wiki/Files)


### Encoding
The game uses a custom Japanese encoding based on the EUC-JP encoding. Each character is 2 bytes, starting at 0x0000 for the character 0. More details are in gnk_table.xlsx file inside the [misc folder](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/tree/main/misc)


### String spacing width patch (applied in .pnach file available in repo)
In the executable, there is a 4-byte integer that controls the spacing between alphanumeric letters that are a part of the custom encoding. It does not control spacing for ASCII encoding.

The default value for it is `0x0000000A`, or `10` in decimal.

![11](https://github.com/user-attachments/assets/59b56c4a-4d19-4c3a-89e2-910349d45dc7)

To make more text fit and make it more natural looking i recommend a value between 0x07 - 0x09

![12](https://github.com/user-attachments/assets/e110b85b-7312-4ab0-ad83-4d64f8c669a7)

Now that place in the memory is actually RAM, which means its not a global in the executable but something that gets set during game loading.

I found the function responsible for it, you need to modify the number here to make the change permanent:

- Hex editor:

![14](https://github.com/user-attachments/assets/afeca6e8-72af-4890-be66-8a97cb358681)


- Ghidra:

![13](https://github.com/user-attachments/assets/d246443e-afcb-4ea2-af6a-6b1335602e2d)

