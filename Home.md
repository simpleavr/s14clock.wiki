## Welcome to the s14clock wiki!
The intention is to provide support for s14clock users. Initially it will be Q&A captured via interaction w/ s14clock users.

**2023-03-22** with 6 units of S14-24 shipped out, it is discovered that the ESP32 AP (initial setup mode) may not accept password or connection. This could happen after the unit have been "disconnect" (i.e. forget WIFI credentials) one or several times. I had discovered this while preparing assembled units to be shipped out. In this case, one need to erase the S2 mini, and flash everything (including bootloader) to correct this issue.

### Erase unit and flash everything (including bootloader) again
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

Bin files can be download from the [s14clock source repository](https://github.com/simpleavr/s14clock), Ex. firmware24_2_1.bin for 24 character unit V2.1 firmware.

*Skip "Erase" and flashing only firmware??_?_?.bin at 0x10000 if you only want to upgrade firmware




