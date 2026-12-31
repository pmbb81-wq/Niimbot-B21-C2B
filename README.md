<h1 align="center">NIIMBOT B21-C2B</h1>

All about my and other Niimbot B21-C2B devices.

## My printer

This is my own NIIMBOT B21-C2B label printer, in black with gold details.

<table>
  <tr>
    <td align="center"><img src="images/my-b21-open-top.jpg" alt="My B21-C2B with the lid open, seen from above" width="380"><br><sub>Lid open, seen from above</sub></td>
    <td align="center"><img src="images/my-b21-open-top-2.jpg" alt="Roll compartment, print head and rubber roller of my B21-C2B" width="380"><br><sub>Roll compartment, print head and rubber roller</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/my-b21-open-angle.jpg" alt="My B21-C2B with the lid open, seen from the side" width="380"><br><sub>Lid open, seen from the side</sub></td>
    <td align="center"><img src="images/my-b21-label.jpg" alt="Product information printed on the case of my B21-C2B" width="380"><br><sub>Product information on the case</sub></td>
  </tr>
</table>

## Teardown and main board

Photos of the main board inside my printer. The board is marked **B21-6E030A**. The names below (U1, J2 and so on) are the ones printed on the board.

### Main chips

<table>
  <tr>
    <td align="center"><img src="images/board/mcu-gd32f350.jpg" alt="U1: GigaDevice GD32F350RBT6, the main processor" width="380"><br><sub>U1: GigaDevice GD32F350RBT6, the main processor</sub></td>
    <td align="center"><img src="images/board/bluetooth-rtl8761.jpg" alt="U14: Realtek 8761ATT, the Bluetooth chip" width="380"><br><sub>U14: Realtek 8761ATT, the Bluetooth chip</sub></td>
  </tr>
</table>

| Part | Marking | What it is |
|---|---|---|
| **U1** | GD32F350RBT6 | Main microcontroller: Arm Cortex-M4, 128 KB flash, 16 KB SRAM, LQFP64 package |
| **U14** | Realtek 8761ATT | Bluetooth controller, connected to the antenna drawn on the board |
| **X1** | 40.000 | 40 MHz crystal next to the Bluetooth chip |
| **U2** | XT25F02E (faint) | External SPI flash memory, 2 Mbit (256 KB) |
| **U10** | ends in 33 | Probably the 3.3 V voltage regulator |
| **D6** | SS34 | Schottky diode in the power section, next to inductor **L1** |
| **Q1, Q3** | J3Y | Small transistors, probably S8050 (NPN) |
| **U8, U13** | not readable | 8-pin chips, not identified yet |

### Connectors, button and LEDs

| Part | Label on the board | What it is |
|---|---|---|
| **J1** | G, V, D, C | Four empty holes, probably the SWD programming port (GND, supply, SWDIO, SWCLK) |
| **J2** | TX, RX, GND | Three empty holes for a serial port (UART) |
| **J6** | 2 to 12 | Connector for an orange flat flex cable |
| **J9** | 1, 2 | Small two-row connector, purpose not confirmed |
| **Power pads** | − − + + | Four soldered pins, probably the battery connection |
| **K2** | K2 | Power button |
| **D1, D2, D3** | D1, D2, D3 | Status LEDs |
| **Y1** | Y1 | Empty place for a crystal, not fitted on my board |

> Check the pins with a multimeter before connecting anything. Items marked "probably" are my best reading of the board, not confirmed.

### Board photos, from top to bottom

<table>
  <tr>
    <td align="center"><img src="images/board/board-01-corner.jpg" alt="Top corner: Bluetooth antenna, board markings, U13 and J1" width="380"><br><sub>Top corner: Bluetooth antenna, board markings, U13 and J1</sub></td>
    <td align="center"><img src="images/board/board-03-j1-j9.jpg" alt="Antenna, LEDs D1 to D3, J1 and J9" width="380"><br><sub>Antenna, LEDs D1 to D3, J1 and J9</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/board/board-05-leds.jpg" alt="LEDs, empty Y1 crystal place and Bluetooth chip" width="380"><br><sub>LEDs, empty Y1 crystal place and Bluetooth chip</sub></td>
    <td align="center"><img src="images/board/board-08-mcu-flex.jpg" alt="Bluetooth chip U14, processor U1 and flex cable" width="380"><br><sub>Bluetooth chip U14, processor U1 and flex cable</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/board/board-09-mcu-flash-uart.jpg" alt="Processor U1, flash memory U2 and serial port J2" width="380"><br><sub>Processor U1, flash memory U2 and serial port J2</sub></td>
    <td align="center"><img src="images/board/board-10-uart-button-power.jpg" alt="Serial port J2, power button K2 and power section" width="380"><br><sub>Serial port J2, power button K2 and power section</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/board/board-13-battery-pads.jpg" alt="Bottom corner: power button and power pads" width="380"><br><sub>Bottom corner: power button and power pads</sub></td>
    <td align="center"><img src="images/board/board-14-battery-j6.jpg" alt="Power pads and flex cable connector J6" width="380"><br><sub>Power pads and flex cable connector J6</sub></td>
  </tr>
</table>

<details>
<summary><b>More board photos</b> (click to open)</summary>
<br>

<table>
  <tr>
    <td align="center"><img src="images/board/board-02-top-edge.jpg" alt="Top edge: U13, J1, J9 and Q1" width="380"><br><sub>Top edge: U13, J1, J9 and Q1</sub></td>
    <td align="center"><img src="images/board/board-04-antenna.jpg" alt="Board name B21-6E030A and antenna" width="380"><br><sub>Board name B21-6E030A and antenna</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/board/board-06-bluetooth-mcu.jpg" alt="Bluetooth chip, its crystal X1 and processor" width="380"><br><sub>Bluetooth chip, its crystal X1 and processor</sub></td>
    <td align="center"><img src="images/board/board-07-bluetooth-mcu-2.jpg" alt="Bluetooth chip and processor, second photo" width="380"><br><sub>Bluetooth chip and processor, second photo</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/board/board-11-flash-uart-button.jpg" alt="Flash memory U2, serial port J2 and power button" width="380"><br><sub>Flash memory U2, serial port J2 and power button</sub></td>
    <td align="center"><img src="images/board/board-12-power-section.jpg" alt="Power section: L1, D6 and U8" width="380"><br><sub>Power section: L1, D6 and U8</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><img src="images/board/detail-01-mcu-angle.jpg" alt="Processor U1 at an angle" width="250"><br><sub>Processor U1 at an angle</sub></td>
    <td align="center"><img src="images/board/detail-02-mcu.jpg" alt="Processor U1 and parts around it" width="250"><br><sub>Processor U1 and parts around it</sub></td>
    <td align="center"><img src="images/board/detail-03-bluetooth-mcu.jpg" alt="Bluetooth chip next to the processor" width="250"><br><sub>Bluetooth chip next to the processor</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/board/detail-04-bluetooth.jpg" alt="Bluetooth chip U14" width="250"><br><sub>Bluetooth chip U14</sub></td>
    <td align="center"><img src="images/board/detail-05-u13-j1.jpg" alt="U13 and the J1 holes" width="250"><br><sub>U13 and the J1 holes</sub></td>
    <td align="center"><img src="images/board/detail-06-q1-j9.jpg" alt="Q1 and connector J9" width="250"><br><sub>Q1 and connector J9</sub></td>
  </tr>
</table>

</details>

## Another B21: a repair story from China

**Original article (Chinese, with photos): [B21 repair by 阿龙Fix on SMZDM](https://post.smzdm.com/p/a3d28m25/)**, published in December 2021.

This is not my printer. It is an older B21 with a completely different, red main board.

<p align="center"><img src="images/red-board-illustration.png" alt="Component map of the back of the red B21 board with the shorted diode D401 highlighted" width="800"><br><sub>Component map drawn for this page, not a photo. Positions are approximate, and only traces that could be seen in the photos are drawn (short stretches hidden under labels are joined by eye), so do not use it to check connections. The shorted diode D401 is marked in yellow. Click to enlarge.</sub></p>

### What happened

- The author got it cheaply on Xianyu, a Chinese second-hand marketplace, for about 24 yuan with shipping. It was sold as having a dead main board.
- It only beeped, blinked and switched off. The battery was simply too low: once charged from an external supply, the printer worked again.
- The real fault showed up on USB-C charging. The charge light stayed off, there was a burning smell and the back of the board got very hot.
- The cause was a shorted diode, **D401**, next to the USB-C port. A new one cost 2.65 yuan, and after the swap charging, the app and printing all worked.

> If a B21 seems dead and gets hot when charging, unplug it and check the diode next to the USB-C port for a short.

### Parts on the red board

Read from the photos in the article.

<p align="center"><img src="images/red-board-layout.svg" alt="Simplified drawing of the front and back of the red B21 board with the main parts labelled" width="800"></p>

| Part | Marking | What it is |
|---|---|---|
| **U101** | STM32F103RET6 | Main microcontroller: Arm Cortex-M3, 512 KB flash, 64 KB SRAM |
| **Green module** | FSC-BW226 V1.2 | Feasycom Wi-Fi and Bluetooth module with its own antenna |
| **D401** | D401 | Diode next to the USB-C port, the part that failed |
| **U501** | AT8833 (faint) | Probably the driver for the paper feed motor |
| **U701, U750** | 20329058 (both) | Two identical chips near the ANT1 and ANT2 connectors, probably RFID readers for the label roll |
| **U801, U901, U902** | not readable | Not identified yet |
| **Y101** | TXC, 8.0 | Probably the 8 MHz crystal for the main processor |
| **J101** | +3.3V, G, CLK, DIO | SWD programming connector |
| **ANT1, ANT2** | ANT1, ANT2 | Antenna connectors |
| **J801** | 30 at one end | Wide connector for a flat flex cable, probably the print head |
| **J901** | J901 | White battery connector |
| **K901** | K901 | Power button |
| **Black round part** | none | Buzzer |
| **Battery** | none | Two 18650 cells in series |

### Red board and my board compared

| | Red board (older B21) | My B21-C2B |
|---|---|---|
| **Main processor** | STM32F103RET6 | GD32F350RBT6 |
| **Processor flash** | 512 KB | 128 KB |
| **Wireless** | Separate Wi-Fi and Bluetooth module | Realtek 8761ATT Bluetooth chip on the board |
| **SWD port** | J101, labelled +3.3V, G, CLK, DIO | J1, labelled G, V, D, C (probably SWD) |

> **Do not swap firmware between these two boards.** The processors are different.
