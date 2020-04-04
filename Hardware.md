# Description
The hardware part made up of three parts:
1. A power bank for portable power supply
1. The Raspberry PI to run the developed software
1. The extension board (Raspberry PI hat) with the custom hardware

The PI and its extension board will be fit into a casing for protection, allowing access only to the USB power input and the antenna.

The subpages provide more information about the [electronics](../Hardware%3A-Electronics), the [u-blox module](./uBlox-and-CellLocate) and the [mechanical casing](../Hardware%3A-Mechanical).

# Overview
The diagram below displays the main components of the hardware with the interfaces and voltage levels for each of them.

The power is supplied by a power bank providing 5 V and at least 1.5 A maximum output current. This provides power for the Raspberry PI, which operates at 3.3 V and the SARA-G3 module. For the SARA module, a LDO transforms the 5 V into the required 3.8 V. The module handles all other voltage conversions itself.

Both 1.8 V from the SARA module and 3.3 V from the PI supply the voltage translator so the both of them can communicate with each other. 

The SARA module supports both 3.0 V and 1.8 V SIM cards. The voltage is automatically switched. 

<p align="center">
  <img src="https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/doc/media/Hardware_Overview.svg" alt="beeSafe hardware overview." width="100%">     
</p>