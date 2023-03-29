## Welcome to the s14clock wiki!
The intention is to provide support for s14clock users. Initially it will be Q&A captured via interaction w/ s14clock users.

* [Erase and Flash All](###erase-and-flash-all)
* [Flash New Firmware](###flash-new-firmware)
* [Soldering Tips](###soldering-tips)


**2023-03-26** The most common problem with soldering is cold solder joints. To avoid this you can heat the component with your iron first, then apply solder, and wait for one or two seconds before lifting your iron. See [soldering tips](###soldering-tips).

**2023-03-22** with 6 units of S14-24 shipped out, it is discovered that the ESP32 AP (initial setup mode) may not accept password or connection. This could happen after the unit have been "disconnect" (i.e. forget WIFI credentials) one or several times. I had discovered this while preparing assembled units to be shipped out. In this case, one need to erase the S2 mini, and [flash everything](###erase-and-flash-all) (including bootloader) to correct this issue.


### Soldering Tips
>You may discover some digits or segments does not light up, and this is caused by cold solder joints. The following map (for S14-24) allow you to trace which connections need to be reflowed to fix these joints. If you have a flew of these, reflow all joints (add flux, allow solder on joint for an extra second, etc) can help.

**S14-24 (24 character unit)**
|Joint       |Joint       |Joint       |Joint       |
|------------|------------|------------|------------|
|SEG A -IO 11|SEG B -IO 13|SEG C -IO 1 |SEG D -IO 5 |
|SEG E -IO 2 |SEG F -IO 14|SEG G1-IO 3 |SEG G2-IO 4 |
|SEG H -IO 8 |SEG J -IO 9 |SEG K -IO 10|SEG L -IO 12|
|SEG M -IO 6 |SEG N -IO 7 |SEG dp-N/A  |            |
|DIG 1 -IO 34|DIG 2 -IO 16|DIG 3 -IO 17|DIG 4 -IO 18|
|DIG 5 -IO 21|DIG 6 -IO 33|DIG 7 -IO 36|DIG 8 -IO 35|
|P19   -IO 15|            |      -     |            |
|P23   -IO 37|P22   -IO 38|P21   -IO 39|P20   -IO 40|
|DIG 9 -P13  |DIG 10-P14  |DIG 11-P15  |DIG 12-P16  |
|DIG 13-P11  |DIG 14-P6   |DIG 15-P5   |DIG 16-P7   |
|DIG 17-P8   |DIG 18-P9   |DIG 19-P10  |DIG 20-P17  |
|DIG 21-P3   |DIG 22-P2   |DIG 23-P1   |DIG 24-P4   |


**S14-12 (12 character unit)**
|Joint       |Joint       |Joint       |Joint       |
|------------|------------|------------|------------|
|SEG A -IO 17|SEG B -IO 21|SEG C -IO 1 |SEG D -IO 3 |
|SEG E -IO 2 |SEG F -IO 18|SEG G1-IO 5 |SEG G2-IO 4 |
|SEG H -IO 34|SEG J -IO 33|SEG K -IO 36|SEG L -IO 9 |
|SEG M -IO 6 |SEG N -IO 7 |SEG dp-IO 15|            |
|DIG 1 -IO 10|DIG 2 -IO 12|DIG 3 -IO 13|DIG 4 -IO 14|
|DIG 5 -IO 16|DIG 6 -IO 8 |DIG 7 -IO 11|DIG 8 -IO 35|
|DIG 9 -IO 38|DIG 10-IO 37|DIG 11-IO 40|DIG 12-IO 39|

* SEG ?? refers to segments of LED modules, you can locate them from pin labels on back of PCB
* IO ?? refers to IO port of S2 mini unit, they are labeled on the PCB footprint
* 2/4 LED modules are used for 24 characters, digit numbers are extended from left to right, i.e. DIG 24 is D6 of the 4th module.
* P?? refers to the 74HC154D chip, they are pin numbers, you have to count from pin 1 to locate joint (S14-24)
* 74HC154D is a 4 to 16 line decoder, 4 IOs from the S2 mini are expanded to 16 LED module digits (S14-24)

```
    ___ A
  F|\|/|B (HJK)
 G1 - - G2
  E|/|\|C (NML)
    ___ D
```

>When you have ghosting or multiple digits or segments light up when they shouldn't, you may have solder bridges or excessive solder on certain joints (which is adjacent to very thin traces nearby). Try to reflow 74HC154D and remove excessive solder (by wick or other means) if it appears that there are too much.


### Erase and Flash All
* Erase unit and flash everything (including bootloader) again
* Use Chrome or Edge browser on your PC / notebook, navigate to [Adafruit ESPTool](https://adafruit.github.io/Adafruit_WebSerial_ESPTool/).
* Plug in your unit and click "Connect" (upper right corner) on the ESPTool page. Look for the **ESP32-S2** entry. If you do not find it, put the unit to programming mode by holding down the '0' button and press 'Reset'. Try click "Connect" again on the ESPTool page.
* Select the **ESP32-S2** entry and hit "Connect".
* Click the **Erase** button to erase unit's flash space. This will take a few seconds.
* Enter offsets and bin files accordingly;

| Offset| File Name      |
|-------|----------------|
|0x1000 | bootloader.bin |
|0x8000 | partitions.bin |
|0x10000| firmware??_?_?.bin|

>Bin files can be download from the [s14clock source repository](https://github.com/simpleavr/s14clock), select the proper **release** like v2.0.1. Ex. firmware24_2_1.bin for 24 character unit V2.1 firmware.

### Flash New Firmware
>Procedure is similar to [Erase and Flash All](###erase-and-flash-all) Skip "Erase" and flashing only firmware??_?_?.bin at 0x10000 if you only want to upgrade firmware.
Bin files can be download from the [s14clock source repository](https://github.com/simpleavr/s14clock), Ex. firmware24_2_1.bin for 24 character unit V2.1 firmware.




