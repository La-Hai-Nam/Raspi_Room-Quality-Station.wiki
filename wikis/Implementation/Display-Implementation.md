## Display Implementation

### Introduction

For our device we decided to use an OLED display to display the above mentioned sensor data. We are using the [1.5 inch 128x128 OLED display from waveshare](https://www.waveshare.com/wiki/1.5inch_OLED_Module) with an existing driver software to easen the usage of the display. The driver includes the files: [OLED_1in5.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/OLED_1in5.c) and [OLED_1in5_test.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/OLED_1in5_test.c) with their [header](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/tree/main/room-quality-station/inc) aquivalents which provides the main functions to use the display, the files [DEV_Config.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/DEV_Config.c) [GUI_BMPfile.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/GUI_BMPfile.c), [GUI_Paint.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/GUI_Paint.c) and [dev_hardware_SPI.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/dev_hardware_SPI.c) with their [header](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/tree/main/room-quality-station/inc) aquivalents, which include all specific addresses of the display as well as all paint functions (functions that display pixels on the display) and different [font\*.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/font20.c) files with their [header](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/tree/main/room-quality-station/inc) aquivalents, which defines the used font height and width.

### Usage guide

#### How to use the display

##### Step 1

To initialize the OLED 2, functions have to be called

```c
DEV_ModuleInit()
```

which sets the SPI connection and

```c
OLED_1in5_Init()
```

which sets the registers and turns on the display.

##### Step 2

Afterwards a [`black_image`](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/main.c#L34) will be defined which will be used to print out every Paint function, as it creates a blackscreen where white pixels can be drawn upon.

```c
UBYTE *black_image;
UWORD Imagesize = ((OLED_1in5_WIDTH%2==0)? (OLED_1in5_WIDTH/2): (OLED_1in5_WIDTH/2+1)) * OLED_1in5_HEIGHT;
	if((black_image = (UBYTE *)malloc(Imagesize)) == NULL) {
		printf("Failed to apply for black memory...\r\n");
		return -1;
	}

 
Paint_NewImage(black_image, OLED_1in5_WIDTH, OLED_1in5_HEIGHT, 0, BLACK);
```

##### Step 3

Use any Paint funtion as wished to draw onto the display. Example:

```c
Paint_DrawLine(0, 10, 20, 10, WHITE, DOT_PIXEL_1X1, LINE_STYLE_SOLID);
```

Draws a straight line from (x=0|y=10) to (x=20|y=10).

##### Step 4

To shut down the display call both funtions

```c
OLED_1in5_Clear();
```

and

```c
DEV_ModuleExit();