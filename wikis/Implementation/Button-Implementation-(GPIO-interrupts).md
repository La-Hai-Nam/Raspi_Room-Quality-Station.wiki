## Button implementation (Kernel module for GPIO interrupts)

### Introduction

[This kernel module](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/tree/Maximilian_Lausch_work/gpio_irq/kernel_module) provides real GPIO interrupt handling, by using the interrupt controller of the Raspberry Pi. It implements an interrupt handler for GPIO 5 (change mode button) and GPIO 6 (power on/off button). The Kernel module also handles the debouncing of the buttons. Information about the state of these buttons can be accessed via the proc file system.

### Usage Guide

In order to use the kernel module, it has to be compiled first and then needs to be inserted into the kernel. Compilation of the module can be done with the provided Makefile. After that you can insert the module with `sudo insmod gpio_irq_km.ko`.

### Interacting with the Kernel module (reading from and writing to the proc file)

The proc file used to communicate with the kernel module is named: `/proc/mydev`. In order to interact with the file you can use `open(), read(), write()` and `lseek()`. Before reading or writing to the file, `lseek()` should be used to reset the file offset back to 0.

Reading from the proc file will give the current operating mode you are in (-1 to 5). Writing to the proc file will set the operating mode to the one being written.

To make the reading and writing of the proc file more convenient, you can use the `set_procfile_mode_number()` and `get_procfile_mode_number()` functions provided [here](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/Maximilian_Lausch_work/gpio_irq/utils/procfile_utils.c).

### Proc file content interpretation
#### On/Off
Initially (after inserting the module) the operating mode will be `-1`, which indicates, that our system (Room-Quality-Station) has not been started yet. In order to start the system, the `on/off` button (GPIO 6) needs to be pressed. This will have the effect, that the operating mode will then be set to `0`. Pressing the 'on/off' button once again will switch to operating mode `5`, the shutdown mode. 
#### Display modes
The other operating modes from `1 - 4` can be loop through by pressing the `change mode` button (GPIO 5). 
#### Operating mode numbers meaning
`-1 = system is off`

</br>

`0 = system is on but idle (NOP). In our case we display a welcome message and switch to operating mode 1`

</br>

`1 = display temperature`

</br>

`2 = display humidity`

</br>

`3 = display pressure`

</br>

`4 = display air quality (gas resistence)`

</br>

`5 = shutdown the system`