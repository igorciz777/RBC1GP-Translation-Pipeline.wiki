## Files
This page will explain the different types of files that contain text in RBC1GP and how to edit them.

### .bin String files with offsets
These files contain text with offsets that point to where the text is located in the file. The text is usually in Japanese and is followed by FFFF bytes at the end. The offsets are in hexadecimal and are usually 4 bytes long.

Known files of this type are:

---
| File | Description |
| ---- | ----------- |
| `00000224.bin` | Super Autobacs text |
| `00000227.bin` | Hints, menu text (mostly long sentences) |
| `00000228.bin` | Menu text, buttons, memory card etc |
| `00000229.bin` | NEW LINEUP text |
| `00000230.bin` | Daily TOPICS text |
| `00000231.bin` | BBS text |
| `00000737.bin` | More menu buttons, memory card, car setting menu, etc. |
---

These files are edited with ease using [Cartographer](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/wiki/Tools#cartographer) and [Atlas](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/wiki/Tools#atlas).
An enviroment to find and replace the strings with these tools is already set up in the [c1gp_atlas_cart folder](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/tree/main/c1gp_atlas_cart)

Inside the `bin` folder are the files that contain the text. Each file has its own Cartographer script for text extraction, they are inside the `cartographer_scripts` folder.

Text is already extracted inside the `out` folder but if needed you can extract it again by running the `cartographer.bat` file. This will remove Atlas commands that you need to add again, they are inside `add_to_out.txt` file.

The files inside `out` folder are edited with a text editor. Simply replace the uncommented (not starting with `#` or `//`) text with the translated text. Save the file and run the `atlas.bat` file to insert the text back into the file. The files inside `bin` folder will be updated with the translated text.

Remember that every string needs the <END> tag at the end, this is represented by `FFFF` in hex.

I recommend copying one command from `atlas.bat` to only run it for the file you changed, since this way its easier to check for errors.

#### Warning!
The game has no regular ASCII special symbols (!,?,+,-, etc.) in the non-ascii encoding. You need to use the Japanese symbols, e.g. 、 for comma, ． for period, ？ for question mark, etc.

### .bin String files with fixed length
These files contain text with a fixed length. The text is usually in Japanese and is followed by　FFFF bytes at the end.

Known files of this type are:

---
| File | Description |
| ---- | ----------- |
| `00000210.bin` | Rival data (their profile bio, dialog) |
| `00000211.bin` | Special Events data (Name of the event, requirements, pay) |
| `00000212.bin` | Some sort of nicknames, have not found them ingame yet |
| `00000225.bin` | Songs names (All in ASCII, unrelated to translation) |
---

For rivals and events i developed a [python tool](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/wiki/Tools#python-rbc1gp-string-editor) that can easily allow you to edit the text. The tool is inside the [RBC1GP String Editor folder](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/tree/main/RBC1GP-String-Editor)

### Game executable
The game executable contains text that is not in the string files. This text is hardcoded in small lengths and doesn't allow much space for translation.

Known text in the executable:
* Pause menu
* BBS categories
* "new game" on title screen
* "select assists" during new game setup
* results after event

I've had no issues replacing pause menu, new game, assists and results (although with some creative approaches due to length limitations) but BBS categories caused a mess, thought it crashed but after a minute the screen went from black to the BBS section but the text was all messed up, either missing or repeated at wrong places. Might need to be more carefull with modifiyng the length of the text.

To edit the text in the executable you will need to use a hex editor. I recommend ImHex as it allows to use a custom encoding table. You can find the encoding table (gnk_table.tbl) in the in [misc folder](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/tree/main/misc)).

To find the text you can use my [python tool](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/wiki/Tools#python-rbc1gp-string-editor) to change text into encoded hex and then use the search function in the hex editor.

Remember that every string needs FFFF at the end.

### .tm2 TIM2 textures
These files contain text that is in the textures.

To edit textures you can use tools such as Rainbow, TIM2 Photoshop plugin, Optix iMageStudio or any other tool that im not aware of.

I will personally use Rainbow and Photoshop to edit the textures.

#TODO

### .PSS File Cutscenes
Have not found a way to edit and encode the cutscenes yet. Possible solution lies within using an old version of TMPGEnc with PSS.cmf config file (included in [misc folder](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/tree/main/misc)).