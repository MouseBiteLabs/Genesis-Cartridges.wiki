# Programming with the GQ4x4

This is the most straightforward way to program UV EPROMs, and is my preferred way to program 27C160 and 27C322 chips for the Advanced UV boards.

## Step 1: Configure the Adapter Board

The GQ4x4 includes a programming adapter board with ZIF sockets. Before programming a 27C160 or 27C322, you have to configure J1 to the proper setting (boxed in red). Move the jumper to the top two pins to program 27C160s, or to the bottom two pins to program 27C322s.

![image](https://github.com/user-attachments/assets/a16f5d0f-6414-43bc-b39f-1ae31b02ba8c)

Make sure when you place the adapter board in the ZIF socket that you line up the 36 (2x rows of 18) header pins on the bottom of the socket. There should be four empty pins on the top.

![image](https://github.com/user-attachments/assets/216c7584-e5a8-4e1a-bbef-58ac65f85a7c)

## Step 2: Do a Blank Check

Open the GQ4x4 software, and select the proper IC from the Device list on the left bar, or in the top menu. (You can pull this up with CTRL+D)

![image](https://github.com/user-attachments/assets/0b64df0d-4bbc-4773-833d-5c96ca9c7a30)

Click the "Blank Check" button to make sure your chip is blank. Note that if your chip is dead, or you have poor connections, you may read a blank when the chip actually is not blank.

## Step 3: Load your ROM in Software, and Byteswap

Load the ROM file using the top menu, and when prompted, select the Binary file format.

![image](https://github.com/user-attachments/assets/71ad9602-48c5-4467-b796-af0b16bc2762)

You can see the ROM data in the "Buffer" tab.

![image](https://github.com/user-attachments/assets/da6b906e-cf46-43b9-a40d-47cb63f65bf0)

Before you program the file, you need to make sure it has proper endianness. If it does not, you need to do a byteswap. An easy way to tell this is by looking at the ASCII data at the top of the ROM - if it says "ESAGG NESESI" instead of "SEGA GENESIS" (or "ESAGM GE ARDVI E" instead of "SEGA MEGA DRIVE") then you've got it correct. If not, then you will need to byte swap your ROM. To do this, just click the "A<>B" button at the top.

![image](https://github.com/user-attachments/assets/7c8fda3a-8d9e-4785-8e11-21218ccd7da2)

Now click the "Write" button to write the data to the ROM. If programming fails immediately, then you either have a bad chip or a poor connection, or a wrong configuration. If it fails in the middle of programming, then you may have a faulty chip.

# Programming with the T48 and Programming Adapter

See the tutorial in the <a href="https://github.com/MouseBiteLabs/27C322-TL866-Adapter?tab=readme-ov-file">27C322-TL866 Adapter repository</a>. Remember that this adapter still works with the T48 programmer.