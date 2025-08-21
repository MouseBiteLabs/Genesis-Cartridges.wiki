**NOTE: This only works for the Advanced Flash cartridges. It will not work for the UV cartridges.** This will also require you have finished assembling your cartridge before flashing will work.

Please visit the <a href="https://github.com/sanni/cartreader/wiki/Overview">OSCR wiki</a> for general instructions on how to set up and use the dumper. The following more specified instructions were written using release V14.3, which was released on August 16, 2024.

# Enable Flashrom Programmer in Arduino Code

You need to enable the "Flashrom Programmer for repro carts" options in the Config.h file of the Arduino code when you program your OSCR. As of release V14.3, this is found at line 185 and 186.

![image](https://github.com/user-attachments/assets/0059c6b5-83ca-4f29-ba57-d7cf0ae4c906)

Just remove the "//" before each of these lines to enable them. Make sure the rest of the config options are correct, then upload them to your OSCR.

# Step 1: Load ROM/Save onto SD Card (if Required)

If you have a ROM from a game you dumped with the OSCR, you won't have to do this step. But if you have a file saved on your PC, you will need to load it onto your SD card for the OSCR. You can also take this opportunity to load any save file you have for the game onto the SD card as well, if you have one.

Once you've done so, put the SD card into the OSCR and turn it on.

# Step 2: Configure your Flash Board

Make sure your board is in the correct configuration for the game you want to make, which for this board is just making sure the jumper for the ROM size is set correctly. Then place your cart (with a shell, ideally) in the slot.

# Step 3: Program the Game

On the OSCR, navigate to Mega Drive/Genesis > Flash CFI. The OSCR will read the game loaded on the board (if there is one already flashed), then prompt you to select the new file to flash. Navigate to where you saved the ROM file, and flash the board. It may take a while to program. If at any point the programming hangs at "Writing flash", your cart may not be placed in the socket properly, or you may have a soldering issue somewhere on your cartridge.

# Step 4: Program the RAM (Optional)

If you have save data you want to load onto the cartridge, navigate to Mega Drive/Genesis > Game Cartridge > Write Save, then select the location you have the save data stored.