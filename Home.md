Welcome to the FFXIVChnTextPatch-GP wiki!

## FFXIV Translation Patch Tool (English Description)
This tool is used to translate the in-game text and patch the Chinese font files, which now has Python and Java versions.

It is available to translate via the CSV files that are generated based on [a modified version of SaintCoinach](https://github.com/GpointChen/SaintCoinach/tree/hexcode) or the built-in functions of [Python version](https://github.com/GpointChen/FFXIVChnTextPatch-GP/tree/python). You can also replace the in-game text with anything you want by editing the CSV files.

We only provide the CSV files for the translation, not the files from the CN servers.

This project is forked from [reusu/FFXIVChnTextPatch](https://github.com/reusu/FFXIVChnTextPatch).

### How To Use - Python Version

0. Download the release pack.
1. Launch the .exe or .pyw.
2. Configure based on your env.
3. 「遊戲安裝目錄」：select your game path.
4. 「備份目錄」：select your backup path for your original game files.
5. 「CSV與字體」、「Sqpack補丁」：choose csv as default; choose sqpack (game file format) if you have already had valid ones
6. 「目標語言槽」：select the language to be replaced, such as JA/EN for Global server, CHS for Chinese server, etc.
7. 「替換文本」：check this checkbox if you want to replace the text
8. 「替換字體」：check this checkbox if you want to replace the font
9. 「CSV目錄」：the path for the CSV files, default at `resource/rawexd`
10. 「字體目錄」：the path for the font files, default at `resource/font`
11. 「排除表」：the CSV/EXD to be excluded from the replacement
12. 「備份並套用」：start replacement - your original game files will be backup and replaced
13. 「只產生補丁」：generate sqpack files in addition without replacing the original game files
14. 「還原原檔」：restore the game files using the backup files

<img width="847" height="486" alt="image" src="https://github.com/user-attachments/assets/847eb4b9-3910-4aea-967f-ed387eb0c9d9" />

### How To Use - Java Version

0. Download the release pack or compile the source code by yourself.
1. Launch the .exe.
2. Clicking the 「設置」 on the top-right.
3. Setup your game folder.
4. 「檔案語言」：Choose CSV to use the CSV files in `resource/rawexd`. Other (Ja, En, De, Fr, Zh-cn) to use the `.dat0` and `.index` files in `resource/text`.
5. 「原始語言」：The language to be covered. There are Japanese, English, German, French, and simplified Chinese. Only Japanese is fully tested.
6. 「目標語言」：Only for not CSV mode. Choose simpliifed or traditional Chinese as the target langauge.
7. Click 「確定」 on the bottom-left.
8. Click 「漢化」 on the left.

### How to Compile

[The notes of compile process can be found here.](https://hackmd.io/@GpointChen/SJi_gv-ad) (written in zh-TW)

The notes to compile in MacOS or SteamOS can be found in `docs` directory.

