# Step 1: Prepare the ROM

The only thing you have to worry about when programming to these chips is that you are programming with the correct endianness. Genesis is big endian. What this means isn't super important, but when you're about to program your chip(s), you need to make sure you're programming them as big endian. An easy way to tell this is by looking at the ASCII data at the top of the ROM - if it says "ESAGG NESESI" instead of "SEGA GENESIS" (or "ESAGM GE ARDVI E" instead of "SEGA MEGA DRIVE") then you've got it correct. If not, then you will need to byte swap your ROM. 

An easy way to do this is with the GQ-4x4 software, click the "A<>B" button at the top.

![BYTESWAP](https://private-user-images.githubusercontent.com/97127539/483923843-dfa969a6-1aaa-4834-a7c4-57177def0898.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTY2MDcxOTUsIm5iZiI6MTc1NjYwNjg5NSwicGF0aCI6Ii85NzEyNzUzOS80ODM5MjM4NDMtZGZhOTY5YTYtMWFhYS00ODM0LWE3YzQtNTcxNzdkZWYwODk4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA4MzElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwODMxVDAyMjEzNVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTVmZWY5NDExNTU1OGQ0ZjI3YzVjYjBmNDVhYzUwZmNkMzA0YzE3MjEwNmI1MDlkMmMxODA5YzI0MzJhNzY2OTAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.Znb1gcccrluSqmhPiRaCth71e4spS5Mr5oxvr0ckdFw)

Be sure to save this ROM file (if you need to swap the bytes) to a new file.

# Step 2: Split your ROM (if necessary)

If your game is larger than 2 MB, the size of one M29F160 chip, then you'll need to split your ROM file so you can program each half onto a separate M29F160. <a href="https://www.romhacking.net/utilities/812/">Use the free file splitter tool at Romhacking.net for this.</a> It's very easy to use - just select your ROM file, select the folder you want it to be saved in, and set the file size for 2 MB.

<img width="515" height="350" alt="image" src="https://github.com/user-attachments/assets/63e90365-0f15-4d5a-b5e8-99e818ecaada" />

# Step 3: Programming the Chip(s)

Programming M29F160 chips with the standalone <a href="https://xgecu.myshopify.com/products/xgecu-new-t48-tl866-3gprogrammer-v12-01-support-28000-ics-for-spi-nor-nand-flash-emmc-bga153-162-169-100-221-tsop-sop-plcc">T48 programmer</a> is pretty straightforward. You will need the <a href="https://xgecu.myshopify.com/products/100-original-xgecu-adp_f48_ex-1-tsop48-special-adapter-for-nor-flash-only-use-on-t48-tl866-3g-programmer">TSOP48 adapter</a> to program, though. Just place the chip in the adapter, load the ROM file in the programming software, and flash the chip.

![image](https://github.com/user-attachments/assets/f264b5b0-e4c3-4922-8ca1-7b7120021cca)

Be sure you have selected the proper chip in the Select IC drop down menu.

![image](https://github.com/user-attachments/assets/9b7451f1-5312-4571-86dc-6672c940b55a)

Remember to mark your chips if you need multiple ones, i.e. two chips for a 4 MB game. Don't mix the order up! U1 will have the first half of the game, U2 will have the second half.