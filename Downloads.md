# Downloads
In this page you'll find the official releases of all the software and firmware you'll need for working with IOIO, packed for easy download.

 - For information on how to install firmware images on your IOIO-OTG board, please refer to [The IOIODude Application page](IOIO-OTG-Bootloader-and-IOIODude).
 - For information on how to install firmware images on your IOIO v1 board, please refer to [The IOIO Manager Application page](The-IOIO-Manager-Application).

## Drivers

### Windows
Provide [this file](https://github.com/ytai/ioio/tree/master/driver/ioio.inf) to the "Add Hardware" wizard. For OSX and Linux no driver is needed.

### Linux
Copy [this udev rules file](https://github.com/ytai/ioio/tree/master/driver/50-ioio.rules) to the udev rules directory. More information [here](Using-IOIO-With-a-PC).

## Tools

Latest versions of the tools:
<table>
<tr><th>Tool (link)</th><th>Version</th><th>Comments</th></tr>
<tr><td>[[IOIOManager|https://github.com/ytai/ioio/raw/master/release/apps/IOIOManager-5.apk]] (Android application)</td><td>1.4</td><td>[[Documentation|The-IOIO-Manager-Application]]</td></tr>
<tr><td>[[IOIODude|https://github.com/ytai/ioio/raw/master/release/apps/IOIODude-0100.zip]]</td><td>1.00</td><td>[[Documentation|IOIO-OTG-Bootloader-and-IOIODude]]</td></tr>
<tr><td>[[IOIOBridge|https://github.com/ytai/ioio/raw/master/release/apps/IOIOBridge-0100.zip]]</td><td>1.00</td><td>[[Documentation|IOIO-Bridge]]</td></tr>
</table>

Older versions of all the tools can be found [[here|https://github.com/ytai/ioio/tree/master/release/apps]].

## Android Software and IOIO Application Firmware Images
<table>

<tr><th>Version</th><th>Android Software (IOIOLib and examples)</th><th>Application Image Bundle (click or scan)</th><th>Supported Platforms</th><th>Main Features</th></tr>
<!-- ******************* VERSION 3.26 ********************** -->
<tr>
  <td>3.26 (<b>release candidate</b>)</td>
  <td><a href="https://github.com/ytai/ioio/raw/master/release/software/App-IOIO0326.zip">App-IOIO0326.zip</a></td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/App-IOIO0326.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FApp-IOIO0326.ioioapp"></a>
  </td>
  <td>
    <ul>
      <li>IOIO0021</li>
      <li>IOIO0022</li>
      <li>IOIO0023</li>
    </ul>
    (Bootloader V3.x)
  </td>
  <td>
    See <a href="Release-Notes">release notes</a>.
  </td>
</tr>

<!-- ******************* VERSION 3.24 ********************** -->
<tr>
  <td>3.24 (<b>recommended</b>)</td>
  <td><a href="https://github.com/ytai/ioio/raw/master/release/software/App-IOIO0324.zip">App-IOIO0324.zip</a></td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/App-IOIO0324.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FApp-IOIO0324.ioioapp"></a>
  </td>
  <td>
    <ul>
      <li>IOIO0021</li>
      <li>IOIO0022</li>
      <li>IOIO0023</li>
    </ul>
    (Bootloader V3.x)
  </td>
  <td>
    <ul>
      <li>Fixed bug in analog input.</li>
      <li>Minor bug in TWI software.</li>
    </ul>
    See <a href="Release-Notes">release notes</a>.
  </td>
</tr>

<!-- ******************* VERSION 3.23 ********************** -->
<tr>
  <td>3.23</td>
  <td><a href="https://github.com/ytai/ioio/raw/master/release/software/App-IOIO0323.zip">App-IOIO0323.zip</a></td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/App-IOIO0323.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FApp-IOIO0323.ioioapp"></a>
  </td>
  <td>
    <ul>
      <li>IOIO0021</li>
      <li>IOIO0022</li>
      <li>IOIO0023</li>
    </ul>
    (Bootloader V3.x)
  </td>
  <td>
    <ul>
      <li>Open Accessory support.</li>
      <li>IOIOLib refactoring. API changes.</li>
      <li>AbstractIOIOActivity connects/disconnects in onStart/onStop.</li>
      <li>Buffered reading of analog input.</li>
      <li>Batched write operations.</li>
      <li>Some fixes to UART.</li>
    </ul>
    See <a href="Release-Notes">release notes</a>.
  </td>
</tr>
<!-- ******************* VERSION 3.11 ********************** -->
<tr>
  <td>3.11</td>
  <td><a href="https://github.com/ytai/ioio/raw/master/release/software/App-IOIO0311.zip">App-IOIO0311.zip</a></td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/App-IOIO0311.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FApp-IOIO0311.ioioapp"></a>
  </td>
  <td>
    <ul>
      <li>IOIO0021</li>
      <li>IOIO0022</li>
      <li>IOIO0023</li>
    </ul>
    (Bootloader V3.x)
  </td>
  <td>
    <ul>
      <li>Added support for Bluetooth dongles.</li>
      <li>Added support for multi-IOIO applications.</li>
      <li>USB layer overhaul - fixes many issue with Android device compatibility.</li>
      <li><b>Note</b>: Upgrade ADT and SDK tools to V15+ in order to use the Android software.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 3.02 ********************** -->
<tr>
  <td>3.02</td>
  <td><a href="https://github.com/ytai/ioio/raw/master/release/software/App-IOIO0302.zip">App-IOIO0302.zip</a></td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/App-IOIO0300.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FApp-IOIO0300.ioioapp"></a>
  </td>
  <td>
    <ul>
      <li>IOIO0001</li>
      <li>IOIO0002</li>
      <li>IOIO0003</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>Added Pulse Input functionality for measurement of pulse width and frequency.</li>
      <li>Increased PWM resolution. In particular this improves hobby servo accuracy.</li>
      <li>Fixed a bug with sending write-only SPI messages.</li>
      <li>Better way to shutdown connection - solved hangs on some platforms.</li>
      <li>Fixed a bug with receiving a value of 0xFF from UART.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 2.0 ********************** -->
<tr>
  <td>2.0</td>
  <td><a href="https://github.com/ytai/ioio/raw/master/release/software/App-IOIO0200.zip">App-IOIO0200.zip</a></td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/App-IOIO0200.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FApp-IOIO0200.ioioapp"></a>
  </td>
  <td>
    <ul>
      <li>IOIO0001</li>
      <li>IOIO0002</li>
      <li>IOIO0003</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>Added ICSP to support IOIO Manager programmer.</li>
      <li>Changed behavior of the IOIO interface: do not disconnect automatically when encountering an incompatible firmware.</li>
      <li>Modified AbstractIOIOActivity to report disconnection and incompatible firmware.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 1.1 ********************** -->
<tr>
  <td>1.1</td>
  <td><a href="https://github.com/ytai/ioio/raw/master/release/software/App-IOIO0101.zip">App-IOIO0101.zip</a></td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/App-IOIO0101.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FApp-IOIO0101.ioioapp"></a>
  </td>
  <td>
    <ul>
      <li>IOIO0001</li>
      <li>IOIO0002</li>
      <li>IOIO0003</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>Original SparkFun release, back-ported to support IOIO0003 platform (V1.6 boards).</li>
    </ul>
  </td>
</tr>

</table>

## IOIO Bootloader

<table>

<tr><th>Version</th><th>Bootloader Image Bundle (click or scan)</th><th>Hex bundle (for use with a programmer)</th><th>Supported Hardware</th><th>Main Features</th></tr>

<!-- ******************* VERSION 3.06 + App 3.26 ********************** -->
<tr>
  <td>3.06 + App V3.26 (<b>release candidate</b>)</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0306-App-IOIO0326.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fbootloader%2FBoot-IOIO0306-App-IOIO0326.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0306-App-IOIO0326.zip">Boot-IOIO0306-App-IOIO0326.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0012</li>
      <li>SPRK0013</li>
      <li>SPRK0014</li>
      <li>SPRK0015</li>
      <li>SPRK0016</li>
      <li>MINT0010</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>A unified image containing Bootloader V3.06 and App V3.26. See <a href="Release-Notes">release notes</a> for each of them.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 3.06 ********************** -->
<tr>
  <td>3.06 (<b>release candidate</b>)</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0306.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fbootloader%2FBoot-IOIO0306.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0306.zip">Boot-IOIO0306.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0012</li>
      <li>SPRK0013</li>
      <li>SPRK0014</li>
      <li>SPRK0015</li>
      <li>SPRK0016</li>
      <li>MINT0010</li>
    </ul>
  </td>
  <td>
    See <a href="Release-Notes">release notes</a>.
  </td>
</tr>

<!-- ******************* VERSION 3.04 + App 3.24 ********************** -->
<tr>
  <td>3.04 + App V3.24 (<b>recommended</b>)</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0304-App-IOIO0324.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fbootloader%2FBoot-IOIO0304-App-IOIO0324.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0304-App-IOIO0324.zip">Boot-IOIO0304-App-IOIO0324.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0012</li>
      <li>SPRK0013</li>
      <li>SPRK0014</li>
      <li>SPRK0015</li>
      <li>SPRK0016</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>A unified image containing Bootloader V3.04 and App V3.24. See <a href="Release-Notes">release notes</a> for each of them.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 3.04 ********************** -->
<tr>
  <td>3.04 (<b>recommended</b>)</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0304.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fbootloader%2FBoot-IOIO0304.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0304.zip">Boot-IOIO0304.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0012</li>
      <li>SPRK0013</li>
      <li>SPRK0014</li>
      <li>SPRK0015</li>
      <li>SPRK0016</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>Fixed hang when connecting to devices without IOIO Manager.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 3.03 + App 3.23 ********************** -->
<tr>
  <td>3.03 + App V3.23</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0303-App-IOIO0323.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fbootloader%2FBoot-IOIO0303-App-IOIO0323.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0303-App-IOIO0323.zip">Boot-IOIO0303-App-IOIO0323.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0012</li>
      <li>SPRK0013</li>
      <li>SPRK0014</li>
      <li>SPRK0015</li>
      <li>SPRK0016</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>A unified image containing Bootloader V3.03 and App V3.23. See <a href="Release-Notes">release notes</a> for each of them.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 3.03 ********************** -->
<tr>
  <td>3.03</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0303.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fbootloader%2FBoot-IOIO0303.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0303.zip">Boot-IOIO0303.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0012</li>
      <li>SPRK0013</li>
      <li>SPRK0014</li>
      <li>SPRK0015</li>
      <li>SPRK0016</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>Fixed handling of composite USB devices.</li>
      <li>Fixed a bug preventing some devices to enumerate after IOIO power-cycle.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 3.01 + App 3.11 ********************** -->
<tr>
  <td>3.01 + App V3.11</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0301-App-IOIO0311.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fbootloader%2FBoot-IOIO0301-App-IOIO0311.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0301-App-IOIO0311.zip">Boot-IOIO0301-App-IOIO0311.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0012</li>
      <li>SPRK0013</li>
      <li>SPRK0014</li>
      <li>SPRK0015</li>
      <li>SPRK0016</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>A unified image containing Bootloader V3.01 and App V3.11. No new functionality here - just a shortcut.</li>
      <li>Fix handling of composite USB devices.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 3.01 ********************** -->
<tr>
  <td>3.01</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0301.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fbootloader%2FBoot-IOIO0301.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0301.zip">Boot-IOIO0301.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0012</li>
      <li>SPRK0013</li>
      <li>SPRK0014</li>
      <li>SPRK0015</li>
      <li>SPRK0016</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>The application now manages its own connection. The bootloader relies on ADB for application firmware updates.</li>
      <li>USB layer overhaul - fixes many issue with Android device compatibility.</li> 
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 1.0 ********************** -->
<tr>
  <td>1.0</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0100.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fbootloader%2FBoot-IOIO0100.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0100.zip">Boot-IOIO0100.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0012</li>
      <li>SPRK0013</li>
      <li>SPRK0014</li>
      <li>SPRK0015</li>
      <li>SPRK0016</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>Original bootloader providing an ADB connection to the application layer via BLAPI.</li>
    </ul>
  </td>
</tr>

</table>

## Miscellaneous Application Firmware Images
<table>

<tr><th>Name / Version</th><th>Application Image Bundle (click or scan)</th><th>Supported Platforms</th><th>Main Features</th></tr>

<!-- ******************* BLINK V2 ********************** -->
<tr>
  <td>Blink V2</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/Blink-IOIO0002.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FBlink-IOIO0002.ioioapp"></a>
  </td>
  <td>
    <ul>
      <li>IOIO0021</li>
      <li>IOIO0022</li>
      <li>IOIO0023</li>
    </ul>
    (Bootloader V3.x)
  </td>
  <td>
    <ul>
      <li>A very simple firmware application, which blinks the on-board LED (with no communication to the Android).</li>
    </ul>
  </td>
</tr>

<!-- ******************* BLINK V1 ********************** -->
<tr>
  <td>Blink V1</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/Blink-IOIO0001.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FBlink-IOIO0001.ioioapp"></a>
  </td>
  <td>
    <ul>
      <li>IOIO0001</li>
      <li>IOIO0002</li>
      <li>IOIO0003</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>A very simple firmware application, which blinks the on-board LED (with no communication to the Android).</li>
    </ul>
  </td>
</tr>

<!-- ******************* RGB LED Matrix Firmware ********************** -->
<tr>
  <td>RGB LED Matrix</td>
  <td>   
 <a href="https://github.com/ytai/ioio/raw/rgb-led/release/firmware/application/App-MIRR0003.ioioapp?raw=true">
<img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Frgb-led%2Frelease%2Ffirmware%2Fapplication%2FApp-MIRR0003.ioioapp?raw=true"></a>
  </td>
  <td>
    <ul>
      <li>IOIO0021</li>
      <li>IOIO0022</li>
      <li>IOIO0023</li>
    </ul>
    (Bootloader V3.x)
  </td>
  <td>
    <ul>
  <li>Supports the 32x32 RGB LED Matrix from Seeedstudio</a> </li>
      <li>Supports the <a href="http://www.adafruit.com/products/420">16x32 RGB LED Matrix from Adafruit</a> </li>
 
    </ul>
  </td>
</tr>
</table>