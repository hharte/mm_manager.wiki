_Note: `mm_manager` requires carrier detect functionality in the serial modem, so please make sure you are using a serial cable with all modem control signals wired._

# Supported Modems
## [Lenovo 56K USB Modem](https://support.lenovo.com/us/en/solutions/pd003647)
This is the default modem supported by `mm_manager` if no init string is provided on the command line.

Model Name: RD02-D400

Modem Init String `ATE=1 S0=1 S7=3 &D2 +MS=B212`

Reference Manual: [AT Commands for CX930xx Modem Reference Manual ](https://sourceforge.net/p/ncid/wiki/Useful-Info/attachment/XM3000S-A00-103.pdf)

## [MultiTech MT5600BA-V90](https://www.multitech.com/models/90560000)

Version: V2.300B-V90_2M_DLS
RCV56DPF-PLL L8571A Rev 36.00/36.00

Manual: [multi_modem_ii_mt5600bl.pdf](https://www.manualslib.com/download/108534/Multitech-Multi-Modem-Ii-Mt5600bl.html)

Init string: `ATE=1 S0=1 S7=3 &D2 B1 +MS=69,0,1200,1200`

## [Protel UPMS1200 v3.7](https://gov.fccid.io/F2LUPMS1200)
Init string `ATE1 S0=1 S7=3 &D2 B1 M0`

_Note: This is a 1200-baud modem, use the `-b 1200` command line option with mm_manager._

## StarTech [USB56KEMH2](https://www.startech.com/en-us/networking-io/usb56kemh2)

Same as [Lenovo 56K USB Modem](#lenovo-56k-usb-modem)

## Unbranded Conexant-based USB Modem

Chipset: CX93001-EIS_V0.2013-V92

From [Amazon](https://www.amazon.com/gp/product/B077YBTC2J)

Same as [Lenovo 56K USB Modem](#lenovo-56k-usb-modem)

## [US Robotics 5637](https://www.usr.com/en-support/product/?prod=5637) 56K USB Modem

Modem Init String `ATE=1 S0=1 S7=3 &D2 +MS=Bell212A`

Reference Manual: [5637 56K USB Modem: User Guide](https://support.usr.com/support/5637/5637-ug/)

Version: U.S. Robotics 56K FAX USB V1.2.19

Additional Reference: [U.S. Robotics USB 56K Faxmodem (Model: 5637)](https://projects.osmocom.org/projects/retro-bbs/wiki/US_Robotics_USB_56K_Faxmodem)

## [US Robotics 5686E](https://www.usr.com/en-support/product/?prod=5686e) and [5686G](https://www.usr.com/en-support/product/?prod=5686g)
Modem Init String `ATE=1 S0=1 &D2 &N2 &C1`

DIP Switches:
|1|2|3|4|5|6|7|8
|-|-|-|-|-|-|-|-|
|Up|Up|Down|Up|Down|Up|Up|Down

Power Supply: 9VAC 1000mA

Rederence Manual: [56K Serial Controller Faxmodem: User Guide](https://support.usr.com/support/5686g/5686g-ug/tech-ref.html#f0)

## [US Robotics 3453C](https://www.usr.com/en-support/product/?prod=3453c)
Note: The firmware must be updated to [v2.3.33](https://www.usr.com/en-support/product/?prod=3453c) following the [upgrade instructions](https://support.usr.com/support/3453c/3453c-ug/upgrade.html) to resolve an issue that CONNECT messages are not returned properly ([Release Notes](https://support.usr.com/support/3453c/3453c-files/USR3453C_v2.3.33-ReleaseNotes.txt)).
Modem Init String `ATE=1 S0=1 &D2 &N2 &C1`

DIP Switches:
|1|2|3|4|5|6|7|8|9|10|
|-|-|-|-|-|-|-|-|-|-|
|Off|Off|On|Off|On|Off|Off|On|On|Off

Power Supply: 15VDC 1.0A

Rederence Manual: [Courier 56K Business Modem: User Guide](https://support.usr.com/support/3453c/3453c-ug/index.html)

## Zoom [3095 56K USB Modem](https://www.amazon.com/gp/product/B001FCIOSW)

Same as [Lenovo 56K USB Modem](#lenovo-56k-usb-modem)

# Unsupported Modems
The following modems are currently unsupported by `mm_manager`.  If you figure out how to make these work, please let me know by [filing an issue](https://github.com/hharte/mm_manager/issues/new).

## Apple MA034 USB Modem

Motorola SM95-based.  Windows driver loads but COM port is not accessible.

## [StarTech USB56KEM3](https://www.startech.com/en-us/networking-io/usb56kem3)

Softmodem (Windows only)

Chipset: LSI SoftModem Version 2.2.104

Driver loads but Millennium terminal cannot recognize the carrier from this modem.

## [US Robotics 5639](https://www.usr.com/en-support/product/?prod=5639)

Same as [StarTech USB56KEM3](#startech-usb56kem3)

