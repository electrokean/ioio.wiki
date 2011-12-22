# Downloads
In this page you'll find the official releases of all the software and firmware you'll need for working with IOIO, packed for easy download.
For information on how to install firmware images on your board, please refer to [The IOIO Manager Application page](The-IOIO-Manager-Application).

## Android Software and IOIO Application Firmware Images
<table>

<tr><th>Version</th><th>Android Software (IOIOLib and examples)</th><th>Application Image Bundle (click or scan)</th><th>Supported Platforms</th><th>Main Features</th></tr>

<!-- ******************* VERSION 3.10 ********************** -->
<tr>
  <td>3.11</td>
  <td><a href="https://github.com/ytai/ioio/raw/master/release/software/App-IOIO0311.zip">App-IOIO0311.zip</a></td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/App-IOIO0310.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FApp-IOIO0310.ioioapp"></a>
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
      <li><b>Note</b>: Upgrade ADT and SDK tools to V15 in order to use the Android software.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 3.2 ********************** -->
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

<!-- ******************* VERSION 3.1 + App 3.11 ********************** -->
<tr>
  <td>3.1 + App V3.11 (<b>Release Candidate</b>)</td>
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
      <li>A unified image containing Bootloader V3.1 and App V3.11. No new functionality here - just a shortcut.</li>
      <li>Fix handling of composite USB devices.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 3.0 + App 3.10 ********************** -->
<tr>
  <td>3.0 + App V3.10</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0300-App-IOIO0310.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fbootloader%2FBoot-IOIO0300-App-IOIO0310.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0300-App-IOIO0310.zip">Boot-IOIO0300-App-IOIO0310.zip</a>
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
      <li>A unified image containing Bootloader V3.0 and App V3.10. No new functionality here - just a shortcut.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 3.0 ********************** -->
<tr>
  <td>3.0</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0300.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fbootloader%2FBoot-IOIO0300.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0300.zip">Boot-IOIO0300.zip</a>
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
</table>
