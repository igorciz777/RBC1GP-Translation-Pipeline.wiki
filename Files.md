# Files
This page will explain the different types of files that contain text in RBC1GP and how to edit them.

## .bin String files with offsets
These files contain text with offsets that point to where the text is located in the file. The text is usually in Japanese and is followed by FFFF bytes at the end. The offsets are in hexadecimal and are usually 4 bytes long.

Known files of this type are:

| File | Description |
| ---- | ----------- |
| `00000224.bin` | Super Autobacs text |
| `00000227.bin` | Hints, menu text (mostly long sentences) |
| `00000228.bin` | Menu text, buttons, memory card etc |
| `00000229.bin` | NEW LINEUP text |
| `00000230.bin` | Daily TOPICS text |
| `00000231.bin` | BBS text |
| `00000737.bin` | More menu buttons, memory card, car setting menu, etc. |

These files are edited with ease using [Cartographer](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/wiki/Tools#cartographer) and [Atlas](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/wiki/Tools#atlas).
An enviroment to find and replace the strings with these tools is already set up in the [c1gp_atlas_cart folder](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/tree/main/c1gp_atlas_cart)

Inside the `bin` folder are the files that contain the text. Each file has its own Cartographer script for text extraction, they are inside the `cartographer_scripts` folder.

Text is already extracted inside the `out` folder but if needed you can extract it again by running the `cartographer.bat` file. This will remove Atlas commands that you need to add again, they are inside `add_to_out.txt` file.

The files inside `out` folder are edited with a text editor. Simply replace the uncommented (not starting with `#` or `//`) text with the translated text. Save the file and run the `atlas.bat` file to insert the text back into the file. The files inside `bin` folder will be updated with the translated text.

Remember that every string needs the <END> tag at the end, this is represented by `FFFF` in hex.

I recommend copying one command from `atlas.bat` to only run it for the file you changed, since this way its easier to check for errors.

***

### Warning!
The game has no regular ASCII special symbols (!,?,+,-, etc.) in the non-ascii encoding. You need to use the Japanese symbols, e.g. 、 for comma, ． for period, ？ for question mark, etc.

***

### Translation example
In this example i will start from scratch, with untouched .bin text files.
I will use VS Code to view and edit the text.

- The first step is getting the .bin files (**SKIP TO STEP 4 IF YOU'RE GOING TO USE MY SEMI-TRANSLATED FILES AVAILABLE IN THIS REPO**)

Use GUT Archive Tool to extract your game files:
![1](https://github.com/user-attachments/assets/18b4cf77-48cb-4d6f-83b7-2c48939f381b)

Now in your output folder you need to find the files from the table above and copy them to `c1gp_atlas_cart\bin\`
![2](https://github.com/user-attachments/assets/a9fc0a05-40a0-4325-ab81-735f6207da36)


- The second step is extracting the text from .bin files using Cartographer.

Simply run `cartographer.bat`

If everything was done correctly, your `c1gp_atlas_cart\out` folder should be filled with strings and their defined pointers.

Example `228.txt`:

![3](https://github.com/user-attachments/assets/833e91f6-221d-4978-894f-c093beae4ef2)

- The third step is to add Atlas related commands

Atlas commands are found in `c1gp_atlas_cart\add_to_out.txt`. Look up the file you want to modify and copy paste the contents on top of your chosen out file.
Some files need different commands for specific blocks, you need to find where that block begins in the out file and add them there too!!!

Example `228.txt`:

![4](https://github.com/user-attachments/assets/eb3f7d8a-db9b-4f43-9aa9-da2fb6b5d11d)
![5](https://github.com/user-attachments/assets/54ce1203-300a-45ed-8cc2-08b2a65c695b)

- The fourth step is editing the text

Let's find the text we want to edit using the `Find in Files` option in VS Code

First of all find the text ingame that you want to edit. Let's say we want to edit `チューニングショップ`(Tuning shop) inside the main menu:

![6](https://github.com/user-attachments/assets/22fa47c5-31c1-4fb9-869d-320004602de1)

Search for it inside your text editor. Thanks to the files table above we know, that menu buttons reside in file `228.txt`

![7](https://github.com/user-attachments/assets/bb945ea3-c0f3-401d-97ce-de6d0a4d99b8)

There is a huge amount of repeated strings in this game, i advise replacing all of the repeated instances if they are within the same file:

![8](https://github.com/user-attachments/assets/f3e83dde-869c-487a-aabb-aabaed602a0b)

After the changes save your .txt file.

- The fifth step is reinserting the text back using Atlas

You can either run `atlas.bat` to reinsert every file or just run the command for the file you're interested in, in this case:

`.\ext\Atlas.exe -d stdout .\bin\00000228.bin .\out\228.txt`

The commandline prints out every step of the process, check at the bottom if any errors happened. The most common cause for an error is using a character that doesn't exist within the tbl file, for example ASCII special characters like the comma. As mentioned above, use the Japanese equivalents.

Now the changes are saved into `c1gp_atlas_cart\0000000228.bin`. Reinsert that file into `BUILD.DAT` using GUT Archive Tool, i pasted it into a new `in` folder:

![9](https://github.com/user-attachments/assets/6fe8d66f-8bc1-445a-b3d5-cd63caa75b8f)

Rebuild the ISO with ImgBurn and check if your changes are working correctly:

![10](https://github.com/user-attachments/assets/16275248-9a38-40d9-a2af-88b0a6eb8d15)


***

## .bin String files with fixed length
These files contain text with a fixed length. The text is usually in Japanese and is followed by　FFFF bytes at the end.

Known files of this type are:

| File | Description |
| ---- | ----------- |
| `00000210.bin` | Rival data (their profile bio, dialog) |
| `00000211.bin` | Special Events data (Name of the event, requirements, pay) |
| `00000212.bin` | Some sort of nicknames, have not found them ingame yet |
| `00000225.bin` | Songs names (All in ASCII, unrelated to translation) |

~~For rivals and events i developed a [python tool](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/wiki/Tools#python-rbc1gp-string-editor) that can easily allow you to edit the text. The tool is inside the [RBC1GP String Editor folder](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/tree/main/RBC1GP-String-Editor)~~
Tool still in development, fixed strings are editable only with a hex editor for now. Use ImHex with rival and event struct pattern files inside the [misc folder](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/tree/main/misc) to make it easier. Also refer to `rival_struct.jpg` to get the basic idea of how it works

---

## Game executable
The game executable contains text that is not in the string files. This text is hardcoded in small lengths and doesn't allow much space for translation.

Known text in the executable:
* Pause menu
* BBS categories
* "new game" on title screen
* "select assists" during new game setup
* results after event
* track names in challenge mode
* few other random strings

Despite most of these strings having free space (0x0000) after them, they are a hit or miss when it comes to resizing.

One way to check if the string is as long as possible in its original form is through Ghidra. Find decompiled code that is a loop after a reference to the pointer of the text. The amount of loop iterations is the max string length. Sometimes the value is editable, as i expanded EVENT text in BBS categories by one character (the original イベント is only 4 characters)

Sometimes text is read in a block (like track names) and that allows us to move the FFFF termination further into the empty (0000) spaces

To keep the executable unmodified for compatibility, all changes are made inside the [pnach](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/tree/main/pnach) file

To edit the text you will need to change it word by word (32bit little endian). More about how the text is encoded can be found in the [misc folder](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/tree/main/misc).

To find the text in a debugger or the file itself you can use my [python tool's](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/wiki/Tools#python-rbc1gp-string-editor) `Tools > Encode text` option to change text into encoded hex and then use the search function.

Remember that every string needs FFFF at the end!

---

## .tm2 TIM2 textures
These files contain text that is in the textures.

To edit textures you can use tools such as Rainbow, TIM2 Photoshop plugin, Optix iMageStudio or any other tool that im not aware of.

Textures with japanese text (documentation in process, these are not ALL of them, only found so far) :

| File | Description |
| ---- | ----------- |
| `00000693.tm2` | 'leading' and 'following' in two stage dp battle mode |
| `00000735.tm2` | rival names during their introduction cutscene |
| `00000760.tm2` | SETTING adjustments, even though the file has text for every adjustment, only TOE and CAMBER is used from this one |
| `00000762.tm2` | same texture as 760, used for other adjustments |
| `00000764.tm2` | same texture as 760, used for other adjustments |
| `00000766.tm2` | same texture as 760, used for other adjustments |
| `00000768.tm2` | same texture as 760, used for other adjustments |
| `00000770.tm2` | same texture as 760, used for other adjustments |
| `00000772.tm2` | same texture as 760, used for other adjustments |
| `00000780.tm2` | 'replay theater' text |
| `00000787.tm2` | different 'replay theater' text, maybe unused |
| `00000792.tm2` | circuit names, not sure if used |
| `00000847.tm2` | circuit names, not sure if used |
| `00000852.tm2` | startup text, warnings and copyright blah blah |
| `00000853.tm2` | main menu buttons |
| `00000854.tm2` | main menu buttons |
| `00000856.tm2` | 'default settings' text |
| `00000857.tm2` | 'option' text |
| `00000858.tm2` | 'FIELD#' text |
| `00000859.tm2` | various menu text, circuit names etc |
| `00000860.tm2` | same as 859 with small differences |
| `00000861.tm2` | INFORMATION buttons |
| `00000862.tm2` | names of items and special cars |
| `00000863.tm2` | TUNING SHOP related textures |
| `00000865.tm2` | 'bind' icon for stickers menu |
| `00000868.tm2` | 'body paint' text |
| `00000869.tm2` | super autobacs related icons |
| `00000870.tm2` | view rival/event info text, also in 859 |
| `00000872.tm2` | meter placement menu text |
| `00000873.tm2` | auto setting buttons |
| `00000874.tm2` | circuit names AGAIN |
| `00000875.tm2` | GOODS LIST icons |
| `00000878.tm2` | garage text |
| `00000879.tm2` | INFORMATION textures, has driver data profile 1 and 2 buttons |
| `00000880.tm2` | more INFORMATION textures |
| `00000881.tm2` | MOVIE text |
| `00000883.tm2` | main menu buttons again |
| `00000884.tm2` | challenge and vs mode text |
| `00000889.tm2` | replay theather text and circuit names.. again |
| `00000891.tm2` | main menu buttons again and some other stuff from options menu |

a bunch of repeated textures, definitely not pleasant to modify


### Translation example
In this example i will edit the texture for the text `キャンバー角` (Camber angle) in the car setting alignment options:

![15](https://github.com/user-attachments/assets/2d480ebb-0ab5-40c9-bcd1-c492a443f511)

To find the texture i scan through every .tm2 file GUT Archive Tool outputted using Rainbow

![16](https://github.com/user-attachments/assets/71b86168-641e-48b6-9079-aea651e69573)

I found the file i wanted, `760.tm2`. Using Rainbow i export it into a folder and open the file i want to edit

![17](https://github.com/user-attachments/assets/b4eb3917-2a7a-451f-80e7-ff1f8b381de3)

You will need basic image editing skills, these textures need to be edited using alpha masks due to differences in alpha range between regular pc (0-255) and the ps2 (0-128)

![18](https://github.com/user-attachments/assets/a7d1c6f9-da35-4c33-998d-9664d2bd6caa)
![19](https://github.com/user-attachments/assets/e726e582-e391-42d9-b606-664dd3041606)
![20](https://github.com/user-attachments/assets/7f386f24-5163-4644-9686-fc2ae0c75775)

Now i import the .xml back into Rainbow and save the .tm2 file

For some textures, saving the .tm2 with Rainbow and getting it back into the game is enough (for example `852.tm2` works fine that way)

In this case, the transparency gets messed up by rainbow for the rest of the textures in our file, causing ugly visual glitches

![22](https://github.com/user-attachments/assets/724119d2-67ae-4523-80b3-eb42814e1dd4)

To fix this you will need to manually replace picture data in the original file using a hex editor.

Easiest way to do that is with ImHex and a `TM2.hexpat` pattern file developed for it, that is inside the [misc folder](https://github.com/igorciz777/RBC1GP-Translation-Pipeline/tree/main/misc).

Open both the original and modified file and move to the location of the image you want to replace (you can tell which one it is by looking at current frame number in Rainbow)

You can use the Pattern Data view in ImHex to instantly select the entire block of pictureData

![t20](https://github.com/user-attachments/assets/babd6c46-a30b-46ba-8aa4-31498f24356e)

Now copy the pictureData from the modified file to our original one (make a backup!) and save the file

![t21](https://github.com/user-attachments/assets/44bd70ac-6875-40c2-afa0-f7b84086d667)

Using this method, the result is much better

![t22](https://github.com/user-attachments/assets/151c7fa9-9967-4b2e-a4d3-1de46bb28d88)

---

## .PSS File Cutscenes
There is a lot of japanese text in the cutscenes, mostly in the tutorial files

Unlike the other files, the videos are not inside `BUILD.DAT` but are placed inside the `MOV` folder without any encryption/compression

Cutscenes with japanese text

| File | Description | Simple text background |
| ---- | ----------- | ---------------------- |
| `MV1/02_QUEST.PSS` | Quest Mode introduction | N |
| `MV1/03_FLD01.PSS` | Field 1 introduction | N |
| `MV1/03_FLD02.PSS` | Field 2 introduction | N |
| `MV1/03_FLD03.PSS` | Field 3 introduction | N |
| `MV1/07_PRG11.PSS` | 70% Rivals Beaten | Y |
| `MV1/07_PRG12.PSS` | 80% Rivals Beaten | Y |
| `MV1/07_PRG13.PSS` | 90% Rivals Beaten | Y |
| `MV1/07_PRG14.PSS` | 100% Rivals Beaten | Y |
| `MV1/07_PRG21.PSS` | 70% Wanderers Beaten | Y |
| `MV1/07_PRG22.PSS` | 80% Wanderers Beaten | Y |
| `MV1/07_PRG23.PSS` | 90% Wanderers Beaten | Y |
| `MV1/07_PRG24.PSS` | 100% Wanderers Beaten | Y |
| `MV1/08_TTR01.PSS` | Tutorial 1 | Y |
| `MV1/08_TTR02.PSS` | Tutorial 2 | Y |
| `MV1/08_TTR03.PSS` | Tutorial 3 | Y |
| `MV1/08_TTR04.PSS` | Tutorial 4 | Y |
| `MV1/08_TTR05.PSS` | Tutorial 5 | Y |
| `MV1/PV.PSS` | Promotional video, pointless to translate | N |


To edit the cutscenes you will need:
- [PSS Plex](https://www.zophar.net/utilities/ps2util/pss-plex.html) to demultiplex and multiplex the pss video (extract the video and audio stream and then reconstruct it)
- Your video editor of choice, capable of saving the video in its original 10:7 aspect ratio
- [ffmpeg](https://www.ffmpeg.org/) to convert it to the compatible mpeg2video encoder with correct settings

- ffmpeg command to convert a video to a mpeg2 video with proper encoding settings:

`ffmpeg -i <INPUT FILE> -c:v mpeg2video -profile:v main -level:v 8 -b:v 8000k -bufsize 1835k -maxrate 8000k -minrate 8000k -color_range tv -colorspace smpte170m -color_trc smpte170m -color_primaries smpte170m -field_order progressive -y <OUTPUT.m2v>`

- ffprobe command to check file encoding settings (useful to compare if our output is the same as the original)

`ffprobe -v quiet -print_format json -show_format -show_streams -print_format json <INPUT FILE>`

### Translation example
In this example i will edit the first tutorial video, named `08_TTR01.PSS`

First, demultiplex the file with PSS Flex to get the video stream file.

![t7](https://github.com/user-attachments/assets/095e1c4a-273d-4cc9-a6c1-0f40a7fb3f4f)

_you can tell this software is ancient, that's what i call 「UI WITH SOUL」_


Open the extracted `.m2v` video file with the editor of your choice. I will use Vegas Pro.

Here are two ways you can approach the translation

- Reconstruct the text effects

![t1-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/23f2ee0e-81d6-4e2d-a05d-45b0ecea52d0)

- Lazy subtitles

![t2-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/5ecc1124-e78e-426d-9d2a-db5b16929b82)

I think the ultimate goal is the first option, but not every video has a nice static background behind the text, for example:

![t8](https://github.com/user-attachments/assets/6d8a01d0-70f6-415f-8ae1-1f8c4a63b4f2)

After you're done editing, render the video with high enough quality to not lose any detail

In this step we could render the video straight back to mpeg2, but i've had issues to do that with Vegas Pro. It didn't allow me to keep the original aspect ratio (10:7) and always rendered the video in 4:3, causing black bars to appear on top and bottom

This is why i will render the video as H264 (it allows me to save it in 10:7) and then convert it back to mpeg2 with ffmpeg (this is recommended as ffmpeg allows great control in encoding settings)

Here are the settings i have rendered the video with (20 000 000 bitrate is probably overkill, but better to be safe):

![t9](https://github.com/user-attachments/assets/c8e3e592-4d39-4baf-bec0-5fd993f633f8)
![t10](https://github.com/user-attachments/assets/9d80029f-afbe-457f-bea4-c8f8d655236d)
![t11](https://github.com/user-attachments/assets/b56aa168-e389-4457-8263-ee0be1b3e2c7)

Check if the video kept its original aspect ratio by seeing if any black bars appeared

![t12](https://github.com/user-attachments/assets/2540d850-db5a-4956-b0f9-a41604cf906c)

Now we convert the video to mpeg2 using the ffmpeg command written at the start of this section, in this case it will look like this:

`ffmpeg -i .\08_ttr_01.mp4 -c:v mpeg2video -profile:v main -level:v 8 -b:v 8000k -bufsize 1835k -maxrate 8000k -minrate 8000k -color_range tv -colorspace smpte170m -color_trc smpte170m -color_primaries smpte170m -field_order progressive -y .\output.m2v`

You can use ffprobe (included with ffmpeg) to compare the original with our converted video. As you can see they are almost identical:

![t14](https://github.com/user-attachments/assets/cc724e66-d91d-41d0-b8bf-ac7d8ff49045)

**Important** In order to stop the game from crashing after playing the cutscene to the end, we need to match the file size of the original .m2v and add two missing bytes. If your modified file is bigger in size after converting it with ffmpeg, try to reduce its duration by few miliseconds, using the `-t` parameter in ffmpeg

Note: this is rare and here in C1GP only for two specific videos (PRG11 and PRG13)

The multiplexed PSS file can sometimes have a different footer than the original, you will need to trim it and copy the contents from the original just like with the m2v file

Why is it like this only for two videos? why not PRG12 also? no idea lol

Open both the unmodified and modified .m2v files in a hex editor of your choice and scroll to the bottom of both files.

![t16](https://github.com/user-attachments/assets/925f3e0e-40b1-4c60-a261-2d39ee673470)
![t15](https://github.com/user-attachments/assets/983bc81d-ab0a-47ce-a7e6-26e58e07e508)

As you can see, the original .m2v file is bigger in size and has two bytes at the bottom `01 B7`

Resize the modified file to the same exact size and add the `01 B7` at the end (quick way to get the original's size is to copy the last byte as address and add +1 to it)

![t17](https://github.com/user-attachments/assets/8f4b385d-82e2-4079-92c4-129e43ee5fa8)
![t18](https://github.com/user-attachments/assets/8a64d025-6600-472f-8aa4-b7932791cfc7)

Save the file after these changes.

Now we go back to PSS Plex to multiplex the video

![t13](https://github.com/user-attachments/assets/bac7175f-ad61-49ef-bb1c-99461837af9d)

We can replace the cutscene at `<extracted game folder>\MOV\MV1\` with our new one constructed by PSS Plex and rebuild the game with ImgBurn to test our changes

As you can see, it works fine:

![t3-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/9da0b6ad-bf55-4ce8-902d-b2350f473b0d)

Be sure to sit through the entire cutscene to see if the game ends it correctly instead of going into an infinite loop!

---
