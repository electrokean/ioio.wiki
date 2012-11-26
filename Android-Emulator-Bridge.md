# IOIO Android Emulator Bridge

## Introduction

Since IOIO can work with both Android and PC, wouldn't it be cool if it could work with the Android emulator? You got it!

If you like using the Android emulator for developing Android apps, and would like to use if for IOIO-based application development, the IOIO Android Emulator Bridge is what you are looking for. Please note that this is an **experimental** tool, so it might be a little bit rough around the edges. Feel free to report any issues on [[the ioio-users list|https://groups.google.com/forum/#!forum/ioio-users]] or open an issue on GitHub.

## Download

The download link to the latest version is in [[the Downloads page|Downloads]] under "Tools".

## Usage

You need to start by connecting the IOIO to your PC (over Bluetooth or USB), as described [[on this page|Using-IOIO-With-a-PC]]. Once you are connected, and know the port identifier, the bridge tool must be running in the background as long as you want to use the IOIO from the emulator. Open a command shell and run:

    adb -e forward tcp:4545 tcp:4545
    java -jar bridge.jar <serial_port_id>

What you just did here is:
- The first command starts a background program on your PC waiting for TCP connections on port 4545 and passing them to TCP port 4545 on the emulator (which is where the IOIO library is listening for an incoming IOIO connection).
- The second command runs the bridge tool, which waits for a IOIO to connect as a serial port, and as soon as it does, opens a TCP connection to port 4545 on localhost and bridges the serial connection to the TCP connection.

To exit, simply press `ctrl-C`.