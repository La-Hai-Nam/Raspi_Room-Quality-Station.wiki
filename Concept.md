## Concept phase

## Use-cases:

All requirements can be viewed [here](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).

### Use-case: Startup

##### Description:

The user powers on the Raspberry Pi. The Raspberry Pi then starts up our system’s software autonomously. The system then starts up our peripherals and reports the first measurement data.

##### Main scenario:

- 1.) The User supplies power to the Raspberry Pi (RP).
- 2.) The RP powers on and boots the operating system.
- 3.) The RP autonomously starts our systems software. [REQ-7](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 4.) The system starts up all peripherals and displays a message, indicating success, on the display [REQ-6](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 5.) The system goes into [Room-Quality-Report mode](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept/#use-case-room-quality-report) and starts reporting temperature data via the display [REQ-8](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 6.) The Use-case ends successfully.

##### Alternate scenario:

- 2.a) The RP fails to boot.
- 2.a.1) The Use-case ends unsuccessfully.

<br>

- 3.a) The RP fails to autonomously start up our system.
- 3.a.1) The Use-case ends unsuccessfully.

---

### Use-case: Shutdown

##### Description:

The system gets send into shutdown mode, either by software or hardware. It then properly shuts down all peripherals and sensors and finally powers off the entire Raspberry Pi.

##### Main scenario:

- 1.) The User selects the Shutdown-Mode with the responsible button (hardware)[REQ-5](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 2.) The system switches into Shutdown-Mode.
- 3.) The system properly shuts down all sensors and peripherals.
- 4.) The system displays a message, indicating shutdown and powers off [REQ-12](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 5.) The Use-case ends successfully.

##### Alternate scenario:

- 1.a) The system receives a software signal, that is responsible for switching into Shutdown Mode.
- 1.a.1) The Use-case resumes at step 2).

---

### Use-case: Room-Quality-Report

##### Pre-condition:

System startup was successful.

##### Post-condition:

After going through all the display modes, pressing the `change mode` button changes back to the first display mode as described in [REQ-11](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).

##### Description:

The user can change between different display modes that display information about a certain measurement.

##### Main scenario:

- 1.) The User selects the pressure display mode by using the responsible button [REQ-5,10](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 2.) The system changes into pressure display mode.
- 3.) The system reports pressure measurement data via the display. [REQ-4,9](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 4.) The Use-case ends successfully.

##### Alternate scenario:

- 1.a) The User selects the temperature display mode by using the responsible button.
- 1.a.1) The system changes into temperature display mode.
- 1.a.2) The system reports temperature measurement data via the display [REQ-1](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 1.a.3) The Use-case ends successfully.

<br>

- 1.b) The User selects the humidity display mode by using the responsible button.
- 1.b.1) The system changes into humidity display mode.
- 1.b.2) The system reports humidity measurement data via the display [REQ-15](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 1.b.3) The Use-case ends successfully.

<br>

- 1.c) The User selects the air-quality display mode by using the responsible button.
- 1.c.1) The system changes into air-quality display mode.
- 1.c.2) The system reports air-quality measurement data via the display [REQ-2](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 1.c.3) The Use-case ends successfully.

---

### Use-case: Threshold warning.

##### Pre-condition:

System startup was successful.

##### Description:

The system autonomously detects if the any of the sensor has exceeded or fallen below a certain threshold (given in [REQ-14](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements?page=1&state=opened&sort=created_desc)) and alarms the user via an acoustic warning using a buzzer.

##### Main scenario:

- 1.) The system detects that the temperature has exceeded the threshold [REQ-14](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 2.) The system issues an acoustic warning/alarm [REQ-3,13](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 3.) The Use-case ends successfully.

##### Alternate scenario:

- 1.a) The system detects that the pressure-level has exceeded the threshold [REQ-14](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 1.a.1) The system issues an acoustic warning/alarm [REQ-3,13](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 1.a.2) The Use-case ends successfully.

<br>

- 1.b) The system detects that the air-quality-level has exceeded the threshold [REQ-14](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 1.b.1) The system issues an acoustic warning/alarm [REQ-3,13](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 1.b.2) The Use-case ends successfully.

<br>

- 1.c) The system detects that the humidity-level has exceeded the threshold [REQ-14](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 1.c.1) The system issues an acoustic warning/alarm [REQ-3,13](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/requirements_management/requirements).
- 1.c.2) The Use-case ends successfully.

---

## Hardware concept

```mermaid
graph TB
 subgraph "Hardware concept"
  Node1[Raspberry Pi] --> Node3[I2C]
  Node1 --> Node4[SPI]
  Node1 --> Node5[GPIO]
  Node3 --> Node6[4in1 sensor]
  Node4 --> Node7[Display]
  Node5 --> Node8[Buttons]
  Node5 --> Node9[Buzzer]
end
```

- The Raspberry Pi has a connection over I²C bus to the sensor module and the display.
- The sensor module sends the measurement data to the Pi and the Pi process it to show measurement information over the display.
- The measurement data consist of the following parameters: Temperature, humidity, air pressure and air quality
- The Raspberry Pi sends GPIO signals to a buzzer when a set measure value is exceeded or fallen below. So exceeding a set value will give an alarm. A light emitting diode (LED) is TBC to be added to the GPIO same port for visual alarm signals.
- The Raspberry Pi receives GPIO signals by buttons to switch the displaying measurement information.

---

## Hardware/Software mapping

```mermaid
graph TB
  subgraph "Hardware"
  Node1[Raspberry Pi]
  end
 
  subgraph "Software"
   Node2[Raspberry Pi OS] --> Node1
   Node3[C-Code] --> Node1

end
```

- The Raspberry Pi runs with the official operating system.
- It also uses a program in C-code for the data processing between the Pi and the peripherals.

---

## Traceability table

The traceability table comparing the use-cases with the requirements.

| | Temperatur measurement sensor | Air quality measurement sensor | Alarm | Display | Buttons | Starting message | Start up | Starter interface | Pressure measurement sensor | Button interaction | Measurement order | Ending message | Alarm device | Alarm settings | Humidity measurement sensor | 
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| Use-case:Startup | | | | | | [**REQ-6**](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept#use-case-startup) | [**REQ-7**](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept#use-case-startup) | [**REQ_8**](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept#use-case-startup) | | | | | | | | |
| Use-case:Shutdown | | | | | | | | | | | | [**REQ-12**](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept#use-case-shutdown) | | | | | 
| Use-case:Room-Quality-Report | [**REQ-1**](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept#use-case-room-quality-report) | [**REQ-2**](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept#use-case-room-quality-report) | | [**REQ-4**](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept#use-case-room-quality-report) | [**REQ-5**](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept#use-case-room-quality-report) | | | | [**REQ-9**](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept#use-case-room-quality-report) | [**REQ-10**](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept#use-case-room-quality-report) | [**REQ-11**](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept#use-case-room-quality-report) | | | | [**REQ-15**](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept#use-case-room-quality-report) | | 
| Use-case:Threshold warning | | | [**REQ-3**](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept#use-case-threshold-warning) | | | | | | | | | | [**REQ-13**](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept#use-case-threshold-warning) | [**REQ-14**](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Concept#use-case-threshold-warning) | |
|Implemented|**[X](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Design#component-list)**|**[X](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Design#component-list)**|**[X](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/buzzer.c#L38)**|**[X](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Design#component-list)**|**[X](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Design#component-list)**|**[X](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/OLED_1in5_test.c#L536)**|**[X](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/startup.sh)**|**[X](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/OLED_1in5_test.c#L546)**|**[X](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Design#component-list)**|**[X](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/main.c#L59)**|**[X](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/OLED_1in5_test.c#L534)**|**[X](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/OLED_1in5_test.c#L603)**|**[X](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Design#component-list)**|**[X](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/buzzer.c#L46)**|**[X](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Design#component-list)**|
