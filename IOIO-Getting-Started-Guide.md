IOIO Getting Started Guide
==================

Setting Up Your Environment
---------------------------------

###Hardware
You'll need:

- A IOIO (dah!)
- A programmer that can program PIC24FJxxxDAxxx. The cheapest one is probably a PICKit3 clone, like [this one] (http://www.sureelectronics.net/goods.php?id=1128). You'll only need the programmer for flashing the bootloader or for line-by-line debugging. If you have a IOIO with the proper bootloader already installed, you can develop firmware and run it on the device without a programmer.
- An Android device. You'll need Android 2.* if you want to be able to use the Android device as a programmer.

###Software
At the time of writing this, Microchip's development environment is only properly available for Windows. There is now MPLAB-X in Beta for all major OS's but it is still rather shaky. Will consider moving to it once it gets better.
You'll need the following software installed on your development machine:

- [MPLAB IDE](http://www.microchip.com/stellent/idcplg?IdcService=SS_GET_PAGE&nodeId=1406&dDocName=en019469&part=SW007002#P171_5058)
- [MPLAB C30 Compiler LITE](http://www.microchip.com/stellent/idcplg?IdcService=SS_GET_PAGE&nodeId=1406&dDocName=en535364)
- [Git](http://git-scm.com/download)
- [Eclipse IDE for Java developers](http://www.eclipse.org/downloads/) + [Android SDK](http://developer.android.com/sdk/) + [ADT plugin](http://developer.android.com/sdk/eclipse-adt.html#installing)
- [Microchip Application Libraries](http://www.microchip.com/stellent/idcplg?IdcService=SS_GET_PAGE&nodeId=2680&dDocName=en547784)


What is the Bootloader?
---------------------------
The bootloader is a piece of firmware, running on the PIC24 microcontroller that is on the IOIO board.
This firmware is always the first thing that runs when the IOIO is powered on.
Roughly speaking, at power-up the bootloader will do the following:

- Wait for Android device to connect and establish a USB connection (this step will fail if the Android's USB debugging is not enabled).
- Establish an ADB connection.
- Using ADB, search for an application called ioio.manager, authenticate it by comparing its cert public key against a known value (currently skipped).
- Using ADB. figure out the data directory of the ioio.manager app (currently skipped and assumed to be /data/data/ioio.manager/files).
- Using the ADB file access protocol ("sync:"), read a file called image.ioio in this directory. This file contains an application firmware in a special format discussed below.
- Flash this image and run it.

Once the application firmware is executing, the bootloader is still responsible for providing it with some services, mostly ADB connections and Flash read/write.

Building the Bootloader
---------------------------
You can skip this step if you have a IOIO with a bootloader or already have the bootloader image.
The bootloader project file is in firmware/bootloader/Bootloader.mcp
Depending on whether your using a V0.3/V0.4 board or a V1.0/V1.1 board, you need to change the following project settings:

###V0.3/V0.4

- Under Configure > Select Device menu, choose PIC24FJ256DA206.
- Make sure the project has a file called boot_p24FJ256DA206.gld in the "Linker Script" project folder.

###V1.0/V1.1

- Under Configure > Select Device menu, choose PIC24FJ128DA106.
- Make sure the project has a file called boot_p24FJ128DA106.gld in the "Linker Script" project folder.

Build the project in MPLAB to produce the bootloader image (Bootloader.hex).
There's a pre-processor macro called ENABLE_LOGGING which causes the bootloader to output debug messages on a 38400 UART pin. However, the bootloader link stage will fail for memory constraints, so the linker scripts need to be tweaked to allow more RAM for the bootloader.

Flashing the Bootloader
---------------------------
You can skip this step if your IOIO already has a bootloader and you don't care about modifying the bootloader.
You can use PICKit3 from within MPLAB. Just select it for the "programmer" menu.
Connect it to IOIO as follows:

### V0.3/V0.4 boards:
Not all boards have a silk-screen, so hold the board with the top side (on with the components) facing you with the USB jack on the right.
- PICKit3 pin 1> (Vpp) - IOIO pin 28 (one pin above the bottom-left corner).
- PICKit3 pin 2   (Vdd) - IOIO 3.3V (the 2x3 pin block next to the USB jack)
- PICKit3 pin 3   (Vss) - IOIO GND (the 4x1 pin block next to the USB jack + one pin above it)
- PICKit3 pin 4   (PGD) - IOIO pin 35 (bottom row, 7th from the left. Exactly underneath the bottom corner of the PIC chip).
- PICKit3 pin 5   (PGC) - IOIO pin 34 (bottom row, 6th from the left. One pin to the left of the previous one).
- 5V to IOIO 5V (all 4 pins on the right edge) OR 7.5V-12V to IOIO Vin (the 3x1 pin block next to the voltage regulators)
- (optional) 3.3V UART-RX to IOIO pin 2 (top row, 2nd from the right) will give some debug output. Set to 1 stop bit, 38400 baud.

###V1.0 board:

- PICKit3 pin 1> (Vpp) - IOIO pin 30
- PICKit3 pin 2   (Vdd) - IOIO 3.3V
- PICKit3 pin 3   (Vss) - IOIO GND
- PICKit3 pin 4   (PGD) - IOIO pin 37
- PICKit3 pin 5   (PGC) - IOIO pin 36
- 5V to IOIO 5V OR 7.5V-12V to IOIO Vin
- (optional) 3.3V UART-RX to IOIO pin 4 will give some debug output. Set to 1 stop bit, 38400 baud.

###V1.1 board:

- PICKit3 pin 1> (Vpp) - IOIO mclr pin
- PICKit3 pin 2   (Vdd) - IOIO 3.3V
- PICKit3 pin 3   (Vss) - IOIO GND
- PICKit3 pin 4   (PGD) - IOIO pin 36
- PICKit3 pin 5   (PGC) - IOIO pin 35
- 5V to IOIO 5V OR 7.5V-12V to IOIO Vin
- (optional) 3.3V UART-RX to IOIO pin 4 will give some debug output. Set to 1 stop bit, 38400 baud.

Building the Demo App Firmware
-------------------------------------
A demo app is in firmware/app. It demonstrates basic usage of the API provided by the bootloader, called BLAPI. The API is in firmware/blapi. In this directory there's also linker scripts that any IOIO app should be linked with. They enforce the bootloader ABI, i.e. RAM/ROM locations bootloader symbol addresses, etc.
Open the IOIOApp.mcp file in MPLAB and build it.
The demo app relies on files existing in the Microchip Application Libraries, which you may not have or have installed in a different place then expected. Relocate these file if needed. Those files also exist in bootloader/microchip, so you might take them from there.
The resulting hex file now contains the application executable, but needs to be converted to a format that the bootloader understands.

Converting a Firmware Hex File to IOIO Format
------------------------------------------------------
A simple utility is provided in tools/hex2ioio. It gets two arguments, one is an input hex file (of an application firmware), the other is the result filename (conventionally, with a .ioio suffix).
The .ioio file contains the exact same information as the hex file, but it is more compact and much simpler to process by the bootloader.

BlueTooth Programmer
---------------------------
This is a very simple Android app for developers. What it does is listen on a BlueTooth serial socket. When data comes in, it stores it in a file called image.ioio in the exact location the bootloader looks at. Effectively, this allows the Android device to function as a wireless firmware programmer. The app is only available for Android 2.*, since this is when they introduced BlueTooth API.
The application code and Eclipse project is under software/IOIOManagerBT. Build it and install it on your Android device.
When you run the application, all it does is launch a service that will be indicated by a IOIO+BT notification icon. To stop, expand the notification drawer and click the icon.
In order to work with the BT programmer, you first need to pair your Android device to your workstation and map the "IOIO Programmer " BlueTooth service to a serial port.
Then, whenever you want to copy a new firmware to the Android device, just open a connection on this port, send the bytes and close the connection. A pop-up message should appear on the Android device, confirming reception of the new image. On Linux (or Cygwin), this is very conveniently done by issuing a command similar to this one:
cp myimage.ioio /dev/ttyS21
Where the actual serial port mapped should replace /dev/ttyS21

Final Check
-------------
If all is well, you can now reset the IOIO and connect it to the Android device. Make sure the Android has USB debugging switched on.
The LED turns on when an ADB connection is established. Then, the sample app starts running. At the time of writing this, the sample app reads a file from the Android file-system and prints it via UART2 on the same pin used for bootloader logging (see above). Then it starts blinking the on-board LED in short bursts.
If this works - congratulations - you've completed the entire cycle and are now ready to develop your own firmware!