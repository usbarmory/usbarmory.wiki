Raw URL: https://github.com/usbarmory/usbarmory/wiki/Datasheet-(Mk-II).md

```
USB ARMORY                                                            DATASHEET
MK II                                                                  JUN 2025
═══════════════════════════════════════════════════════════════════════════════

The USB armory is a compact USB or PoE powered Single Board Computer focused,
but not limited to, security applications thanks to its capabilities and unique
form factor.

The features of the USB armory System-on-a-Chip (SoC), security elements, and
available software empower developers and users with a fully customizable
trusted device for innovative applications.

The transparency of the open and minimal USB armory design facilitates
auditability and limits the opportunity and scope of supply chain attacks.

DOCUMENTATION
───────────────────────────────────────────────────────────────────────────────
                    ┌─────────────────────────────────────┐
                    │ github.com/usbarmory/usbarmory/wiki │
USE CASES           └─────────────────────────────────────┘
───────────────────────────────────────────────────────────────────────────────

• Hardware Security Module (HSM)                            Encrypted Storage •
• Enhanced Smart Cards                              Electronic Vaults/Wallets •
• Key Escrow                                                  Private Compute •
• Authentication/Provisioning/Licensing tokens                   USB Firewall •

RUNTIMES
───────────────────────────────────────────────────────────────────────────────

• Standard Linux kernel and distributions      TamaGo bare metal Go framework •

USB MODEL                                                        65 x 19 x 6 mm
───────────────────────────────────────────────────────────────────────────────

┌───┐                   ┌─ NXP i.MX6ULL 900 MHz          512 MB ─┐        ┌───┐
│CPU├─ ARM® Cortex™-A7 ─┘─ NXP i.MX6ULZ 900 MHz                  └─ DDR3 ─┤RAM│
└───┘                   └─ NXP i.MX6UL  528 MHz            1 GB ─┘        └───┘


┌───┐ ┌─ BLE 5.0 • u-blox ANNA-B112 Bluetooth LE            16 GB eMMC ─┐ ┌───┐
│I/O├─┤                                                                 ├─┤SSD│
└───┘ │                   ┌─ UFP plug →──────────┐ ┌───┐       microSD ─┘ └───┘
      ├─ USB 2.0 • USB-C ─┤                      ├⌁┤PWR│
      │                   └┬ DRP receptacle ←→─┬─┘ └───┘
      ├─  I²C/SPI  ←→─┬────┘                   └────┐       Blue ─┐       ┌───┐
      ├─ UART/GPIO ←→─┤    ┌────┐ ┌────────────┐   ┌┴─┐           ├─ PCB ─┤LED│
      └─  CAN (UL) ←→─┘    │JTAG│ │←eMMC ● µSD→│   │DA│    White ─┘       └───┘
                           └────┘ └────────────┘   └──┘
                            pads   boot selector
LAN MODEL                                                       80 x 19 x 17 mm
───────────────────────────────────────────────────────────────────────────────

┌───┐                   ┌─ NXP i.MX6ULL 900 MHz          512 MB ─┐        ┌───┐
│CPU├─ ARM® Cortex™-A7 ─┘                                        └─ DDR3 ─┤RAM│
└───┘                   └─ NXP i.MX6UL  528 MHz            1 GB ─┘        └───┘


┌───┐ ┌─ LAN 10/100-Mbps • IEEE 802.3af PoE ←────┐ ┌───┐                  ┌───┐
│I/O├─┤                                          ├⌁┤PWR│      16 GB eMMC ─┤SSD│
└───┘ └─ USB 2.0 • USB-C • DRP plug →────────────┘ └───┘                  └───┘

                           ┌────┐ ┌────────────┐         Blue ─┐
                           │JTAG│ │←eMMC ● USB→│        White ─┴── PCB ─┐ ┌───┐
                           └────┘ └────────────┘        Green ─┐        ├─┤LED│
                            pads   boot selector       Yellow ─┴─ RJ45 ─┘ └───┘
SECURITY FEATURES
───────────────────────────────────────────────────────────────────────────────

         ┌───────┬─────────────────────────────────────┬─────────────┐
         │ Name  │ Use                                 │ Variants    │░░
         ├───────┼─────────────────────────────────────┼─────────────┤░░
         │ HABv4 │ Secure Boot                         │ all         │░░
         ├───────┼─────────────────────────────────────┼─────────────┤░░
         │ RNGB  │ TRNG                                │ ULL,ULZ     │░░
         ├───────┼─────────────────────────────────────┼─────────────┤░░
         │ DCP   │ Cryptographic accelerator           │ ULL,ULZ     │░░
         ├───────┼─────────────────────────────────────┼─────────────┤░░
         │ CAAM  │ Cryptographic accelerator, TRNG     │ UL          │░░
         ├───────┼─────────────────────────────────────┼─────────────┤░░
         │ SNVS  │ Secure Non-Volatile Storage         │ all         │░░
         ├───────┼─────────────────────────────────────┼─────────────┤░░
         │ BEE   │ On-the-fly external RAM encryption  │ UL          │░░
         ├───────┼─────────────────────────────────────┼─────────────┤░░
         │ TZ    │ ARM® TrustZone®                     │ all         │░░
         ├───────┼─────────────────────────────────────┼─────────────┤░░
         │ ATECC │ External cryptographic co-processor │ custom/bulk │░░
         ├───────┼─────────────────────────────────────┼─────────────┤░░
         │ SE050 │ External cryptographic co-processor │ all         │░░
         ├───────┼─────────────────────────────────────┼─────────────┤░░
         │ RPMB  │ Protected flash memory region       │ all         │░░
         └───────┴─────────────────────────────────────┴─────────────┘░░
          ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░

PART NUMBERS
───────────────────────────────────────────────────────────────────────────────

                                           ┌───┬─────────────────┐
             ┌── (DA|ENC)                  │DA │ Debug Accessory │
             │                             │ENC│ Enclosure (USB) │
     UA-MKII─┼── (UL|ULL|ULZ) ─ (512M|1G)  │UL │ IMX6UL  528 MHz │
             │                             │ULL│ IMX6ULL 900 MHz │
             └ LAN ─ (UL|ULL) ─ (512M|1G)  │ULZ│ IMX6ULZ 900 MHz │
                                           │LAN│    LAN model    │
                                           └─────────────────────┘

             ┌───────────────────────────┐ ┌─────────────────────┐
   Contact → │ usbarmory@inversepath.com │ │ UA-MKII-LAN-UL-512M │ ← Ref P/N
             └───────────────────────────┘ └─────────────────────┘

COMPLIANCE INFORMATION
───────────────────────────────────────────────────────────────────────────────

      ┌───────────────────────┬────────────────────────────────────────┐
      │ Certifications        │ CE, CAN ICES-3, FCC, UKCA              │░░
      ├───────────────────────┼────────────────────────────────────────┤░░
      │ Hardware Licenses     │ CERN Open Hardware License             │░░
      ├───────────────────────┼────────────────────────────────────────┤░░
      │ Software Licenses     │ BSD-Style                              │░░
      ├───────────────────────┼────────────────────────────────────────┤░░
      │ AC inputs             │ USB-C plug       • IN  5 Vdc 3 A       │░░
      │                       │ USB-C receptacle • I/O 5 Vdc 1.5 A MAX │░░
      ├───────────────────────┼────────────────────────────────────────┤░░
      │ DC inputs             │ IEEE 802.3af PoE • IN 52 Vdc 1.5 W     │░░
      ├───────────────────────┼────────────────────────────────────────┤░░
      │ Operating Temperature │ -20°C to +70°C                         │░░
      ├───────────────────────┼────────────────────────────────────────┤░░
      │ Operating Humidity    │ 25% to 75% HR                          │░░
      └───────────────────────┴────────────────────────────────────────┘░░
       ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░

```
