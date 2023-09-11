## Button implementation (GPIO polling)

### Introduction
For our system we decided to use 2 buttons to control our system. One button will be used to switch inbetween the shown sensor data on the display and another one will be used as a start und shutdown button which will be further explained in Start and Shutdown.

### User guide

#### Step 1

A function `attach_GPIO()` will be called which creates the given GPIO pin as well as an extra thread.

```c
attach_GPIO(int gpio_button, int gpio_onoff, char* direction, char *edge) {
    GPIO_export(gpio_button);
    GPIO_edge(gpio_button, edge);
    GPIO_read(gpio_button);

    pthread_t intThread;
    if (pthread_create(&intThread, NULL, wait_interrupt, (void*) &intData)) {
        fprintf(stderr, "Error creating thread\n");
        return 1;
    }
```

#### Step 2

In the newly created thread the function `wait_interrupt()` will be called which checks if the GPIO pin value equals 1(pressed) where `BUTTON_DATA` is the same as `gpio_button`.

```c
if(GPIO_read(BUTTON_DATA) == 1){
            DEV_Delay_ms(15);
            if(GPIO_read(BUTTON_DATA) == 0){
                button_pressed();
            }
```

#### Step 3

The function `button_pressed()` will be called which increments the variable `count` until 4 and afterwards to 0 as there are 4 display states which are represented by the `count`.

`count` 1 = temperature; `count` 2 = humidity; `count` 3 ? pressure; `count` 4 = air quality.

#### Real button with kernel module interrupt

The above mentioned methode has become obsolete as a real kernel module interrupt for the buttons has been implemented. For the implementation refer to the [Button Implementation (GPIO interrupts)](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/wikis/wikis/Implementation/Button-Implementation-(interrupts)). The above mentioned implementation will also not be included in the final product([main](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/tree/main) branch) but rather in the [display_button](https://gitlab.rz.htw-berlin.de/c71_cse/2022ws_team4/-/tree/display_button) branch
