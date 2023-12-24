Welcome to the Korg-PA800 upgrade wiki page.
Couple of months ago I bought a used Krog PA800 and I decided to upgrade it. I have done extensive search on net and used these materials to co complete this project. As this project getting close to be completed, I have decided to share these information on GitHub. as this is my first experience on github so please be patient and forgive me for all the blunders that I will commit here.

The upgrade is consisting of 3 major parts.


1.  upgrade memory from 64 to 256 MB
2.  upgrade the display to a 10-inch HDMI
3.  add a mini-PC to keyboard 

First thing you need to have a copy of service manual for Krog PA800



[korg_pa800_sm.pdf](https://github.com/Persiandoc/Korg-PA800/files/13557135/korg_pa800_sm.pdf)




I am also going to post the service manual for KORG PAx2Pro that might come handy for some clarification as these two models have lot o similarity.




[korg_pa2x_pro_orgen_sm (1).pdf](https://github.com/Persiandoc/Korg-PA800/files/13557387/korg_pa2x_pro_orgen_sm.1.pdf)

UPGRADING MEMORY

Before explaining how to install had drive , you need to know how to open the keyboard case. These two videos show you how to open the case.(matter of fact they explain how to install a 256 MB internal memory that we are later going to explain here later)

[Korg pa800 256mb upgrading manuel](https://www.youtube.com/watch?v=STD_qooo18k&t=1s)

[KORG PA800 256MB UPGRADE](https://www.youtube.com/watch?v=q7COMLEqN70)

The first thing you need to do to upgrade memory is to install a hard internal drive.
The Korg PA800 has an option to install an internal hard drive. There is a cable that designed to connect to a korg kit for hard drive. But you dont need a Korg kit all you need is a flash memory and piece of hard plastic to mount the flash memory on it.You need to cut the connector at the end of cable and connect he wires to USb break out.
here is some  pictures that shows how is done:

the original cable that designed to connect to the HD

![HD cable  actual](https://github.com/Persiandoc/Korg-PA800/assets/149471121/3ef405a6-a28e-4181-bf61-39a3e19bbf7d)

the schematic of the cable with explanation of the wires 

![HD cable](https://github.com/Persiandoc/Korg-PA800/assets/149471121/a7f892bd-e5f3-4ace-841b-68201495c76d)
as you can see the cable essentially is USB cable wit two extra wire that we dont need them (the orange cable is a 5 volt that I use it to install a fan for the system by adding an extra USB bereak out as shown in the picture ) . the end result would be likethis:

![IMG_0872](https://github.com/Persiandoc/Korg-PA800/assets/149471121/9f02d7b5-6b7c-4726-b15d-e32abeb3b15c)

Now you need to get flash memory and format it and stick it in USB socket that you just build , mount the plastic using 4 small screws as imn picture . Close the case and turn on the keyboard.
Coagulation you have a new hard drive installed and you can see it by going to media .
Her eis a picture of the break out and the link to amazon to buy them:


![USB breakout](https://github.com/Persiandoc/Korg-PA800/assets/149471121/c30db3d7-af08-4f3c-8697-49d0ad706bca)


[USB breakout](https://www.amazon.com/Breakout-Module-Female-Adapter-Pinboard/dp/B09SR549SR/ref=sr_1_1?crid=18IKEPXIW56PD&keywords=Teyleten%2BRobot%2B10Pcs%2BUSB%2B2.0%2BBreakout%2BBoard&qid=1703366440&s=electronics&sprefix=teyleten%2Brobot%2B10pcs%2Busb%2B2.0%2Bbreakout%2Bboard%2Celectronics%2C258&sr=1-1&th=1)

The next step is to install the 256 MB RAm as described in those two videos that posted earlier .
You can buy the RAM on Ebay , the address:


[Korg 256 MB RAM module ](https://www.ebay.com/itm/295427750115)

After installing the new RAM , your device still doesn't show that and you need to install the new software 
Download this file:

https://drive.google.com/file/d/1TkkXK3KZ6e9f-W88EEKHB8QvBnCBwb-e/view

download the file and unpack it , it has 3 file in package. Unzip it on flash memory
these 3 files are 

1-Pa800_Format.pkg

2-Pa800_os_res_v202.pkg

3-KORG PA800 256MB RAM OS v2.02.pkg

The first file is to format your device , the second file installs the reset factory file from korg and the third file is the OS for 256 OS.
Un pack these three file on a formatted flash memory and insert the flash in turn off PA800 , then turn on the keyboard and press Intro1 button and start with first file (formatting your keyboard. After you finished the formatting turn off the keyboard and turn it on and press Inro1 button the execute the second file after finishing the installation repeat the process and execute the third file . After finishing installing the third file turn off the device and turn on again at this junction your keyboard now showing 256 MB RAM and you  can use it now!







