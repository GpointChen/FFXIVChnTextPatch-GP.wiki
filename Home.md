Welcome to the FFXIVChnTextPatch-GP wiki!

## FFXIV Translation Patch Tool (English Description)
This tool is used to translate the in-game text and patch the Chinese font files.

It is available to translate via the CSV files that are generated based on [a modified version of SaintCoinach](https://github.com/GpointChen/SaintCoinach/tree/hexcode). You can also replace the in-game text with anything you want by editing the CSV files.

We only provide the CSV files for the translation, not the files from the CN servers.

This project is forked from [reusu/FFXIVChnTextPatch](https://github.com/reusu/FFXIVChnTextPatch).

### How To Use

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

