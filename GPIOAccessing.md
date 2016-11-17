# How To Access JF4418 GPIO

This guide shows how to access JF4418 GPIO via Linux command line or how to access GPIO from a C program.

## 1> GPIO Number

S5P4418 have 5 GPIO banks such as GPIOA, GPIOB, GPIOC, GPIOD and GPIOE, each bank has maximum 32 pins (0~31). In order to use GPIO under Linux user space, we need to know GPIO number of a particular pin (also called GPIO pad). Following equation shows the relation between GPIO pad and GPIO number 

```
GPIO number = 32*n + bit

Where n indicates GPIO bank number as bellow :
GPIOA : 0
GPIOB : 1
GPIOC : 2
GPIOD : 3
GPIOE : 4
``` 

For example GPIO number of LED2 (GPIOB11) can be calculated as following equation : 

GPIO number (LED2) = 32*1 + 11 = 43

## 2> GPIO Command Lines

Standard Linux kernel has inside a special interface allows to access to GPIO pins. After enabling GPIO driver in the Linux kernel, when running Linux there is an interface to allow working with GPIO which is at the following filesystem path "/sys/class/gpio/", we can check the available GPIO interface as bellow command

```
# ls /sys/class/gpio/
export       gpiochip0    gpiochip160  gpiochip64   unexport
gpio158      gpiochip128  gpiochip32   gpiochip96
```

The "export" attribute allows registering a GPIO interface, "ls /sys/class/gpio/" command shows available GPIO interface such as gpiochip0, gpiochip160, gpiochip64... if there is no GPIO interface which we want to control so we can register the new GPIO interface as below command.

```
# echo XX > /sys/class/gpio/export
Then we have the new GPIO interface under sysfs : 
/sys/class/gpio/gpioXX, where XX is the GPIO number of the GPIO pin.
```

Example, to enable GPIO LED2 (GPIOB11)

```
# echo 43 > /sys/class/gpio/export
# ls /sys/class/gpio
export       gpio43       gpiochip128  gpiochip32   gpiochip96
gpio158      gpiochip0    gpiochip160  gpiochip64   unexport
```

we will see the new GPIO interface "gpio43" is created under "/sys/class/gpio"

**To remove GPIO** 

```
echo XX > /sys/class/gpio/unexport
```

**To set GPIO pin as output**

```
# echo "out" > /sys/class/gpio/gpioXX/direction
```

**To set GPIO pin as input**

```
# echo "in" > /sys/class/gpio/gpioXX/direction
```

For example

```
# echo "out" > /sys/class/gpio/gpio43/direction
```

**To set GPIO pin**

```
# echo 1 > /sys/class/gpio/gpioXX/value
```

**To clear GPIO pin**

```
# echo 0 > /sys/class/gpio/gpioXX/value
```

For example

```
# echo 1 > /sys/class/gpio/gpio43/value
=> Set GPIO pin to high, turn off LED2

# echo 0 > /sys/class/gpio/gpio43/value
=> Set GPIO pin to low, turn on LED2
```

**To get GPIO input status**

```
cat /sys/class/gpio/gpioXX/value
```

For example setting GPIOC7 as GPIO input and get it's pin status

```
# echo 71 > /sys/class/gpio/export
# echo "in" > /sys/class/gpio/gpio71/direction
# cat /sys/class/gpio/gpio71/value
0
``` 

## 3> How User Programs Access GPIO

All these same operations can be made using a software application. Follow short lines of C code showing how the reproduce the same steps as above (remember to change XX with the GPIO number you want to use).

```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <unistd.h>
#include <fcntl.h>

int main(int argc, char *argv[])
{
  int fd;
  char buf[256];
  int gpio = XX;

  fd = open("/sys/class/gpio/export", O_WRONLY);
  sprintf(buf, "%d", gpio);
  write(fd, buf, strlen(buf));
  close(fd);

  return 0;
}

``` 

Set the direction in the GPIO folder just created :

```c

sprintf(buf, "/sys/class/gpio/gpio%d/direction", gpio);

fd = open(buf, O_WRONLY);

// Set out direction
write(fd, "out", 3); 
// Set in direction
write(fd, "in", 2); 

close(fd);

```

In case of out direction set the value of GPIO :

```c
sprintf(buf, "/sys/class/gpio/gpio%d/value", gpio);

fd = open(buf, O_WRONLY);

// Set GPIO high status
write(fd, "1", 1); 
// Set GPIO low status 
write(fd, "0", 1); 

close(fd);
```

In case of in direction get the current value of GPIO :

```c
char value;

sprintf(buf, "/sys/class/gpio/gpio%d/value", gpio);

fd = open(buf, O_RDONLY);

read(fd, &value, 1);

if(value == '0')
{ 
     // Current GPIO status low
}
else
{
     // Current GPIO status high
}

close(fd);
```

Once finished free (unexport) the GPIO :

```c
fd = open("/sys/class/gpio/unexport", O_WRONLY);

sprintf(buf, "%d", gpio);

write(fd, buf, strlen(buf));

close(fd);
``` 

## 4> LED Blinking Program Example 

Let's build a simple C program which toggles the LED2 every 200 ms. First, take a look and know how to setup [GCC Cross Compiler](https://github.com/pdtechvn/jf4418/wiki/CrossCompiler) and how to compile a simple C program.

Create a C program with named blinky.c as bellow : 

```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <unistd.h>
#include <fcntl.h>
#include <unistd.h>

int main(int argc, char *argv[])
{
  int fd;
  char buf[256]; 
  int gpio = 43;
  
  printf("JF4418 LED Blinking demo\r\n");
  printf("Press CTRL+C to exit the program\r\n");

  /* Export GPIO */
  fd = open("/sys/class/gpio/export", O_WRONLY);
  sprintf(buf, "%d", gpio); 
  write(fd, buf, strlen(buf));
  close(fd);
  
  /* Set DIR output */
  sprintf(buf, "/sys/class/gpio/gpio%d/direction", gpio);
  fd = open(buf, O_WRONLY);
  write(fd, "out", 3);
  close(fd);  

  /* Control GPIO */
  sprintf(buf, "/sys/class/gpio/gpio%d/value", gpio);
  fd = open(buf, O_WRONLY);

  while(1)
  {
    // Set GPIO high status
    write(fd, "1", 1);
    usleep(200000);
    
    // Set GPIO low status 
    write(fd, "0", 1);
    usleep(200000);
  }    

  close(fd);
  
  return 0;
}
``` 

In Linux PC, run the bellow command to build the program : 

```
# arm-cortexa9-linux-gnueabihf-gcc blinky.c -o blinky
```

Then copy the executable image with named "blinky" into JF4418 Linux (we can copy this executable file via WinSCP tool). Try the following command to rung the program : 

```
# chmod a+x blinky
# ./blinky
JF4418 LED Blinking demo
Press CTRL+C to exit the program
```

This program is runing a infinitive while loop, press CTRL+C if you want to stop it.
