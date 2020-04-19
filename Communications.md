The following page highlights various properties surrounding the comms/ package i.e. the communications stack implemented which includes Comms.h / .cpp, UBlox.h / .cpp, and UArt.h / .cpp.

# The Communications Interface
The communications (or comms) interface is implemented analogous to the ISO networking stack, in which  levels are abstracted from one another; lower levels implement low-level interface code, whilst higher levels implement an API-like interface. The following image depicts the communications stack:

![BeeSafePI communications stack.](https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/doc/media/Communications%20Stack.png)

As stated, each level is responsible for a separate task, namely:
* The **Comms.h / .cpp** provides a synchronised API interface (via mutex) to the low-level communications code; multiple threads may utilise the communications package simultaneously e.g. Monitor.h / .cpp for monitoring and BeeSafe.h / .cpp for management (downloading updates, accounts, etc.). Moreover, this prevents the need to implement / manage locking of the relatively complex interoperability of the underlying levels, thereby yielding a considerably more coherent implementation.

* **UBlox.h / .cpp** specialises in configuring the underlying device via [AT commands](https://github.com/itsBelinda/ENG5220-2020-Team13/wiki/uBlox-and-CellLocate) in addition reading and writing the said commands via the UART (Universal Asynchronous Receiver/Transmitter) interface. 

* Finally, **UArt.h / .cpp** is responsible reading and writing from and to the UART interface, respectively, on a byte level in addition to configuring the serial interface via [termios](http://man7.org/linux/man-pages/man3/termios.3.html).

