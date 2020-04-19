This page highlights the means by which the device accounts are managed i.e. the device/Account... files.

## Account
In order for the device to be able to determine whether or not its within a fence, local representations of the defined virtual fences (alongside their attributes) must be present. Moreover, in order for a parent / guardian to be notified in the event the aforementioned fences are breached, contact details too must be stored locally.

The Account.h / .cpp files, consequently, encapsulates the said copies of fences and contact details, permitting the Monitor.h / .cpp class (thread) to invoke / obtain required information, namely:

* Obtaining the list (vector) of fences in order to invoke the appropriate functions to determine whether or not the latitude and longitude is within that fence.
* Obtaining the contact details for a parent / guardian in the event a fence is breached.

### Instantiation
_Due to recent global events, code pertaining to the definition of the fences / accounts via the web API was not achieved. Thus, a status account definition is provided - should be redefined / removed from code. However, ideally, the user would utilise [OAuth 2.0 device flow](https://oauth.net/2/device-flow/) in order to grant the BeeSafe device an API token to access JSON web API and obtain the account definitions in a secure manner; the u-Blox device is capable of supporting secure connections via http(s) using SSL. This would be performed during the initial setup phase, analogous to activating a smart tv or any other input-limited device._

```cpp
Account::Account(std::string &name, std::vector<Contact*>& contacts,
                 std::vector<Fence*>& fences)
{
    this->name = name;
    this->contacts = contacts;
    this->fences = fences;
}
```

Upon start-up, the device instantiates the required components (comms/ and monitor/), however, the Account need not be present for the device to successfully initialise. Instead, the device does not start the monitor thread, but attempts to download the required JSON account definition (_to be implemented_). Alternatively, if a local copy of the account is present - presuming all prior components initialise successfully - the device can start the monitor thread.

### Builder
Due to various uncertainties surrounding the environment in which the code operates, namely the state of the serialised Account.json file, the AccountBuilder.h / .cpp utilises a [builder design pattern](https://sourcemaking.com/design_patterns/builder) - an all or nothing approach. If, for whatever reason, the file is invalid / corrupt, it will not be serialised into an Account instance. In which case, the device _would_ follow the most appropriate procedure in attempting to re-download the account definition from the web API. 

The Account, Contact, Fence, PolyFence and RoundFence instances are all serialised according to a hierarchical structure within the Account.json file; utilised due to it providing a minimalistic file size while whilst being supported by the HTTP(s) protocols. However, each instance is responsible for serialising a JSON element, which in turn is appended to an object / array element, in turn composing the Account.json file. Serialisation is achieved by employing [Microsoft's open-source cpprestsdk library.](https://github.com/microsoft/cpprestsdk) due to providing capabilities for asynchronous invocation for web API's, JSON serialisation, task management, and more.





