`mm_manager` requires carrier detect functionality in the serial modem, so please make sure you are using a serial cable with all modem control signals wired.

## Lenovo 56K USB Modem
Model Name: RD02-D400

Modem Init String `ATE=1 S0=1 S7=3 &D2 +MS=B212`

Reference Manual: [AT Commands for CX930xx Modem Reference Manual ](https://sourceforge.net/p/ncid/wiki/Useful-Info/attachment/XM3000S-A00-103.pdf)

## US Robotics 5686E, 5686G
Modem Init String `ATE=1 S0=1 &D2 &N2 &C1`

DIP Switches:
|1|2|3|4|5|6|7|8
|-|-|-|-|-|-|-|-|
|Up|Up|Down|Up|Down|Up|Up|Down

Power Supply: 9VAC 1000mA

Rederence Manual: [56K Serial Controller Faxmodem: User Guide](https://support.usr.com/support/5686g/5686g-ug/tech-ref.html#f0)

## US Robotics 3453C
Note: The firmware must be updated to [v2.3.33](https://www.usr.com/en-support/product/?prod=3453c) following the [upgrade instructions](https://support.usr.com/support/3453c/3453c-ug/upgrade.html) to resolve an issue that CONNECT messages are not returned properly ([Release Notes](https://support.usr.com/support/3453c/3453c-files/USR3453C_v2.3.33-ReleaseNotes.txt)).
Modem Init String `ATE=1 S0=1 &D2 &N2 &C1`

DIP Switches:
|1|2|3|4|5|6|7|8|9|10|
|-|-|-|-|-|-|-|-|-|-|
|Off|Off|On|Off|On|Off|Off|On|On|Off

Power Supply: 15VDC 1.0A

Rederence Manual: [Courier 56K Business Modem: User Guide](https://support.usr.com/support/3453c/3453c-ug/index.html)

