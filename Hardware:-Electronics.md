This page discusses the electronic components and considerations made for designing the schematic and layout.
* The newest schematic as a _.pdf_ can always be found in the root of the [`hardware`](https://github.com/itsBelinda/ENG5220-2020-Team13/tree/master/hardware) folder. 
* The needed Gerber files of the latest revision are in the [`PCBProduction`](https://github.com/itsBelinda/ENG5220-2020-Team13/tree/master/hardware/PCBProduction) folder, 
* together with the complete [`Bill of Material (BOM)`](https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/hardware/PCBProduction/BEESAFE.BOM).

<p align="center">
  <img src="https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/doc/media/pcb_hat.jpeg" alt="GSM/GPRS header for Raspberry PI using a SARA-G3 u-blox module" width="80%">     

Note: This picture is the untested hardware V1.1 and still has an error in the voltage translator configuration.
</p>

# Contents
* [`GSM/GPRS Module`](#gsmgprs-module-u-Blox-SARA-G350-02X-01)
* [`Power Supply`](#power-supply)
* [`Voltage Translator`](#voltage-translator)
* [`Antenna`](#antenna)
* [`SIM Card`](#sim-card)
* [`Tall Header`](#tall-header)

## GSM/GPRS Module u-Blox SARA-G350-02X-01
The mobile connectivity is provided by the SARA-G350-02X-01 module (hereafter: SARA module).  

The original idea of the project was to have a GSM and a GPRS module. However, each of these costs about 20£ when bought in low quantities and 40£ is the budget for this project, there would be nothing left for the rest of the necessary components. A module that provides both functionalities in one is often more expensive than those 40£ because it is highly integrated and optimised for space. Additionally, these tiny modules would be impossible to solder without a solder stop mask.  

This is where the SARA module comes into play. It provides the so-called <a href="./uBlox-and-CellLocate" target="_blank">`CellLocate`</a> feature. A way to determine the location of the module based on mobile network information. In certain cases, it can provide location information when there is no GPS signal available (for example indoors), or it can improve the estimated GPS location.   
When used on its own, CellLocate might not be as accurate as GPS.  
The SARA module provides the possibility to connect a GPS module if this prototype proves to be not accurate enough. 

### Connection to the PI
The communication to the Raspberry PI is done through a UART interface. The SARA module provides two UART interfaces, one 9-pin providing full hardware flow control and one auxiliary UART interface using only RX and TX signals. Additionally, two GPIOs are connected to the PI that alow the SARA module to send interrupts to the PI (can be configured in software). 

The signal names of the SARA modules’ UART  interface conform to the ITU-T V.24 Recommendation: e.g. the TXD line represents the data transmitted by the DTE (Raspberry PI) and received by the DCE (SARA module). Therefore, the RX/TX line from the PI and the SARA module can be connected TX-TX and RX-RX. However, the two devices operate on different voltage levels, so a [voltage translator](#voltage-translator) is needed.

### SIM Card Connection
The [SIM Card](#sim-card) is directly connected to the SARA module, the SARA module provides the power supply for the SIM card.

### Power On and Reset
The SARA module has both a PWR_ON and a RESET_N pin. For normal operation, they both have to be at a high level. The PWR_ON pin must be connected to 3V8 with a 100 kΩ resistor. The RESET_N pin has an internal pull-up, it is not connected. A reset can also be forced through an AT command, the RESET_N pin is only needed if this fails. 

The PWR_ON pin is connected to GND by a resistor that is not connected (NC). This was done to have the possibility to implement this function during development. Similarly, the RESET_N pin connects to a 0 Ω resistor, to give access to the pad during development, should it be needed.

### 0 Ω Resistors 
Most pins connected to the SARA module and some additional ones are separated from the rest of the circuit through 0 Ω resistors. This was done to be flexible during development. The main UART could be swapped with the auxiliary one, RX/TX could be changed if necessary, or additional features (GPIO or reset) could be connected to the PI.

During development, we were able to change the direction of the voltage translator, because that was configured incorrectly. The result does not look very pretty, but it works. No new PCB had to be manufactured.

<p align="center">
  <img src="https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/doc/media/hw_fix.jpg" alt="Hardware fix: Changing the direction of the voltage translator." width="30%">     
</p>

### Important Links
#### General Information about the Module:
* [u-Blox SARA-G3 website](https://www.u-blox.com/en/product/sara-g3-series)
* [Datasheet](https://www.u-blox.com/en/docs/UBX-13000993)
* [Position Implementation Application Note](https://www.u-blox.com/sites/default/files/GNSS-Implementation_AppNote_%28UBX-13001849%29.pdf)
#### Information about Hardware Development:
* [System Integration Manual](https://www.u-blox.com/en/docs/UBX-13000995)
#### Software Integration
* [Command Examples](https://www.u-blox.com/sites/default/files/AT-CommandsExamples_AppNote_%28UBX-13001820%29.pdf)
* [Complete Command Guide](https://www.u-blox.com/en/docs/UBX-13002752)
* [Example C-library](https://github.com/u-blox/cellular) (under development at time of writing)


## Power Supply
The PI supplies 5 V directly from the USB connection and 3.3V for its digital in- and outputs. 
The SARA module, however, needs a supply voltage of 3.8 V typically (3.35 - 4.5 V max). The module peak of current consumption through all the VCC pins, during data transmission, burst at maximum power level, with a mismatched antenna is 1.9 A (1.5 A with a matched antenna). 

The SIM Card runs on 1.8 V. Because the SARA module communicates directly with the SIM card, its digital interfaces also run on 1.8 V and the SIM can be supplied by the SARA module directly. 

### Generating 3.8 V
The 3.8 V is generated from the 5 V supply using a Low Dropout Regulator (LDO) from Linear Technology (LT1764 series, adjustable device, see [`BOM`](https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/hardware/PCBProduction/BEESAFE.BOM)) with the recommended schematic design (find full schematic in [`hardware`](https://github.com/itsBelinda/ENG5220-2020-Team13/tree/master/hardware)). It can provide a current of up to 3 A. 

## Voltage Translator
For the communication between the PI (3.3 V) and the SARA module (1.8 V) to work, a 4-bit noninverting bus transceiver with two separate configurable power-supply rails from Texas Instruments was used (see [`BOM`](https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/hardware/PCBProduction/BEESAFE.BOM)). It translates UART TX from the PI to the module and UART RX and two GPIOs from the module to the PI.

It is permanently activated by pulling the ~OE pin to GND (pulling it to supply voltage would put all ports into high impedance state). The direction is set by pulling the direction pin to GND for transmission from port A (Raspberry PI) to port B (SARA module) or to supply voltage for transmission from port B (SARA module) to port A (Raspberry PI).

## Antenna
To be on the save side, an external antenna connected to the standard SMA connector is used.
The used antenna is the **W3404SMA** from Pulse Larsen Antennas and has a frequency range of **698MHz ~ 960MHz** and **1.71GHz ~ 2.69GHz**. 

The most important requirements are:
* 50 Ω nominal characteristic impedance
* Frequencies include 900 MHz and 1.8 GHz
* Return Loss S<sub>11</sub> < -10 dB (< 6 dB acceptable)
* Input Power > 2W

### Layout considerations
Using an external antenna gets rid of most layout problems that would be caused by an onboard antenna. The connection from the antenna pin of the SARA module to the SMA connector is kept as short as possible. This should not cause any problems as long as the connection is shorter than 1/4 of the wavelength (418 mm for 1.8 GHz).

## SIM Card
The SIM card adapter accepts micro-SIM cards with a push-pull mechanic. The footprint seems to be very similar/the same to many micro-SIM adapters. The exact component can be found in the [`BOM`](https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/hardware/PCBProduction/BEESAFE.BOM).

To protect the circuit from RF coupling (especially from the antenna), several bypass capacitors were placed close to the pads of the SIM connector as well as ESD protection diodes as recommended by the hardware integration manual of the SARA module. The newest version of the schematic can be found in the root of the [`hardware`](https://github.com/itsBelinda/ENG5220-2020-Team13/tree/master/hardware) folder.

Optional SIM detection from the SARA module is not supported by this hardware version.

## Tall Header
The expansion board has the same size as the Raspberry PI. Because the USB ports on the PI are too high for a standard header, an extra tall one is needed. [`This is one example, specifically made for this purpose by Adafruit`](https://www.adafruit.com/product/1992).