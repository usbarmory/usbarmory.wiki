The USB armory is an open source hardware design, implementing a compact secure
computer.

![Mk II LAN](images/armory-mark-two-lan-poe.png)

## Purchasing

See [Ordering information](https://github.com/usbarmory/usbarmory/wiki/Ordering-information)
for USB armory Mk II variants, accessories and purchase options.

The LAN model is available for custom/bulk orders which can be placed directly by contacting
usbarmory@inversepath.com.

## System-on-Chip

The USB armory Mk II LAN default System-on-Chip (SoC) is the NXP i.MX6ULL, P/N MCIMX6Y2DVM09AB (900 MHz).

An SoC variant using the pin-to-pin compatible i.MX6UL, P/N MCIMX6G3DVM05AB (528
MHz) is available, for custom orders, to provide additional security features such as OTF DRAM
encryption ([features comparison](https://github.com/usbarmory/usbarmory/wiki/Hardware-security-features-(Mk-II))),
with the trade-off of a slower clock rate.

## Security features

See a detailed description [here](https://github.com/usbarmory/usbarmory/wiki/Hardware-security-features-(Mk-II)).

## Power supply

The USB armory Mk II LAN model can be powered either from Power over Ethernet
(PoE) or USB.

> [!WARNING]
> The [boot mode](https://github.com/usbarmory/usbarmory/wiki/Boot-Modes-(Mk-II))
> affects power supply and USB port roles.

**PoE can only be used when the unit is set in eMMC boot mode**, in this
configuration the USB port acts as a downstream facing port (DFP in host mode)
and therefore **only isolated USB peripherals can be attached**.

USB power can be supplied in both modes, **when powering through USB PoE must not be used**.

## Communication interfaces

### PoE Ethernet

The USB armory Mk II LAN model features a physical 10/100 Mbit/s Ethernet port,
the LAN port supports Power over Ethernet (PoE), compliant to IEEE 802.3af, to
power up the board.

> [!WARNING]
> PoE can only be used in eMMC boot mode.

### USB

The USB armory Mk II LAN features a single Type-C USB receptacle set to:

* downstream facing port (DFP in host mode) in eMMC boot mode, power supply through PoE or USB Type-C to Type-A adapter
* upstream facing port (UFP in device mode) in USB SDP mode, power supply through USB only

> [!WARNING]
>
> When powering eMMC boot mode using USB a Type-C to Type-A adapter must be
> used, this is required as the board design does not allow USB Power Delivery
> establishment in this configuration. Also in this case PoE must not be used.
>
> When using PoE only isolated USB peripherals can be attached to the Type-C
> USB recaptacle port.

## Storage media

The USB armory Mk II LAN includes a 16 GB eMMC flash memory on the board. A
slide switch allows selection of the boot mode (USB vs eMMC).

## Software

* A wide variety of Linux distributions is
[available](https://github.com/usbarmory/usbarmory/wiki/Available-images),
the main one supported by maintainers is a
[Debian image](https://github.com/usbarmory/usbarmory-debian-base_image).

* The [TamaGo](https://github.com/usbarmory/tamago) bare metal Go compiler
includes [imx6 drivers](https://github.com/usbarmory/tamago/tree/master/soc/nxp/imx6ul)
and [Mk II board support](https://github.com/usbarmory/tamago/tree/master/board/usbarmory).

* A Linux kernel driver for the DCP (i.MX6ULL), which takes advantage of the
OTPMK released by the SNVS, is available at
[https://github.com/usbarmory/mxs-dcp](https://github.com/usbarmory/mxs-dcp),
the TamaGo driver also supports the OTPMK for
[key derivation](https://github.com/usbarmory/tamago/blob/master/soc/nxp/dcp/key.go).

* A Linux kernel driver for the CAAM (i.MX6UL), which takes advantage of the
OTPMK released by the SNVS, is available at
[https://github.com/usbarmory/caam-keyblob](https://github.com/usbarmory/caam-keyblob),
the TamaGo driver also supports the OTPMK for
[key derivation](https://github.com/usbarmory/tamago/blob/master/soc/nxp/caam/key.go).

* The [INTERLOCK](https://github.com/usbarmory/interlock) file encryption
front-end supports both CAAM and DCP through such drivers.

* The [crucible](https://github.com/usbarmory/crucible/tree/master/cmd/crucible)
utility provides user space support for reading, and writing, One-Time-Programmable (OTP) fuses.

* The [habtool](https://github.com/usbarmory/crucible/tree/master/cmd/habtool)
utility provides support for Secure Boot provisioning and executable signing.

* The [armoryctl](https://github.com/usbarmory/armoryctl) tool provides user
space support for communicating with the Mk II internal peripherals.

* The [TamaGo](https://github.com/usbarmory/tamago) framework has been used to create
the following USB armory Mk II applications:
  * [GoKey](https://github.com/usbarmory/GoKey) - OpenPGP/U2F/age smartcard
  * [GoTEE](https://github.com/usbarmory/GoTEE) - Trusted Execution Environment w/ TrustZone
  * [ArmoredWitness](https://github.com/transparency-dev/armored-witness) - cross-ecosystem witness network
  * [armory-drive](https://github.com/usbarmory/armory-drive) - USB encrypted drive
  * [armory-ums](https://github.com/usbarmory/armory-ums) - USB Mass Storage firmware
  * [armory-boot](https://github.com/usbarmory/armory-boot) - secure primary boot loader
  * [tamago-example](https://github.com/usbarmory/tamago-example) - TamaGo example application
