### Introduction
As the electronic part for giving out an alarm signal when a maximum threshold is exceeded or a minimum threshold is fallen below we have chose the active buzzer [KY-012](https://www.berrybase.de/ky-012-aktives-buzzer-modul). When a GPIO outputs a 3V3 signal to the + pin of the buzzer, the buzzer sounds an alarm. As an active buzzer it does not need a PWM input signal.

### User guide
The following functions are refered to the header file [buzzer.h](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/inc/buzzer.h) and the file [buzzer.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/buzzer.c) of the [code directory of the main branch](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/tree/main/room-quality-station). The header file can be found in the inc folder. The c file can be found in the src folder.

#### Step 1
When the system makes the boot-up sequence the buzzer should be initialized.
`buzzer_initialize()` will activate the pin the buzzer is connected to and defines the pin as an output.

The following code of buzzer.c will show the commands from [gpio_sysf.h](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/inc/gpio_sysf.h) to realize it.
"buzzer_pin" is an integer variable and is set to the pin the buzzer is connected to.
```c
void buzzer_initialize(){
    gpio_export(buzzer_pin);
    //GPIO_direction(buzzer_pin, "out");
	system("sudo echo \"out\" > /sys/class/gpio/gpio12/direction");
}

```

#### Step 2
We can use the main buzzer functions now...

#### Step 3
When the system shuts down the pin what is connected to the buzzer should be exported with the `function buzzer_end()`


The following code of buzzer.c will show the command from interrupt.c to realize it.
```c
void buzzer_end(){
    GPIO_unexport(buzzer_pin);
}
```

## Function description

## Buzzer functions
The buzzer functions are implemented with the file [buzzer.h](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/inc/buzzer.h) and the file [buzzer.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/buzzer.c). The following function description is refering to these files.

### Declarations of [buzzer.h](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/inc/buzzer.h)
This is a listing of the buzzer functions declarated in [buzzer.h](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/inc/buzzer.h) with a short description.

[buzzer.h](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/inc/buzzer.h):
```c
void buzzer_initialize();
void buzzer_end();
void buzzer_on();
void buzzer_off();
void buzzer_toggle();
void set_buzzer_alarm(struct bme680_field_data* data);  

```

`void buzzer_initialize()` exports the pin what is connected to the buzzer and will determine the direction of it. It also sets the pin as an output.

`void buzzer_end()` unexports the mentioned GPIO pin and set it free for other pin functions to its initial state.

`void buzzer_on()` writes an 1 value or true signal to the GPIO output pin what is connected to the buzzer.

`void buzzer_off()` writes a 0 value or false signal to the GPIO output pin what is connected to the buzzer.

`void buzzer_toggle()` writes the opposite signal from the current signal to the GPIO output pin what is connected to the buzzer.

`void set_buzzer_alarm(struct bme680_field_data* data)` uses `void buzzer_on()` and `void buzzer_off()` to write an 1 or 0 signal to the GPIO output pin what is connected to the buzzer. It writes the 1 signal when a threshold maximum value is exceeded or a threshold minimum value is fallen below. For the threshold check it reads the current measuring data over the struct pointer type bme680_field_data* variable "data". It can point to all the measurement data what is needed to fullfill the check.

### Definitions of [buzzer.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/src/buzzer.c)
The function definitions of [buzzer.h](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/inc/buzzer.h) will be explained here.
For all GPIO_...() functions this description refers to [gpio_sysf.h](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/inc/gpio_sysf.h)

```c
void buzzer_initialize(){
    GPIO_export(buzzer_pin);
    //GPIO_direction(buzzer_pin, "out");
	system("sudo echo \"out\" > /sys/class/gpio/gpio12/direction");
}
```
In this function definition we use the `GPIO_export()` function to access the GPIO pin with the value of `buzzer_pin ` what is an integer variable here. The value of this variable correspond with the pin number of the Raspberry Pi of the GPIO pin what is connected to the buzzer.
After that it determines the mode of the pin for an output or input. Because of the pin is connected with the buzzer, it determines the pin as an output here.
GPIO_direction() has some errors, so we uncommented it and wrote it directly as a system call in the next line.

```c
void buzzer_end(){
    GPIO_unexport(buzzer_pin);
}
```
This function only uses the `GPIO_unexport()` function to release the corresponding pin back to its initial state. It can be used for other functions then.

```c
void buzzer_on(){
    GPIO_value(buzzer_pin, 1);
}
```
This function only uses the GPIO_value() function to write an 1 signal to the corresponding pin.

```c
void buzzer_off(){
    GPIO_value(buzzer_pin, 0);
}
```
This function only uses the `GPIO_value()` function to write a 0 signal to the corresponding pin.

```c
void buzzer_toggle(){
    if(GPIO_read(buzzer_pin) == 0){
        GPIO_value(buzzer_pin, 1);
    }else{
        GPIO_value(buzzer_pin, 0);
    }
}
```
This function uses the `GPIO_value()` function to write a signal what is the opposite of the current signal to the corresponding pin.

```c
void set_buzzer_alarm(struct bme680_field_data* data){
	
	//printf("temp: %.3f\n airq: %.4f\n hum: %.3f\n", data->temperature/ 100.0f, data->gas_resistance/ 1.0f, data->humidity/ 1000.0f);	

    if( (data->temperature/ 100.0f)>thmax_temp ||  (data->gas_resistance/ 1.0f)>thmax_air_quality || (data->humidity/ 1000.0f)>thmax_humidity ){
        buzzer_on();
    }else if( (data->temperature/ 100.0f)<thmin_temp ||  (data->gas_resistance/ 1.0f)<thmin_air_quality || (data->humidity/ 1000.0f)<thmin_humidity ){
        buzzer_on();
    }else{
        buzzer_off();
    }
}

```
This function uses the `buzzer_on()` function to write an 1 signal to the corresponding pin when a threshold maximum value (thmax...) is exceeded or a threshold minimum value (thmin...) is fallen below. Otherwise it writes a 0 signal to the corresponding pin.

To check, if one of the threshold cases is happening it uses the struct pointer type variable `data` mentioned in the declaration description before.