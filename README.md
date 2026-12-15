# CAN4VSCP Beijing module

<img src="./docs/images/beijing3.png" /> 

Beijing is a general I/O module that connects to a CAN4VSCP bus and can handle general I/O on ten channels that individually can be set as input or output. The module can be attached to a standard DIN Rail or be mounted directly on a wall (ordered as separate versions).

The module fully adopts to the CAN4VSCP specification and can be powered directly over the bus with a 9-28V DC power source. It has a rich register set for configuration and any information events defined. It also have a decision matrix for easy dynamic event handling.

VSCP CAN modules are designed to work on a CAN4VSCP bus which use ordinary RJ-45 connectors and is powered with 9-28V DC over the same cable. This means there is no need for a separate power cable. All that is needed is a CAT5 or better twisted pair cable. Bus length can be a maximum of 500 meters with drops of maximum 24 meters length (up to a total of 120 meters). As for all CAN4VSCP modules the communication speed is fixed at 125 kbps.

All VSCP modules contains information of there own setup, manual, hardware version, manufacturer etc. You just ask the module for the information you need and you will get it.

When they are started up they have a default functionality that often is all that is needed to get a working setup. If the module have something to report it will send you an event and if it is setup to react on a certain type of event it will do it's work when you send event(s) to it. 

<hr>

This project is part of the <a href="http://www.vscp.org">VSCP (Very Simple Control Protocol) project</a>. 

<hr>

## Project files

### User manual
  * [User Manual](https://grodansparadis.github.io/can4vscp-beijing/#)

### Schematic, PCB, 3D files etc
  * [Schematics reversion B](./eagle/beijing_sch_rev_B.png)
 * Hardware design files is made in [KiCad](https://kicad.org) and can be found in the `kicad` directory. Valid from reversion B of the hardware.
   * Gerber files for PCB production can be found in the `gerber` directory (in the `kicad` folder).
 * Eagle schema and board files for reversion A and B can be found in the `eagle` directory. They are no longer actively updated.

 ### Firmware

 The firmware is developed in [MPLAB X IDE](https://www.microchip.com/mplab/mplab-x-ide) using the [XC8 compiler](https://www.microchip.com/mplab/compilers).

 It builds with XC8 v4.00 and the PIC18Fxxxx_DFP (PIC18F2580) and PIC18F-K_DFP (PIC18F26K80) device pack. The [vscp-firmware](https://github.com/grodansparadis/vscp-firmware) repository must be checked out next to this one, as `../vscp-firmware`. Configurations with "reloc" in the name are release builds that start at 0x800, behind the bootloader:

  * `bejing_2580_debug`
  * `bejing_2580_relocated`
  * `bejing_26k80_debug`
  * `bejing_26k80_relocated`

 To build from the command line, in `Bejing.X`: `make CONF=bejing_26k80_relocated build`. The hex file is put in `dist/bejing_26k80_relocated/production`.

  * Binary release files is available [here](https://github.com/grodansparadis/can4vscp-beijing/releases)

### MDF - Module Description File(s)
  * [MDF file version: 9 Release date: 2020-05-14](http://www.eurosource.se/beijing_2.xml)
  * [MDF file version: 1.0.0 Release date: 2015-06-15](http://www.eurosource.se/beijing_1.xml)

### Support
If you need support, please open an issue in the [GitHub repository](https://github.com/grodansparadis/can4vscp-beijing/issues).

### Buy a ready made modules
You can buy a ready made module from [Grodans Paradis](http://www.grodansparadis.com).

### Project related links
  * [VSCP project](https://www.vscp.org)
  * [VSCP Documentation site](https://docs.vscp.org/)
  * [VSCP Wiki](https://github.com/grodansparadis/vscp/wiki)

## Manual as PDF

The whole manual is available as a PDF:
[can4vscp-beijing.pdf](https://github.com/grodansparadis/can4vscp-beijing/releases/download/docs-latest/can4vscp-beijing.pdf) (latest, made from the docs on master).
Every release includes the PDF manual of its own version, made by the
**PDF manual** workflow; see [docs/tools/README.md](docs/tools/README.md).
