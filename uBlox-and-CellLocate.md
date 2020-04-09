# Overview

The following information summarises the [`CellLocate`](#celllocate) feature and the [`AT command guides from u-box`](#u-blox-command-guide), allowing to use the u-blox SARA-G350 module to detect its location and send text messages and data through the mobile network. At the bottom of this page, a few [`Additional Important/Helpful Commands`](#additional-importanthelpful-commands) can be found

The information was obtained from the following sources:
* [`CellLocate Product Summary`](https://www.u-blox.com/sites/default/files/products/documents/CellLocate_ProductSummary_%28UBX-15011829%29.pdf)
* [`Positioning Application Note`](https://www.u-blox.com/sites/default/files/GNSS-Implementation_AppNote_%28UBX-13001849%29.pdf)
* [`AT Commands Examples Application Note`](https://www.u-blox.com/sites/default/files/AT-CommandsExamples_AppNote_%28UBX-13001820%29.pdf)
* [`AT Command Guide`](https://www.u-blox.com/en/docs/UBX-13002752)

# CellLocate 
Some short description about the CellLocate feature:

> This technology enables stand-alone location estimation based on surrounding mobile network information in conjunction with GNSS positioning data to improve positioning. For any given location with cellular network coverage (2G, 3G or
> 4G), a specific combination of network cells will be visible. The proprietary CellLocate feature allows u-blox cellular modules to report to the CellLocate server those cells which are visible at any specific location. This enables the server to estimate a coarse position based on previous observations from other modules reporting the same cell visibility pattern, and this position is reported back to the module. The estimated position is then output by the module to the host processor via its serial port.

> Network cells are widely available in urban and rural environments enabling the CellLocate service to provide a position estimate virtually everywhere and under any conditions. The service is offered free of charge on a best effort basis and the performance depends on the density of network cells and database population. A self-learning mechanism is implemented allowing continuous database improvement and update to increase performance over time and prevent database ageing.

<p align="center">
  <img src="https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/doc/media/cellLocate.png" alt="CellLocate explained." width="100%">     
</p>

In case of privacy concerns, u-blox says they are unable to track SIM cards or devices: 
> u-blox is extremely mindful of user privacy. When a position is sent to the CellLocate® server, u-blox is unable to track the SIM used or identify the specific device.

However, each developer needs to be registered with u-blox by requesting an authentication token from their website. This can be done through this form: www.u-blox.com/services-form.html 

> ... authentication token as a means of authorizing access to the u-blox server and for gathering anonymous statistics. 


# u-blox Command Guide
This quick guide will explain what steps need to be taken to be able to connect the u-blox module to the network, connect it to the CellLocate servers to be able to request the location and how to send a simple text message.  
This is to be used to jump-start software development.

u-blox suggests best practices for the software handling the communication to their modules on page 11 of the [`AT Commands Examples App Note`](https://www.u-blox.com/sites/default/files/AT-CommandsExamples_AppNote_%28UBX-13001820%29.pdf).  
 
Since February 2020, there is also a [`GitHub`](https://github.com/u-blox/cellular) page by u-blox, where they are currently developing a cellular API in C for embedded platforms.

Frequently used abbreviations in the u-blox documentation:
* DCE (Data Communications Equipment) or MT (Mobile Terminal) is the u-blox cellular module
* DTE (Data Terminal Equipment) is the Raspberry PI
* NVM (Non-volatile Memory)
* IMEI (International Mobile Equipment Identity)

## General CMD structure
The image below shows the general command structure.

<p align="center">
  <img src="https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/doc/media/ATcmd_flow.png" alt="AT command structure" width="75%">     
</p>

Specifically, a typical exchange looks like this:

| PI sends      | SARA responds                          |
| ------------- |----------------------------------------|
| AT+\<cmd>\r   | \<echo>\r                              |
|               | \<response>\r (optional - can be empty)|
|               | \<result code>\r                       |

Example: 
| PI sends      | SARA responds                          |
| ------------- |----------------------------------------|
| AT+UPSND=0.8\r| AT+UPSND=0.8\r                         |
|               | +UPSND: 0,8,0\r                        |
|               | OK\r                       |
 
### Result code can be:
* OK
* ERROR
* ABORTED
Error codes can be more informative if set to verbose with the following command:
AT+CMEE=2

### Unsolicited Result Code (URC)
The commands can trigger an action that will eventually get a result. 
From the commands application note:

> An unsolicited result code (URC) is a string message (provided by the DCE) that is not a response to a previous  AT  command.  It can be output,  when enabled, at any time to inform the  DTE  of a  specific event or status change.  The  URC  can have the same name as the command that enables it  (e.g. +CREG) or can be enabled by another command (e.g. unsolicited result code: +CMTI, command that enables it: +CNMI).

This is used to get the location. The command will trigger a couple of server requests and eventually result in an answer that can be checked. 

### Summary: Types of Commands
Generally speaking, there are three types of commands/interactions:
* A command sent by the PI that is only acknowledged by the SARA module: only has an echo and the status.
* A command sent by the PI that immediately gets a response (before the status). <br> If this command is not valid, or not understood, the SARA module will respond with an ERROR immediately, and no response will be sent. <br> A response can be more than just one line, depending on the command and the content (e.g. reading all text messages on the module will trigger a bunch of `+CMGL: ...` responses, each at least two lines long.)
* A command sent by the PI that triggers sending of (one or more) URCs (e.g. the get location command). This command is echoed and acknowledged by the SARA module. After the command has been executed, the result is put out as a URC.

### Reading/Setting Parameters
Many commands have parameters (often multiple) that they can set. This is the general structure:  
* reading a parameter: `AT+\<cmd>?\r`
* setting a parameter: `AT+\<cmd>=\<x>\r`
* requesting possible parameters: `AT+\<cmd>=?\r`

## Setting up the u-blox module
Before the module can be used, it needs to be set up. Some parts can be configured and stored in NVM

Make sure the connected SIM card has already been activated and has a data plan.  
The above mentioned structure is now omitted and the following structure is now used:  
  `\<cmd>` --> `\<response>` 


### Entering the PIN:
If the PIN is activated (recommended), it has to be entered after startup.

--> Enter the PIN:
`AT+CPIN="1234"\r`<br>
The command `AT+CPIN=?\r` does not return the PIN, but the status. This can be either `SIM PIN` or `READY`.

### Automatic network registration:
This should happen automatically, if not it can be forced with: 

Forces an attempt to select and register with the network operator: `AT+COPS=0`  

#### Check GSM
To check if everything is ok: `AT+COPS?` --> `+COPS: 0,0,"O2 - UK"` 
If the first parameter is 0, the module is successfully registered with the GSM network.  

#### Check GPRS  
`AT+CGATT?\r` --> `+CGATT: 1\r` GPRS attach status (1: attached)

#### Check Packet-Switched Data
For this to work, some additional (one time only) setup is necessary. Afterwards, Packet-Switched (PS) network registration status can be checked:  
`AT+UCGOPS?\r` --> `+UCGOPS: 0,0,"O2 - UK"\r`<br>
This does mean that an internet connection is available, but the **internet connection needs to be activated after every start-up**.

### PDP context activation:

Check the status of the PDP connection profile (second digit: 8) associated to GPRS connection profile identifier "0" (first digit): <br>
`AT+UPSND=0,8\r` --> `+UPSND: 0,8,0\r`<br>
The last digit indicates the connection status (0: not connected, 1: connected).

#### Initial setup 
The initial setup needs to be done once for a new device or to register for a new SIM card.<br>
It is possible, that some of these commands are automatically set by the network provider, or that there are some commands missing because they were set automatically, by our network provider. This is to be treated as a guide and not as step-by-step instructions.<br>
1. Set up APN for GPRS connection profile "0" (first digit). All following commands use the default profile "0". Up to 7 profiles (0-6) can be configured at the same time.<br> 
`AT+UPSD=0,1,"giffgaff.com"\r`<br>
1. Dynamic IP address assignment  <br>
`AT+UPSD=0,7,"0.0.0.0"\r`<br>
1. Save the configuration in NVM:  <br>
`AT+UPSDA=0,1\r`  <br>

#### Activate PDP
Every time after start-up, the internet connection has to be separately activated. While all other connections should happen automatically, this needs to be done explicitly. 
1. Activate GPRS connection (recommended to do this in +CGATT:1)<br>
`AT+UPSDA=0,3\r`  <br>
This command could take a while to perform (>1s in tests). The status OK is returned afterwards. In case of an error, there is not result returned (ERROR directly after the echo).  <br>
1. Check the connection status  <br>
`AT+UPSND=0,8\r` --> `+UPSND: 0,8,1\r` <br>
This command should be regularly performed, if internet connection is necessary.
1. Check if a IP address was assigned  <br>
`AT+UPSND=0,0\r` --> `+UPSND: 0,0,"86.111.173.102"\r`  


## Sending a text message without storing it:  
1. Setting the message format to text mode (PDU mode: 0) <br>
`AT+CMGF=1\r`
1. Specify the number to send the message to. <br>
`AT+CMGS="nbr"\r` <br>
The DCE will send the echo followed by ">" (on a new line)
1. Send the message as a string.     <br>
`There can be line feeds, or whatever one likes :). However, with every \r, the SARA module will send the echo`
1. Send the message immediately<br>
`<ctrl-z>` <br>
Alternatively `<ESC>` discards the message. <br>
Only now will the SARA module send the status (OK, ERROR).
  
## Getting the CellLocate Location:  
First, the CellLocate server needs to be configured, this should be done separately from the main program. The setup needs a token, this should not be hardcoded into the software. (For more info see [CellLocate](#celllocate).)

This command checks the possible settings:<br>
`AT+UGSRV=?\r`  <br>
`+UGSRV: "srv1","srv2","token",(1,2,3,5,7,10,14),(1-5),(1-3),(1,64,65),(0-2),(0-15)\r`  <br>
* The first two strings (note: they sent including the quotation marks!) specify the primary and secondary servers. 
* The third one is the authentification token.  
* The next value is the number of days the offline data should be valid for. Allowed values are shown above, the default value is 14.
* The next value is the number of weeks the offline data should be valid for. The range is from 1-4, the default value is 4.
* The next value is the resolution of the offline data in days. 1,2 and 3 are allowed values.
* The next value is the GNSS type: <br>
  * 1: GPS <br>
  * 64: GLONASS
<br>Default is 65 (both)
* The next value is the mode of the AssistNow Online data management.<br>
  * 0: AssistNow Online data are downloaded at GNSS receiver power up<br>
  * 1: AssistNow Online data automatically kept alive<br>
  * 2: manual AssistNow Online data download<br>
* The next value is the bitmask for the desired data types for the online aiding. <br>
  * 0: time<br>
  * 1: position<br>
  * 2: ephemeris<br>
  * 4: almanac<br>
  * 8: auxiliary<br>
  * 16: ephemeris of satellites which are likely to be visible from the position estimated by the current registered network. This flag has no effect if the ephemeris flag is set to 0.<br>
The default value is 15.<br>
For a detailed description about all the parameters, see the [AT Command Manual](https://www.u-blox.com/en/docs/UBX-13002752) 

### Configuring the CellLocate server:  
The initial setup needs to be done once for a new device or to register for a new SIM card with the above mentioned command.<br>
Example (replace with valid token):<br>
`AT+UGSRV="cell-live1.services.u-blox.com","cell-live2.services.u-blox.com","xxxxxxxxxxxxxxxxxxxxxx",14,4,1,65,0,15\r`

### Get the Location from the CellLocate server:  
#### Possible configuration
To configure the CellLocate sensor, it is possible to configure what information the device reports to the server. There are two options:<br> (from the [Position Application Note](https://www.u-blox.com/sites/default/files/GNSS-Implementation_AppNote_%28UBX-13001849%29.pdf))
* “normal scan”: the cellular module only reports the parameters of the neighbouring visible cells designated by the network operator, which are normally collected by the module during its “network” activity. This configuration is suitable for a quick, rough update of location
* “deep scan”: the cellular module scans and reports all visible cells. This gives not only the parameters of the visible cells of the serving network operator but also the cells of all other available network operators, thus improving location accuracy. Although this takes a bit longer time (approx 30 s to 2 minutes is needed to perform a deep scan), and requires more communication traffic, as more data is sent to the server (9 bytes for each cell), the coverage, reliability and accuracy are all substantially better if hybrid positioning is preconfigured to operate in the “deep scan” mode of operation

This setting can b made with the following command: <br>
`AT+ULOCCELL=<scan_mode>\r` <br>
* 0: normal scan<br>
* 1: deep scan<br>

#### Request Location
The request location command specifies what type of location is requested, what response should be sent, timeouts and more: <br>

`AT+ULOC=<mode>,<sensor>,<response_type>,<timeout>,<accuracy>[,<num_hypothesis>]\r`<br>
* \<mode>: always needs to be 2, the other values are reserved<br>
* \<sensor>: What type of sensor to use (bitmask): <br>
  * 0: use last fix in internal database<br>
  * 1: GNSS receiver (not included in our setup)<br>
  * 2: CellLocate<br>
* <response_type> <br>
  * 0: use last fix in internal database<br>
  * 1: GNSS receiver (not included in our setup)<br>
  * 2: CellLocate<br>
* <timeout>: in seconds from 1 to 999
* <accuracy>: in meters from 1 to 999999
* <num_hypothesis>: (optional) maximal desired responses from CellLocate (max. 16).

Example: <br>
`AT+ULOC=2,2,0,60,500`<br>
This command will be echoed and answered quickly by the SARA module. The answer is only the status. Requesting the location can take a long time (see timeouts above), so the result is sent as a URC as soon as it is ready. 

The response will have the following structure (for the response type "0"):<br>
`+UULOC: <date>,<time>,<lat>,<long>,<alt>,<uncertainty>\r`<br>
`<uncertainty>` is the estimated 50% confidence level error in meters. <br>

A possible response for response type "0":<br>
`+UULOC: `02/04/2020,21:06:15.000,55.8367527,-42209088,0,248\r` <br>
(The alert reader will be able to check where the PI was located during development.)

The image below shows the serial output of the test program that sets up the internet connection and reads the location from the device once:
<p align="center">
  <img src="https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/doc/media/ULOC_test.png" alt="Debug output of ULOC testing." width="100%">     
</p>

## Additional Important/Helpful Commands

| Command         | Example response (echo & status omitted) | Description                         |
| --------------- |------------------------------------------|-------------------------------------|
| `AT+CMEE=2\r`     | none                                     | Set the verbose error result codes. |
| `ATI0\r`          | `SARA-G350-02X-01`                         | Get product type number. (0 is the default value and can be omitted, `ATI` gives the same result as `ATI0`. |
| `ATI5\r`          | `355989070341461`                          | Get IMEI number.                    |
| `AT+CMGL\r`       | `+CMGL: 1,"REC READ","11111",,"20/03/13,10:20:25+00"`<br>This is just an example of a text message, there could be more than one.                                    | Read all stored text messages.  |
| `AT+UPSV=0\r`     | none                                     | Disable power saving. (When in power saving mode, the device will use the first character as an interrupt to wake up.)                                   |
| `AT+CFUN=15\r`    | none                                     | Save the stored configuration and reboot the module without needing to switch the module off and back on.                                                      |
| `AT+CPWROFF\r`    | none                                     | Save the stored configuration and switch the off. |
| `AT+UPSDA=0,4\r`  | none                                     | Deactivate the PDP context (internet). |
| `AT+UPING="google.com"\r`  | URC reporting on success or failure:<br> `+UUPINGER: <errorcode>` in case of failure <br> `+UUPING <results>` (4x) if successful                         | Ping a remote host.                  |

(to be updated if needed)