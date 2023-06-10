Shuffling multi-disc games that require you to swap discs in the middle of the game and share save files between them is possible by using BizHawk's Multi-disk Bundler. Using this feature, you can create a kind of playlist of multiple discs, which will be treated as a single game with shared save data/save states by BizHawk and the shuffler.

Most of this page is just an explanation of how to use this BizHawk feature and is not specific to the BizHawk Shuffler. It was written with BizHawk 2.9 in mind.

## Creating a bundle

### 1. Open the bundler in the `Tools` menu
![image](https://github.com/authorblues/bizhawk-shuffler-2/assets/14197345/6a9b3de6-b74a-48bc-af31-6bbf4a170cd6)

### 2. Select the correct system/console
![image](https://github.com/authorblues/bizhawk-shuffler-2/assets/14197345/b251d315-0cc6-445c-bd8c-df0a21a0dfc1)

### 3. Add your discs
![image](https://github.com/authorblues/bizhawk-shuffler-2/assets/14197345/dbf5801b-98eb-4757-8488-56160c1f3b0c)

Use the `Browse...` buttons to select your disc images. Select the file that you would normally open in the emulator, e.g. the `.cue` file  for `.cue`+`.bin` images.

Use the `Add` button to add more discs.

### 4. Save the bundle
![image](https://github.com/authorblues/bizhawk-shuffler-2/assets/14197345/71b38d4e-6f59-4e0e-a8ee-121b977dbbe8)

Use the `Browse...` button to place the `.xml` bundle file inside the shuffler's `games` folder, where you would put your other roms. Remember to click `Save` afterwards!

ℹ️ Only the `.xml` file needs to be inside the `games` folder. It does not matter whether the `.iso`/`.cue`/`.bin` files are inside the `games` folder or not.

⚠️ If you move the `.xml` file to a different folder after saving it, it might not work anymore. If BizHawk can't find the disc files, you will have to recreate the bundle, or edit the `.xml` file in a text editor to correct the file paths.

### 5. Test your bundle

It's a good idea to test your bundle before you use it in the shuffler. Load the `.xml` file in BizHawk like you would any other rom, the game should start with the first disc in the bundle. 

## Swapping discs

Swapping discs works slightly differently depending on which console and which emulator core you're using. Usually the disc controls can be found inside the `Virtual Pad` in the `Tools` menu.

![image](https://github.com/authorblues/bizhawk-shuffler-2/assets/14197345/b2d57f14-b9f8-4eca-916a-6de6775cd745)

### PSX (Octoshock)

![image](https://github.com/authorblues/bizhawk-shuffler-2/assets/14197345/29edb7b2-293b-4bf2-80b8-9011f7538ed6)

`Open` the disc tray, then select a different disc from the list, then `Close` the tray.

### PSX (Nymashock) and Saturn (Saturnus)

![image](https://github.com/authorblues/bizhawk-shuffler-2/assets/14197345/7b3b2583-3eb2-4e6f-b527-c827a892e2b3)

Click `Open Tray`. If the button stays pressed, click it a second time, or disable the `Sticky` option in the `Pads` menu. Move the `Disk Index` slider, then click `Close Tray` (twice if necessary).

Number 0 is the first disc in the bundle, -1 is no disc (empty tray).