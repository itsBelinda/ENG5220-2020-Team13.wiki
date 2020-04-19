The following page highlights various properties surrounding the comms/ package i.e. the communications stack implemented which includes Comms.h / .cpp, UBlox.h / .cpp, and UArt.h / .cpp.

# The Communications Interface
The communications (or comms) interface is implemented analogous to the ISO networking stack, in which  levels are abstracted from one another; lower levels implement low-level interface code, whilst higher levels implement an API-like interface. The following image depicts the communications stack:

![BeeSafePI communications stack.](https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/doc/media/Communications%20Stack.png)

As stated, each level is responsible for a separate task, namely:
* The **Comms.h / .cpp** provides a synchronised API interface (via mutex) to the low-level communications code; multiple threads may utilise the communications package simultaneously e.g. Monitor.h / .cpp for monitoring and BeeSafe.h / .cpp for management (downloading updates, accounts, etc.). Moreover, this prevents the need to implement / manage locking of the relatively complex interoperability of the underlying levels, thereby yielding a considerably more coherent implementation / structure.

* **UBlox.h / .cpp** specialises in configuring the underlying device via [AT commands](https://github.com/itsBelinda/ENG5220-2020-Team13/wiki/uBlox-and-CellLocate) in addition reading and writing the said commands via the UART (Universal Asynchronous Receiver/Transmitter) interface. 

* Finally, **UArt.h / .cpp** is responsible reading and writing from and to the UART interface, respectively, on a byte level in addition to configuring the serial interface via [termios](http://man7.org/linux/man-pages/man3/termios.3.html).

## Implementation
The following section addresses implementations with respect to the aforementioned communications stack.
### Comms.h / .cpp
As stated, the Comms.h / .cpp files are responsible for providing concurrent synchronised access to the underlying interface. Given that only one device exists, attempting to invoke commands concurrently _may_ result in corrupting the UBlox.h / .cpp result buffer (by clearing it or mixing [AT command response formats](https://github.com/itsBelinda/ENG5220-2020-Team13/wiki/uBlox-and-CellLocate)) or aborting pending commands.

```cpp
bool Comms::init()
{
    // Lock and initialise the comms interface.
    mtx.lock();
    bool initialised = uBlox.init();
    mtx.unlock();

    // Whether or not the comms was successfully initialised.
    return initialised;
}
```
Due to functional dependencies associated with the communications interface, the BeeSafe.h / .cpp manager attempts to initialise the Comms.h / .cpp interface - and in turn the entire stack - three times; the prior code-snippet posits the Comms.h / .cpp initialisation function. In doing so, the entire stack is re-initialised, once again, adopting an all or nothing approach. If, however, the interface fails to initialise, the program is terminated as we are unable to do _anything_.

```cpp
Comms* BeeSafeManager::initComms()
{
    auto comms = new Comms();

    // Try numerous times to initialise the comms interface.
    bool init = false;
    short tries = 0;
    do {

        // Attempt to initialise the interface.
        tries++;
        std::cout << "Comms initialisation attempt " << tries << " / " << INIT_COMMS_TRIES << "..." <<  std::endl;
        init = comms->init();
        if (init) {
            break;
        } else {
            std::cerr << "... comms initialisation attempt " << tries << " / " << INIT_COMMS_TRIES << " failed." << std::endl;
        }

    } while (tries < INIT_COMMS_TRIES);

    // We failed to initialise the interface.
    if (!init) {
        delete comms;
        return nullptr;
    }

    // Successfully return the comms instance.
    return comms;
}
```

### UBlox.h / .cpp

### UArt.h / .cpp
