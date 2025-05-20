The USB armory Mk II exposes a USB Type-C receptacle, which allows through the
so called USB-C 'debug accessory mode' to route analog/debug signals over its
connector, the USB armory Mk II design leverages on this to break out UART,
SPI, I²C, CAN (pre-transceiver), GPIOs connections to/from its application
processor.

## USB armory Mk II debug I/Os

Once the receptacle Type-C controller FUSB303 (U9) detects the presence of a
debug accessory the FSA1308 (U10) switch detaches the USB signals from the
type-C receptacle (J3) and connects the signals as summarized in the following
table.

|  USB-C pin   | MUX mode ALT0 | MUX mode ALT8 | MUX mode ALT2 | MUX mode ALT5 |
|:-------------|---------------|---------------|---------------|---------------|
| SSTXp1 (A2)  | UART2_TX      | ECSPI3_SSO¹   | I2C4_SCL¹     | GPIO1_IO20    |
| SSTXn1 (A3)  | UART2_RX      | ECSPI3_SCLK¹  | I2C4_SDA¹     | GPIO1_IO21    |
| SSRXp1 (B11) | UART2_RTS_B   | ECSPI3_MISO¹  | FLEXCAN2_RX¹  | GPIO1_IO23    |
| SSRXn1 (B10) | UART2_CTS_B   | ECSPI3_MOSI¹  | FLEXCAN2_TX¹  | GPIO1_IO22    |
| SSRXp2 (A11) | UART4_TX      | ECSPI2_SCLK   | I2C1_SCL      | GPIO1_IO28    |
| SSTXn2 (B3)  | UART4_RX      | ECSPI2_SSO    | I2C1_SDA      | GPIO1_IO29    |
| SSRXn2 (A10) | UART5_TX~     | ECSPI2_MOSI   | I2C2_SCL      | GPIO1_IO30    |
| SSTXp2 (B2)  | UART5_RX~     | ECSPI2_MISO   | I2C2_SDA      | GPIO1_IO31    |

¹ Only on USB armory Mk II boards mounting i.MX6UL SoC, not available on
  versions mounting the i.MX6ULZ.

## Entering debug accessory mode

To enter the debug accessory mode the CC1 and CC2 lines need to be pulled-up
via 56 kOhm resistors as described in the [USB Type-C Cable and Connector
Specification](https://www.usb.org/sites/default/files/USB%20Type-C%20Spec%20R2.0%20-%20August%202019.pdf).

## Serial console

The serial console (UART2) can be accessed using a USB-C plug breakout board
and a USB to 3.3 TTL serial cable with the following configuration.

|  PIN   | Config          |
|:-------|-----------------|
| A4, A5 | 56 kOhm         |
| B4, B5 | 56 kOhm         |
| A2, A3 | 3.3V UART TX/RX |
| A4     | 5V              |
| A1     | GND             |

![Debug accessory mode](images/armory-mark-two-debug-accessory-mode.png)

## Debug accessory board

The [USB armory Mk II debug accessory](https://github.com/usbarmory/usbarmory/tree/master/hardware/mark-two-debug-accessory)
board provides easy access to debug I/Os as well as probe-less GPIO and UART (e.g. serial console) access.

![Mk II debug accessory](https://github.com/usbarmory/usbarmory/wiki/images/armory-mark-two-debug-accessory.png)