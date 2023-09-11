# Design
## Design phase

## Changes after milestone 1 presentation

 * Name change from "Weather station" to "Room quality station"; The cause was to find a more suitable name
* Improved the tracibility table
* Measurement values: Humidity, air quality; The cause was that we have chosen a better sensor
* Measurement values removed: CO2-level; The cause was that CO2-sensors are too expensive and not needed (because of air quality is added)
* Changed the connection between the Raspberry Pi and the display from I²C to SPI; The cause was that the display needs some hardware changes to run over I²C, that changes are very impractical
* Added a buzzer to the project; The cause was that we wanted to add an alarm function in the case of a threshold exceeding
* Changes in the hardware concept based on the last four mentioned points

## Component list
- Raspberry Pi: [Raspberry Pi 3 Model B](https://www.raspberrypi.com/products/raspberry-pi-3-model-b/)
- Display: [OLED-15W-C](https://www.berrybase.de/1.5-128x128-oled-display-modul-einfarbig-weiss-spi/i2c-interface?c=2246)
- 4in1 sensor: [BME680](https://www.berrybase.de/bme680-breakout-board-4in1-sensor-fuer-temperatur-luftfeuchtigkeit-luftdruck-und-luftguete) //[BME680 Driver](https://github.com/BoschSensortec/BME680_driver)
- Buzzer: [KY-012](https://www.berrybase.de/ky-012-aktives-buzzer-modul)

---
## Operating mode diagram
![operating_mode_diagram](uploads/c11804c9c81380af3ade6de92be78f34/operating_mode_diagram.jpg)

## Operating concept

For our system the following visual operating concept has been made(not the final product)

<img src="uploads/906514037c69e2b6297c42924528e478/0.png" width="250" height="100">
<br>
<img src="uploads/85c685acf8a05da662f8c3013db2b2a5/pfeil.png" width="250" height="100">
<br>
<img src="uploads/59d23bc3565fb1c5d1a07e8069a82ab8/1.png" width="250" height="100">
<br>
<img src="uploads/85c685acf8a05da662f8c3013db2b2a5/pfeil.png" width="250" height="100">
<br>
<img src="uploads/5f18501339eab4ab8ebd34aeb3ef5385/2.png" width="250" height="100">
<br>
<img src="uploads/85c685acf8a05da662f8c3013db2b2a5/pfeil.png" width="250" height="100">
<br>
<img src="uploads/5f30dfcebf4dd9471035486ec266d74d/3.png" width="250" height="100">
<br>
<img src="uploads/85c685acf8a05da662f8c3013db2b2a5/pfeil.png" width="250" height="100">
<br>
<img src="uploads/bb211a850284193706b9addda2e61ebf/4.png" width="250" height="100">
<br>
<img src="uploads/85c685acf8a05da662f8c3013db2b2a5/pfeil.png" width="250" height="100">
<br>
<img src="uploads/9de13aab6385ab541e5ba86acef118a9/5.png" width="250" height="100">
<br>
<img src="uploads/85c685acf8a05da662f8c3013db2b2a5/pfeil.png" width="250" height="100">
<br>
<img src="uploads/7b1085fc313a4cf6a1862c64337685fc/6.png" width="250" height="100">
<br>
<img src="uploads/85c685acf8a05da662f8c3013db2b2a5/pfeil.png" width="250" height="100">
<br>
<img src="uploads/3d94d1253c62976ed63920b3685ca9f2/7.png" width="250" height="100">
<br>
<img src="uploads/85c685acf8a05da662f8c3013db2b2a5/pfeil.png" width="250" height="100">
<br>
<img src="uploads/45734c5f8cd6ce265bf2eae28cdeed63/8.png" width="250" height="100">
<br>
<img src="uploads/85c685acf8a05da662f8c3013db2b2a5/pfeil.png" width="250" height="100">
<br>
<img src="uploads/d2c5a2738f7d38fac4291ff7fd8f06e3/9.png" width="250" height="100">
<br>
<img src="uploads/85c685acf8a05da662f8c3013db2b2a5/pfeil.png" width="250" height="100">
<br>
<img src="uploads/a2cc9ea7e7e4c2d107636b84c5d48a6a/10.png" width="250" height="100">
<br>
<img src="uploads/85c685acf8a05da662f8c3013db2b2a5/pfeil.png" width="250" height="100">
<br>
<img src="uploads/2b9f2ee9b3dc8d1b082b8d1b35a98e9b/11.png" width="250" height="100">
<br>
<img src="uploads/85c685acf8a05da662f8c3013db2b2a5/pfeil.png" width="250" height="100">
<br>
<img src="uploads/fad6ff139d9490460c4ebf87d3a4bacb/12.png" width="250" height="100">

---
## Schematic
For our system the following schematic will be implemented. Click on the picture to have a better sight.

![schematic](uploads/76b55409516687cbd5ae4338ed4d8c55/schematic.png)


Whereas the OLED display will be connected as follows:

<img src="uploads/90dc693803372dd1e7d9f61c0ff4e4f3/1.5inch_oled_module.png" width="300" height="200">

| OLED display | Raspberry Pi 3 B |
| ------ | ------ |
|VCC|3V3|
|GND|GND|
|DIN|GPIO10/MOSI|
|SCL|GPIO11/SCLK|
|CS|GPIO8/CE0|
|DC|GPIO25|
|RST|GPIO27|

It is connected to the Pi over SPI and also to the source with VCC and GND. 
The DC pin is the data command pin. Depending on its incoming signal, 0/1, it allowes writing commands or data. 
RST stands for reset and CS for chip select. 
The CS pin enables the chip only when CS gets a low signal. 
SCL is the clock pin. 
The DIN pin stands for data input and is connected to the MOSI pin of the PI. MOSI stands for Master output slave input. We do not need a MISO pin what is the opposite of MOSI because the screen only gets signals by the Pi.

The BME680 sensor as follows:

<img src="uploads/6e3f0bb48866f8e4127f3a2847c5c0eb/bosch_bm680_pic.png" width="220" height="300">

| BME680 | Raspberry Pi 3 B |
| ------ | ------ |
|VCC|3V3|
|GND|GND|
|SCL|GPIO2/SDA|
|SDA|GPIO3/SCL|
|SDO|floating|
|CS|floating|

It is connected to source via VCC and GND and it is connected to the Pi via I²C. Because of that we have just two connections besides the source connections what includes the clock pin (SCL) and the data pin (SDA).

The buttons as follows:

![grafik](uploads/3e45db7b30235b850512c334c067aac3/grafik.png)

| START/END button| SENSORDATA button| Raspberry Pi 3 B |
| ------ | ------ | ------ |
|PIN 1||GPIO6|
||PIN 1|GPIO5|
|PIN 2|PIN 2|floating|
|PIN 3|PIN 3|GND|
|PIN 4|PIN 4|3V3|

SW1 and SW2 are our buttons, marked with their functions. We included a pull up connection for each button to get a clear signal but also to avoid a possible shortcut with VCC and the Pi pins.

And lastly the buzzer as follows:

![grafik](uploads/49b2912a29126054372bb4658c95ccf0/grafik.png)

| active buzzer | Raspberry Pi 3 B |
| ------ | ------ |
|PIN S|GPIO16|
|PIN -|GND|

The buzzer named KY-012 just needs a connection to a gpio pin of the Pi (We have choosen the pin GPIO16) to its + pin and the connection to GND to its S pin. If it gets an high signal by the Pi it will makes sounds.


## Visual Schematic

For the Raspberry Pi 3B pinout refer to the [pinout website](https://pinout.xyz/#).

![RASPI_AIRQUALITY_Steckplatine](uploads/ecb8ecda8a9436aade320ffd555e5ea1/RASPI_AIRQUALITY_Steckplatine.png)
---
## Interface

### Display

<img src="uploads/90dc693803372dd1e7d9f61c0ff4e4f3/1.5inch_oled_module.png" width="300" height="200">

To connect the OLED display to the Raspberry Pi 3 B, SPI will be used. It is possible to use I2C which was our first choice but to enable I2C, a 0 Ohm resistor has to be resoldered to connect the BS pin to VCC as its soldered to GND at factory, which enables SPI. We do not want to solder any component as of now.

### Pin Configuration

The OLED Display has 7 pins:

| Pin | Description |
| ------ | ------ |
|    VCC    |    Power Input    |
|    GND    |    Ground    | 
|    DIN    |    Data Input / Mosi    |
|    CLK|    Clock input / SCLK    | 
|    CS    |    Chip select    |
|    DC    |    Data/command signal detection    | 
|    RST    |    Reset    |

Excerpt from [OLED wiki SPI protocol](https://www.waveshare.com/wiki/1.5inch_OLED_Module) :

- CS is the slave chip select, and the chip will be enabled only when CS is low.
- DC is the data/command control pin of the chip, write command when DC = 0, write data when DC = 1
- DIN is the transmitted data, that is, a 16-bit grayscale image;
- CLK is the SPI communication clock.


For the detailed pin connection to the Raspberry Pi 3 B refer to the [Schematic](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Design#schematic).

---

### BME680 Sensor

<img src="uploads/6e3f0bb48866f8e4127f3a2847c5c0eb/bosch_bm680_pic.png" width="220" height="300">
<br>
In order to communicate with the BME680 sensor, the I2C interface is used. SPI communication with the sensor is currently not supported/implemented, but might be in the future.

### Pin Configuration
The BME680 sensor has 6 pins:
| Pin | Description |
| ------ | ------ |
|    VCC    |    3.3V Power Input    |
|    GND    |    Ground    | 
|    SCL    |    (I2C) Serial Clock    |
|    SDA|    (I2C) Serial Data    | 
|    SDO    |    (SPI) Serial Data Out    |
|    CS    |    (SPI) Chip Select    | 

For the detailed pin connection to the Raspberry Pi 3 B refer to the [Schematic](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Design#schematic).

---

### Buttons

We use GPIO Pins to read the state of our buttons. As 2 buttons are deployed, 2 GPIO pins are used: GPIO 5 and GPIO 6.

For the detailed pin connection to the Raspberry Pi 3 B refer to the [Schematic](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Design#schematic).

---

### Buzzer

The buzzer will be connected to GPIO16.

For the detailed pin connection to the Raspberry Pi 3 B refer to the [Schematic](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Design#schematic).

---