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