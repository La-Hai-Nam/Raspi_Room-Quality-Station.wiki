## Introduction
This section / page describes, how all the components and features should or can be put together. A working example is provided [here](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/main.c) which can be compiled with the provided [Makefile](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/Makefile). Detailed guides on how to use the API of every single component / feature can be found [here](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/Implementation)

### Step 1: Includes
In order to use the provided sensor, display, buzzer and button APIs you need to include the following files:
```c
#include "sensor.h"         // Sensor API
#include "buzzer.h"         // Buzzer API
#include "OLED_1in5.h"      // Display API
#include "procfile_utils.h" // GPIO IRQ kernel module communication utils (Button API)
```

### Step 2: Initialization 
After including all the necessary files you need to initialize the sensor as described [here](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/wikis/Implementation/Sensor-Implementation) as well as the display (described [here](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/wikis/Implementation/Display-Implementation)) and the buzzer (described [here](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/wikis/Implementation/Buzzer-Implementation)). You also need to open the proc file that is connected to the kernel module (that handles the button interactions) in order to read the current operating mode. More information on this kernel module can be found [here](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/wikis/Implementation/Button-Implementation-(interrupts)). The order of doing of these initializations doesn't matter. Here is an example on how it could look like:

```c
    int fd = open_procfile();   // proc file file descriptor (a procfile_utils.h function)

    /* allocate display image memory */
    UBYTE *image;
    UWORD Imagesize = ((OLED_1in5_WIDTH%2==0)? (OLED_1in5_WIDTH/2): (OLED_1in5_WIDTH/2+1)) * OLED_1in5_HEIGHT;
    if((image = (UBYTE *)malloc(Imagesize)) == NULL) {
	printf("Failed to allocate image memory\n");
	return -1;
    }
    /* initialize display */
    oled_init(black_image);


    /* allocate device and data-storage memory (for sensor) */
    struct bme680_dev* sensor = (struct bme680_dev*)malloc(sizeof(struct bme680_dev));
    struct bme680_field_data* data = (struct bme680_field_data*)malloc(sizeof(struct bme680_field_data));

    /* initialize sensor */
    if(sensor_init(sensor) != 0) {
	printf("Error initializing sensor/n");
	return -2;
    }

    /* setup and initialize the buzzer */
    buzzer_initialize();

```

### Step 3: Main Loop
After initialization is done, you may proceed as following:
1) Get the current operating mode set by the buttons.
2) Get all current measurements from the sensor (temperature, pressure, humidity, gas-resistance).
3) Display the information on the display based on the current operating mode.
4) Trigger an alarm based on the current measurements.

</br>

Using the provided API functions, this could look something like this:
```c
    int current_mode;           // holds the current operating mode set by the buttons
    int8_t res;                 // stores status (error) codes

    /* main loop */
    while(1) {
        /* 1) get current operating mode */
	current_mode = get_procfile_mode_number(fd);    
        
        /* 2) get sensor measurements */
        res = sensor_get_all_data(sensor, data);
        if(res != 0) printf("Error reading sensor data\n");

        /* 3) display information based on operating mode */
        oled_while(black_image, current_mode, data, fd);  

        /* 4) trigger alarm based on measurements */
        set_buzzer_alarm(data);                            

        /* if we are in shutdown mode (mode 5) then we disable components, free memory 
         * and break main loop */
        if(current_mode == 5) {
            OLED_1in5_Clear();
            DEV_ModuleExit();
            sensor_disable(sensor, data);
            buzzer_off();
            buzzer_end();
            break;
        }
    }
    
    /* shutdown the system after breaking out of main loop */
    system("sudo shutdown -h now");

```

### Step 4: Inserting the kernel module
If you decide to follow this guide and use the provided kernel module to handle button interactions, you need compile and insert the kernel module before starting your application. A detailed guide on how to do that as well as information on how to interpret the output of the kernel module can be found [here](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/wikis/Implementation/Button-Implementation-(interrupts)).