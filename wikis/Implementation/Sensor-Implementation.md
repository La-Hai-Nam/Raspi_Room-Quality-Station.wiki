## Sensor Implementation

### Introduction

In order to measure humidity, temperature, pressure and air-quality, we decided to use the four in one [BME680](https://www.bosch-sensortec.com/products/environmental-sensors/gas-sensors/bme680/) sensor from Bosch. Bosch already provides driver software for the BME680, which can be found [here](https://github.com/BoschSensortec/BME680_driver) and was used in this project. The following files are all part of the Bosch driver software: [bme680.h](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/tree/sensor/sensor/bme680h.), [bme680.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/tree/sensor/sensor/bme680.c) and [bme680_defs.h](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/tree/sensor/sensor/bme680_defs.h). All other files represent own work. Bosch also provides a small guide on how to initialize and use the sensor, which can be found [here](https://github.com/boschsensortec/BME680_driver/blob/master/README.md). The [sensor.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/sensor/sensor/sensor.c) file implements and initializes I2C communication with the sensor. It also provides an API for initializing and configuring the sensor, as well as receiving measurements from the sensor. For more information refer to the [Usage guide](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/wikis/Implementation/Sensor-Implementation#usage-guide). The [bme_test.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/sensor/sensor/bme_test.c) file showcases how to use the provided API and serves as a demonstration.

### Usage guide

#### How to use the sensor.c/h API

In order to use the API, the [sensor.h](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/sensor/sensor/sensor.h) headerfile needs to be included in your program and needs to be linked, together with the BME680 driver files after compilation.

##### Step 1:

In order to initialize the sensor, a device structure needs to be allocated, which holds all information about the sensor. And in order to store the received data, a data-field structure needs to be allocated.

```c
struct bme680_dev* sensor = (struct bme680_dev*)malloc(sizeof(struct bme680_dev));
struct bme680_field_data* data = (struct bme680_field_data*)malloc(sizeof(struct bme680_field_data));
```

##### Step 2:

Now initialize the sensor by passing the device structure into the `sensor_init()` function.

```c
int8_t rslt = sensor_init(sensor);
```

##### Step 3:

Get all the measurements (temperature, humidity, air-quality, pressure) from the sensor and store them in the data-field structure.

```c
int8_t rslt = sensor_get_all_data(sensor, data);
```

##### Step 4:

Convert the measurements.

```c
float temperature = data->temperature / 100.0f;
float pressure = data->pressure / 100.0f;
float humidity = data->humidity / 1000.0f;
int gas_resistance = data->gas_resistance;
```

##### Step 5:

If the sensor or the particular instance is no longer being used, then disable / free the sensor and the corresponding data-field structure.

```c
int8_t rslt = sensor_disable(sensor, data);
```

### The sensor.c/h API is not working ?

Since the API uses the I2C Bus to communicate with the sensor, there are a few things that can go wrong. The API uses the `<linux/i2c-dev.h>` library and implements the I2C communication in userspace, by writing to the device file.

Step 1: Verify which bus your sensor is on. For example, by using `i2cdetect -y`. The API uses Bus 1. If your device for example is on Bus 0, you have to change line 48 in [sensor.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/sensor/sensor/sensor.c) form `sensor_i2c_fd = open("/dev/i2c-1", O_RDWR);` to `sensor_i2c_fd = open("/dev/i2c-0", O_RDWR);`.

Step 2: Verify the I2C address of the device. Currently `0x77` or `BME680_I2C_ADDR_SECONDARY` is being used. If your I2C address differs, you have to change line 56 in [sensor.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/sensor/sensor/sensor.c) from `ioctl(sensor_i2c_fd, I2C_SLAVE, BME680_I2C_ADDR_SECONDARY)` to `ioctl(sensor_i2c_fd, I2C_SLAVE, YOUR_ADDRESS)`.

### A working example

A working example is provided in the [bme_test.c](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/blob/sensor/sensor/bme_test.c) file. Compile the example program, by using the provided Makefile with `make`. The example program can take command line arguments. The first parameter provides the time between each measurement in milliseconds. The second parameter provides the number of total measurements. If no arguments are provided, the default number of measurements is 5 and the default time between measurements is 1 second or 1000ms.