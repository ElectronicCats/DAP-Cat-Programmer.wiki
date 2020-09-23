## Quick Installation

1. Download "UsbSerialAdaptor.ino.ch552.hex" form
 [releases](https://github.com/ElectronicCats/DAP-Cat-Programmer/releases)
2. Download CH55x Programming tool for Bootloader Ver2.3.1 and 2.4.0

    **Windows**

- [WCHISPTool](http://www.wch.cn/download/WCHISPTool_Setup_exe.html)

    **Mac or Linux**

- [ch55x-isptool](https://github.com/ElectronicCats/ch55x-isptool)

3. Enter in mode boot, press button "BOOT" then press button "RESET", release button RESET then BOOT, your PC should detect a USB device.

4. Program the device.
5. Ready you have a USB-Serial Converter

## Advanced Installation

### Ch55xduino: Small Devices Arduino for ch55x devices

1. To add board support for our products, start Arduino and open the Preferences window (**File** > **Preferences**). Now copy and paste the following URL into the 'Additional Boards Manager URLs' input field:

	https://raw.githubusercontent.com/DeqingSun/ch55xduino/ch55xduino/package_ch55xduino_mcs51_index.json


- If there is already an URL from another manufacturer in that field, click the button at the right end of the field. This will open an editing window allowing you to paste the above URL onto a new line.

- Press the "OK" button.
- Open the "boards manager" that is in tools --> Board --> board manager.
- Now write "ch55xduino" (without quotes) in the search bar.
- Click in install, jus wait to finish to install and only close the window. 
- In tools --> Boards, scroll to down in the board´s list you can see the ch55duino boards.

![](https://github.com/ElectronicCats/DAP-Cat-Programmer/blob/master/Docs/Board_manager.png)

2. Replace board.txt

In the folder ".Arduino15" replace board.txt file with [our board.txt file](https://github.com/ElectronicCats/ch55xduino/blob/ch55xduino/ch55xduino/ch55x/boards.txt)
3. Restart Arduino IDE
4. Our device works at 3.3v 16 Mhz requires this special configuration, configure your arduino IDE as follows, 

![](https://github.com/ElectronicCats/DAP-Cat-Programmer/blob/master/Docs/Settings_IDE.png)

5. Open sketch for example [UsbSerialAdaptor](https://github.com/ElectronicCats/DAP-Cat-Programmer/tree/master/firmware/UsbSerialAdaptor) and upload
