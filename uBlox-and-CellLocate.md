# Overview

The following information summarises the [`CellLocate`](#celllocate) feature and the [`AT command guides from u-box`](#u-blox-command-guide), allowing to use the u-blox SARA-G350 module to detect its location and send data through the mobile network. 

The information was obtained from the following sources:
* [`CellLocate Product Summary`](https://www.u-blox.com/sites/default/files/products/documents/CellLocate_ProductSummary_%28UBX-15011829%29.pdf)
* [`Positioning Application Note`](https://www.u-blox.com/sites/default/files/GNSS-Implementation_AppNote_%28UBX-13001849%29.pdf)
* [`AT Commands Examples Application Note`](https://www.u-blox.com/sites/default/files/AT-CommandsExamples_AppNote_%28UBX-13001820%29.pdf)
* [`AT Command Guide`](https://www.u-blox.com/en/docs/UBX-13002752)

# CellLocate 
Some short description about the CellLocate feature:

> This technology enables stand-alone location estimation based on surrounding mobile network information in conjunction with GNSS positioning data to improve positioning. For any given location with cellular network coverage (2G, 3G or
> 4G), a specific combination of network cells will be visible. The proprietary CellLocate feature allows u-blox cellular modules to report to the CellLocate server those cells which are visible at any specific location. This enables the server to estimate a coarse position on the basis of previous observations from other modules reporting the same cell visibility pattern, and this position is reported back to the module. The estimated position is then output by the module to the host processor via its serial port.

> Network cells are widely available in urban and rural environments enabling the CellLocate service to provide a position estimate virtually everywhere and under any conditions. The service is offered free of charge on a best effort basis and the performance depends on the density of network cells and database population. A self-learning mechanism is implemented allowing continuous database improvement and update in order to increase performance over time and prevent database ageing.

<p align="center">
  <img src="https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/doc/media/cellLocate.png" alt="CellLocate explained." width="70%">     
</p>

In case of privacy concerns, because
> u-blox is extremely mindful of user privacy. When a position is sent to the CellLocate® server, u-blox is unable to track the SIM used or identify the specific device.

However, each developer needs to be registered with u-blox by requesting an authentication token from their website. This can be done through this form: www.u-blox.com/services-form.html 

> ... authentication token as a means of authorizing access to the u-blox server and for gathering anonymous statistics. 


# u-blox Command Guide
This quick guide will explain what steps need to be taken to be able to connect the u-blox module to the network, connect it to the CellLocate servers to be able to request the location and how to send a simple text message.  
This is to be used to jump-start software development.

u-blox suggests best practices for the software handling the communication to their modules on page 11 of the [`AT Commands Examples App Note`](https://www.u-blox.com/sites/default/files/AT-CommandsExamples_AppNote_%28UBX-13001820%29.pdf).  
 
Since February 2020, there is also a [`GitHub`](https://github.com/u-blox/cellular )page by u-blox, where they are currently developing a cellular API in C for embedded platforms.

Frequently used abbreviations in the u-blox documentation:
* DCE (Data Communications Equipment) or MT (Mobile Terminal) is the u-blox cellular module
* DTE (Data Terminal Equipment) is the Raspberry PI

## General CMD structure

PI:  
AT+\<cmd>\r  
BEE:  
\<echo>\r  
     \<response>\r (optional - can be empty)  
     \<result code>\r  
ATcmd_flow
<p align="center">
  <img src="https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/doc/media/ATcmd_flow.png" alt="AT command structure" width="50%">     
</p>

### Result code can be:
* OK\r
* ERROR\r
* ABORTED\r  
Error codes can be more informative if set to verbose with the following command:
AT+CMEE=2

### Unsolicited Result Code (URC)
The commands can trigger an action that will eventually get a result. 
From the commands application note:

> An unsolicited result code (URC) is a string message (provided by the DCE) that is not a response to a previous  AT  command.  It  can  be  output,  when  enabled,  at  any  time  to  inform  the  DTE  of  a  specific event  or  status  change.  The  URC  can  have  the  same  name  as  the  command  that  enables  it  (e.g. +CREG) or can be enabled by another command (e.g. unsolicited result code: +CMTI, command that enables it: +CNMI).

This is used to get the location. The command will trigger a couple of server requests and eventually result in an answer that can be checked. 

#### Reading/Setting Parameters
Many commands have parameters (often multiple) that they can set. This is the general structure:  
* reading a parameter: AT+\<cmd>? 
* setting a parameter: AT+\<cmd>=\<x> 
* requesting possible parameters: AT+\<cmd>=?

## Setting up the u-blox module

Make sure the connected SIM card has already been activated and has a data plan.  
The above mentioned structure is now omitted and the following structure is now used:  
  "\<cmd> --> \<response>"  

### Entering the PIN:
Enter the PIN:
AT+CPIN="1234"
#### Automatic network registration:
This should happen automatically, if not it can be forced with   
AT+COPS=0  
To check if everything is ok:
AT+COPS? --> +COPS: 0,0,"O2 - UK"  
If the first parameter is 0, the module is successfully registered with the GSM network.  
AT+CGATT? --> +CGATT: 1   
GPRS attach status (1: attached)

For this to work, some additional (one time only) setup is necessary. Afterwards, Packet Switched (PS) network registration status can be checked:  
AT+UCGOPS? --> +UCGOPS: 0,0,"O2 - UK"


(I am not sure if the APN settings I set during these tests were actually necessary. In case they were: this needs to go here)

### PDP context activation:
Check the status of the GPRS connection profile associated to GPRS connection profile identifier "0": (last digit should be 0)  
AT+UPSND=0,8 --> +UPSND: 0,8,0  
Set up APN for GPRS connection profile "0"  
AT+UPSD=0,1,"giffgaff.com"  
Dynamic IP address assignment  
AT+UPSD=0,7,"0.0.0.0"  
Save configuration in NVM:   
AT+UPSDA=0,1  
Activate GPRS connection (recommended to do this in +CGATT:1):  
AT+UPSDA=0,3  
Check connection status:  
AT+UPSND=0,8 --> +UPSND: 0,8,1  
Check if a IP address was assigned:  
AT+UPSND=0,0 --> +UPSND: 0,0,"valid IP"  


## Sending a text message:
without storing it:  
AT+CMGS="nbr"\r  
the DCE will send the echo followed by ">"  
Send a string of a message.     
There can be line feeds, or whatever one likes :). However, with every \r, the DCE will send the echo 
<ctrl-z> ends the message and sends it immediately. 

## Getting the CellLocate Location:  
Configuring the CellLocate server:  
AT+UGSRV=?  
+UGSRV: "srv1","srv2","token",(1,2,3,5,7,10,14),(1-5),(1-3),(1,64,65),(0-2),(0-15)  
Bsp:  
AT+UGSRV="cell-live1.services.u-blox.com","cell-live2.services.u-blox.com","abcdefg890abcdefg890ab",14,4,1,65,0,15  

For a detailed description about all the parameters, see the [AT Command Manual](https://www.u-blox.com/en/docs/UBX-13002752) 

Settings (0: normal scan / 1: deep scan):  
AT+ULOCCELL=<scan_mode>  
 
Get location: single shot, CellLocate, standard response,60s timeout, 5m accuracy:  
AT+ULOC=2,2,0,60,5

## Other Important/Helpful Commands
* Set the verbose error result codes: AT+CMEE=2
* Read all text messages: AT+CMGL
