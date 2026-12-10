
## Most current information

You can find the most current information about the Beijing module at it's repository <https://github.com/grodansparadis/can4vscp-Beijing> and in the documentation at 
<https://grodansparadis.github.io/can4vscp-beijing/>. In the repository you can
also find links to the latest firmware, drivers and schematics etc for
its use. You can find links to where you can buy ready made modules here.

## The raw facts

| Parameter                     | Value         |
| ----------------------------- | ------------- |
| Current hardware reversion    | B             |
| Current firmware version      | 1.2.0         |
| Supply voltage                | \+9 - +28 VDC |
| PCB Size                      | 42mm x 72mm   |
| Power requirements            | 0.1W          |
| Communication: CAN4VSCP (CAN) | 125 kbps      |

## Schematics

![Schematics rev B](./images/beijing_sch_rev_B.png)

Schematics: Rev B (click picture to enlarge)

## Board components

![Board rev B](./images/beijing_brd_rev_B.png)

## Connectors

### Terminal block

![Terminal block](./images/beijing15_terminal_block.png)

The pin numbers are the ones printed on the board. In the picture pin 12 (+5V) is to the left and pin 1 (GND) to the right. The row of solder holes next to the terminal block (SV1) has the same signals, numbered in the opposite direction.

| Terminal block pin | Description   | Solder hole (SV1) |
| ------------------ | ------------- | ----------------- |
| 1                  | GND           | 12                |
| 2                  | I/O channel 9 | 11                |
| 3                  | I/O channel 8 | 10                |
| 4                  | I/O channel 7 | 9                 |
| 5                  | I/O channel 6 | 8                 |
| 6                  | I/O channel 5 | 7                 |
| 7                  | I/O channel 4 | 6                 |
| 8                  | I/O channel 3 | 5                 |
| 9                  | I/O channel 2 | 4                 |
| 10                 | I/O channel 1 | 3                 |
| 11                 | I/O channel 0 | 2                 |
| 12                 | \+5V          | 1                 |

In the schematics the signals are named IO1 to IO10. IO1 is channel 0 and IO10 is channel 9.

![Components and connectors](./images/beijing11_connectors.png)

### Pull-ups

The board has no pull-up resistors or jumpers for the I/O channels. Weak pull-ups inside the processor can be turned on for channel 0 and 1 with bit 7 of the [module control register](registers.md) (register 44). The other channels need external resistors if a pull-up is needed.

### RJ-XX pin-out

The unit is powered over the CAN4VSCP bus. The CAN4VSCP normally uses
CAT5 or better twisted pair cable. You can use other cables if you
which. The important thing is that the CANH and CANL signals uses a
twisted cable. For connectors you can use RJ10, RJ11, RJ12 or the most
common RJ45 connectors.

Recommended connector is RJ-34/RJ-12 or RJ-11 with pin out as in this
table.

| Pin   | Use        | RJ-11 | RJ-12 | RJ-45 | Patch Cable wire color T568B |
| ----- | ---------- | ----- | ----- | ----- | ---------------------------- |
| 1     | \+9-28V DC |       |       | RJ-45 | Orange/White                 |
| 2 1   | \+9-28V DC |       | RJ-12 | RJ-45 | Orange                       |
| 3 2 1 | \+9-28V DC | RJ-11 | RJ-12 | RJ-45 | Green/White                  |
| 4 3 2 | CANH       | RJ-11 | RJ-12 | RJ-45 | Blue                         |
| 5 4 3 | CANL       | RJ-11 | RJ-12 | RJ-45 | Blue/White                   |
| 6 5 4 | GND        | RJ-11 | RJ-12 | RJ-45 | Green                        |
| 7 6   | GND        |       | RJ-12 | RJ-45 | Brown/White                  |
| 8     | GND        |       |       | RJ-45 | Brown                        |

---

![RJ-11/12/45 pin-out](./images/rj45.jpg) 


**RJ-11/12/45 pin-out**

:\!: Always use a pair of twisted wires for CANH/CANL for best noise
immunity. If the EIA/TIA 56B standard is used this condition will be
satisfied. This is good as most Ethernet networks already is wired this
way.

### Inter module connector

The inter module connector can be used to connect modules that are
physically close to each other together in an easy way. Remember that
the minimum length of a connection cable is 30 cm.

| Pin | Description             |
| --- | ----------------------- |
| 1   | Power from CAN4VSCP bus |
| 2   | CANH                    |
| 3   | CANL                    |
| 4   | GND                     |

  

![](./images/odessa_inter_module_connector.png)

### PIC programming Connector

| pin | Description                               |
| --- | ----------------------------------------- |
| 1   | Reset                                     |
| 2   | VCC                                       |
| 3   | GND                                       |
| 4   | PGD (RX of second serial port is here to) |
| 5   | PGC (TX of second serial port is here to) |
| 6   | LWPGM                                     |

  

![](./images/odessa_programming_connector.png)

### Functionality of the status LED

The LED is used to indicate the status of the module. It will light
steady when the firmware is running and will blink when the module is in
the nickname discovery process.

| LED      | Description  |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Steady   | No error. Firmware running.    |
| Blinking | Module is going through the [nickname discovery process](https://grodansparadis.github.io/vscp-doc-spec/#/./vscp_level_i_specifics?id=address-or-nickname-assignment). |

### CAN

CAN4VSCP is a CAN based bus running at 125 kbps with the addition of DC
power. If you are interested in how CAN works you have a pretty good
intro [here](http://www.eeherald.com/section/design-guide/esmod9.html).

CAN is known to be robust and is there for used in vehicles and in the
industry.

  
[filename](./bottom-copyright.md ':include')
