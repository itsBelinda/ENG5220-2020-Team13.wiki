


This talks about the Comms package
## u-blox Cellular AT Commands

### General CMD structure
see [AT Cmd Expamples App Note](https://www.u-blox.com/sites/default/files/AT-CommandsExamples_AppNote_(UBX-13001820).pdf) page 10.  

PI:  
AT+\<cmd>\r  
BEE:  
\<echo>\r  
     \<response>\r (optional - can be empty)  
     \<result code>\r  

#### Result code can be:
* OK\r
* ERROR\r
* ABORTED\r  
Error codes can be more informative if set to verbose with the following command:
AT+CMEE=2

#### Unsolicited Result Code (URC)
The commands can trigger an action that will eventually get a result. 
From the commands application note:

> An unsolicited result code (URC) is a string message (provided by the DCE) that is not a response to a previous  AT  command.  It  can  be  output,  when  enabled,  at  any  time  to  inform  the  DTE  of  a  specific event  or  status  change.  The  URC  can  have  the  same  name  as  the  command  that  enables  it  (e.g. +CREG) or can be enabled by another command (e.g. unsolicited result code: +CMTI, command that enables it: +CNMI).

This is used to get the location. The command will trigger a couple of server requests and eventually result in an answer that can be checked. 

#### Reading/Setting Parameters
Many commands have parameters (often multiple) that they can set. This is the general structure:  
* reading a parameter: AT+\<cmd>? 
* setting a parameter: AT+\<cmd>=\<x> 
* requesting possible parameters: AT+\<cmd>=?

### Setting up the u-blox module

Make sure the connected SIM card has already been activated and has a data plan.  
The above mentioned structure is now omitted and the following structure is now used:  
  "\<cmd> --> \<response>"  

#### Entering the PIN:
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

For this to work, some additional (one time only) setup is necessary. Afterwards, Packed Switched (PS) network registration status can be checked:  
AT+UCGOPS? --> +UCGOPS: 0,0,"O2 - UK"


(I am not sure if the APN settings I set during this tests were actually necessary. In case they were: this needs to go here)

#### PDP context activation:
Check the status of the GPRS connection profile associated to GPRS connection profile identifier "0": (last digit should be 0)  
AT+UPSND=0,8 --> +UPSND: 0,8,0  
Set up APN for GPRS connection profile "0"  
AT+UPSD=0,1,"giffgaff.com"  
Dynamic IP address assignment  
AT+UPSD=0,7,"0.0.0.0"  
Save configuration in NVM:  
AT+UPSDA=0,1
Activate GPRS connection:
### Important/Helpful commands
* Set the verbose error result codes: AT+CMEE=2

