## Start and Shutdown v1 (obsolete)

### Introduction

To provide a powersaving option we implemented a power button. With the power button it´s possible to pseudo shutdown and pseudo start our device.

### User guide

#### Step 1

As the device is plugged-in, a bash script "startup.sh" will be executed by the usage of crontab.

```c
CRONTAB

@reboot /home/teamd/Documents/./startup.sh
```

#### Step 2

The bash script runs an infinite loop until the GPIO6 will be pressed and when it has been pressed the ./main file, which runs the software for our system, starts.

```c
BASH SCRIPT

#!/bin/bash
PATH=/home/teamd/.vscode-server/bin/e8a3071ea4344d9d48ef8a4df2c097372b0c5161/bin/remote-cli:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/games:/usr/games
echo 6 > /sys/class/gpio/export
echo in > /sys/class/gpio/gpio6/direction
while :
do
	value=$(cat /sys/class/gpio/gpio6/value)
	if [ $value -eq 1 ]
	then 
		break
	fi
done
/home/teamd/Documents/airquality/./main
exit 0
```

#### Step 3

Inside of the software another interrupt pin, `BUTTON_ONOFF`, will be set on the same GPIO6 which reboots the system so that it will start at step 1 again. For more information on how to set an interrupt pin refer to Button.

```c
        if(GPIO_read(BUTTON_ONOFF) == 1){
            DEV_Delay_ms(15);
            if(GPIO_read(BUTTON_ONOFF) == 0){
                onoff_button_pressed();
            }
        } 
```

Whereas `onof_button_pressed()` changes the `count` to 5 where the following will be run:

```c
system("sudo shutdown -r now");
```

#### Why pseudo start and shutdown?

As the GPIO pin 3 and any ground pin is needed to create a start button we decided not to use those pins. Reason is that we use GPIO pin 3 for our I2C bus which we dont want to disturb by pulling it down when we press the button. So we created a pseudo startup and shutdown script which never fully shutdowns and starts the system but reboots the system and runs a less consuming loop than our system software to start the system software on demand.

---

## [Start and Shutdown v2](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/main/room-quality-station/startup.sh)

For the second version of our start and shutdown we decided to use the Kernel Module for GPIO interrupts. After careful considering the opinion of our developers as well as professors we are using a real shutdown option as well as a different start option as we are using the kernel module instead:
```c
BASH SCRIPT

#!/bin/bash
PATH=/home/teamd/.vscode-server/bin/e8a3071ea4344d9d48ef8a4df2c097372b0c5161/bin/remote-cli:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/games:/usr/games
sudo insmod /home/teamd/Documents/gpio_irq/gpio_irq_km.ko
sudo /home/teamd/Documents/airquality/main

```
```c
system("sudo shutdown -r now");
```

We are using the v2 to prevent permanent damage to the used SD card which holds the Raspberry Pi OS for our system as the system would have never shut down in v1.