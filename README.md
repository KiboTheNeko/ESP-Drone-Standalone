# Standalone ESP32 drone boards

My own KiCad boards for a small ESP32 drone, added to a fork of Circuit Digest's [ESP-Drone](https://github.com/Circuit-Digest/ESP-Drone). The flight board is also the drone's frame, with the motors mounted at its corners.

| Flight board, front | Flight board, back |
| --- | --- |
| ![Front of the flight board](images/flight-board-front.png) | ![Back of the flight board](images/flight-board-back.png) |

| Camera board, front | Camera board, back |
| --- | --- |
| ![Front of the camera board](images/camera-board-front.png) | ![Back of the camera board](images/camera-board-back.png) |

The images are drawn from the boards' own copper, solder mask, silkscreen and drill layers. The boards have not been manufactured or tested yet.

**Flight board:** 58 mm, two layers. ESP32-WROOM-32D, MPU-6050 motion sensor, FT231XQ USB serial with automatic reset, TLV1117LV33 low-dropout regulator, USB-C and LiPo power switched by a P-channel MOSFET, and four AO3400A motor drivers with B5819W Schottky flyback diodes. There is no LiPo charger on the board.

**Camera board:** 43 mm, two layers. Connects an ESP32-S3 camera module to the flight board over a serial link.

### Flight board revision 2 (2026-12-28)

| Part of the board | Before | Now |
| --- | --- | --- |
| USB-C data pins | D+ and D- swapped on one side, so USB worked one way up only | Both sides match |
| SBUS receiver input | The inverter output was not connected to the ESP32 | Connected to GPIO17. The MPU-6050 interrupt moved to GPIO16 |
| Camera board link | No connector | New header J6 |
| 3.3 V regulator (U2) | AMS1117-3.3, which needs more headroom than one LiPo cell gives | TLV1117LV33, same footprint |
| Flyback diodes (D1-D4) | 1N4148W, 150 mA | B5819W, 1 A Schottky, same footprint |
| MPU-6050 charge pump capacitor (C12) | 0.1 uF | 2.2 nF, as the datasheet asks |
| Battery copper to the motors | 0.25 mm tracks, up to about 200 mOhm | Copper pours, about 22 mOhm at worst |
| Ground | Pour on the back only | Pours on both sides, joined by extra vias |

The resistances are calculated from the board's copper (35 um), not measured. The silkscreen on the back still says V1.

**Buying U2:** use the Texas Instruments TLV1117LV33DCYR (LCSC C15578). A part sold by JSMSEMI under the same number (LCSC C48937499) needs about 1.2 V of headroom and has the same problem as the AMS1117.

**J6 camera link**

| Pin | Signal |
| --- | --- |
| 1 | GND |
| 2 | 5 V on the camera board. Not connected on the flight board |
| 3 | Camera TX to GPIO23 |
| 4 | GPIO5 to camera RX |

Pin 2 is open on purpose. The camera module's 5 V pin is also an output when its own USB is plugged in, and it would feed the flight board's LiPo. Power the camera separately, or add a 5 V boost converter and a series diode first.

**Firmware pins:** the original firmware uses a different pinout. Set these before flashing:

| Function | GPIO |
| --- | --- |
| Motors 1, 2, 3, 4 | 12, 13, 14, 15 |
| MPU-6050 interrupt | 16 |
| SBUS receiver | 17 |
| Battery voltage | 32 |
| LEDs | 18, 19 |
| Camera link RX, TX | 23, 5 |

**Check before ordering**

- KiCad's DRC reports no unconnected nets and 6 errors, all inside the USB-C footprint. Its two locating holes are drawn as plated holes with no copper ring; change them to non-plated (NPTH) and compare the 0.18 mm spacing there with your manufacturer's limits.
- FSYNC (pin 11) on the MPU-6050 is unconnected. The datasheet says to ground it when it is unused.
- GPIO14 can pulse while the ESP32 boots, so motor 3 may twitch. Remove the propellers when testing.
- The USB data lines have no ESD protection.
- The camera header and a battery pour sit close to the ESP32 antenna. Their effect on Wi-Fi range has not been checked.

| Files | Designer |
| --- | --- |
| [`esp32_dron.kicad_sch`](esp32_dron.kicad_sch), [`esp32_dron.kicad_pcb`](esp32_dron.kicad_pcb) | This fork: flight board |
| [`camera_daughter/`](camera_daughter/) | This fork: camera board |
| [`Hardware/`](Hardware/), including its schematic images | Circuit Digest: the original ESP-Drone board |
| [`Firmware/`](Firmware/) | Circuit Digest: the original firmware |

The original project's README follows.

---

# ESP-Drone

<img src="https://github.com/Circuit-Digest/ESP-Drone/blob/8e10ca8f1701dee8f7fa0e6d4f82067c9e87177b/Tittle%20Image.png" width="" alt="alt_text" title="image_tooltip">
<br>
<a href="https://circuitdigest.com/tags/ESP32">
  <img src="https://img.shields.io/static/v1?label=&labelColor=505050&message=ESP32%20Tutorials%20Circuit%20Digest&color=0076D6&style=flat-square&logo=google-chrome&logoColor=0076D6" alt="ESP32 Tutorials Circuit Digest"/>
</a>
<br>

What started as a simple DIY ESP32 drone project gradually evolved into LiteWing, a developer-friendly drone development platform.

The original ESP-Drone focused on basic stabilization and Wi-Fi control using the ESP32 and MPU6050. As the project progressed, the firmware and hardware structure were refined and expanded to support additional capabilities such as:

- Height hold

- Position hold


LiteWing builds upon the foundation of this project and extends it into a more structured development platform.

Learn more:

<table align="center" width="100%">
<tr>

<td align="center" width="50%">

<a href="https://circuitdigest.com/wiki/litewing/">
  <b>LiteWing</b>
</a>
<br><br>

<a href="https://circuitdigest.com/wiki/litewing/">
  <img src="https://raw.githubusercontent.com/Circuit-Digest/LiteWing/main/Documents/Images/litewing.gif"
       width="100%"
       alt="LiteWing GIF">
</a>

</td>

<td align="center" width="50%">

<a href="https://circuitdigest.com/wiki/litewing-drone-positioning-module/">
  <b>LiteWing Positioning Module</b>
</a>
<br><br>

<a href="https://circuitdigest.com/wiki/litewing-drone-positioning-module/">
  <img src="https://raw.githubusercontent.com/Circuit-Digest/LiteWing/main/Documents/Images/litewing-drone-positioning-module.gif"
       width="100%"
       alt="LiteWing Positioning Module GIF">
</a>

</td>

</tr>
</table>

Drones have rapidly evolved from niche hobbies to versatile tools with a wide range of applications, from photography to agriculture or even for defense and military purposes. Depending on the application, features and payload capacity their price will vary from pocket changes to a few million. Even though the basic principle behind these drones may appear simple, there is a lot of technology and computation that goes behind it for proper operations and a desired result from these drones. For example, maintaining stability while in the air requires precision sensors such as a Gyroscope and proper processing of reading taken with it. In this project we are going to make such a drone which can be easily controlled using our phones.
This DIY drone is small in size and can be built using easily available components such as ESP32 modules, MPU6050 IMU, coreless motors and plastic propellers.

For a full tutorial check out our [ESP32 Drone Article](https://circuitdigest.com/microcontroller-projects/DIY-wifi-controlled-drone).
For working video:  [How to build an ESP32 Drone](https://youtu.be/uzZjk0TQKtU).


<br>**For anyone who is trying to flash the firmware using ESP32 Flash Download Tool, here are the file offsets for each binary**
<br>**0x1000 bootloader.bin**
<br>**0x8000 partition-table.bin**
<br>**0x10000 ESPDrone.bin**
<br>
[Note: As this projects are very simple we are only providing the code, schemaitic, and a few essential images if you want to get the images or code explanations do check out the Circuit Digest website.
<br>
<br>
