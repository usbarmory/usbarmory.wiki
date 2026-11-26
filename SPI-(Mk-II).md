## Tropic Square TROPIC01

The USB armory Mk II rev. δ features [Tropic Square
TROPIC01](https://www.tropicsquare.com/tropic01) secure element attached to its SPI bus.

## Linux

It can be accessed through the USB armory [Debian base
image](https://github.com/usbarmory/usbarmory-debian-base_image) as follows:

```
sudo apt-get install cmake git gcc-13 make
git clone https://github.com/tropicsquare/libtropic.git
cd libtropic
git checkout v4.2.0
cd examples/linux/spi/identify_chip
sed -ie 's/device.gpio_cs_num = 25/device.gpio_cs_num = 26/g' main.c
mkdir build ; cd build
cmake -DCMAKE_C_COMPILER=gcc-13 -DLT_LOG_LVL=Debug -DLT_PRINT_SPI_DATA=ON -DLT_SPI_DEV_PATH=/dev/spidev0.0 -DLT_GPIO_DEV_PATH=/dev/gpiochip2 ..
make
sudo ./libtropic_identify_chip
```
