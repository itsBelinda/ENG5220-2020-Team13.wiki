The following page highlights various properties surrounding the comms/ package i.e. the communications stack implemented which includes Comms.h / .cpp, UBlox.h / .cpp, and UArt.h / .cpp.

# The Communications Interface
The communications (or comms) interface is implemented analogous to the ISO networking stack, in which  levels are abstracted from one another; lower levels implement low-level interface code, whilst higher levels implement an API-like interface. The following image depicts the communications stack:

![BeeSafePI communications stack.](https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/doc/media/Communications%20Stack.png)

As stated, each level is responsible for a separate task, namely:
* The **Comms.h / .cpp** provides a synchronised API interface (via mutex) to the low-level communications code; multiple threads may utilise the communications package simultaneously e.g. Monitor.h / .cpp for monitoring and BeeSafe.h / .cpp for management (downloading updates, accounts, etc.). Moreover, this prevents the need to implement / manage locking of the relatively complex interoperability of the underlying levels, thereby yielding a considerably more coherent implementation / structure. Additionally, locking mechanism aids and protects the underlying stacks finite-state-based implementation (internally, the underlying stack is responsible for entering and leaving a set of read / write states in order to process responses from a command).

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
The UBlox.h / .cpp files are arguable the most important files within the communication stack, defining both the commands and the means by which they are interpreted (due to differing formats). First and foremost, however, the UBlox layer is responsible for [configuring the underlying u-Blox device](https://github.com/itsBelinda/ENG5220-2020-Team13/wiki/uBlox-and-CellLocate) during the initialisation phase. During the said phase, the layer performs the following operations, terminating (returning) in the event of a failure at any stage:

* First, invoking the UArt.h / .cpp initialisation functions to establish a serial connection with the device. Failing to do so will result in a premature termination (return) of the UBlox initialisation function indicating that the device could not be initialised.

* Checking whether the SIM card has been registered. If not, automatic SIM card registration is started.

* By definition, successful registration of the SIM card should yield a state in which GPRS is considered to be 'attached'. If, however, the command could not be performed (maybe the device is not present?), the function returns i.e. UBlox.h / .cpp failed to communicate with the u-Blox device.

* [Establishing an internet connection (PSD)](https://github.com/itsBelinda/ENG5220-2020-Team13/wiki/uBlox-and-CellLocate). 

* Setting the message mode to TEXT so that text messages could be sent to any of the defined contacts.

* Setting the location scan mode - used for obtaining the location (latitude and longitude) of the device.

The following code snippet posits the initialisation function (without the messages printed to the terminal):
```cpp
bool UBlox::init()
{

    // Initialise the UART device and interface.
    if (!uArt.init()) {
        return false;
    }

    // Check if the SIM has been registered.
    bool simRegistered = false;
    if (!hasRegistered(simRegistered)) {
        return false;
    } else if (!simRegistered) {
        if (!startAutoRegistration(simRegistered)) {
            return false;
        } else if (!simRegistered) {
            return false;
        }
    }

    // Check if GPRS is attached.
    bool gprsAttached = false;
    if (!hasGPRS(gprsAttached)) {
        return false;
    }

    // Check if there is an internet connection.
    bool psdConnected = false;
    std::string psdUrc;
    if (!hasPSD(psdConnected)) {
        return false;
    } else if (!psdConnected || !gprsAttached) {
        if (!connectPSD(psdConnected, psdUrc) || !psdConnected) {
            return false;
        }
    }

    // Configure the sending of messages.
    if (!setSendMessageMode(SEND_TEXT_MODE_TEXT)) {
        return false;
    }

    // Configure the scan mode for obtaining the location.
    if (!setLocationScanMode(LOC_SCAN_MODE_DEEP)) {
        return false;
    }

    return true;
}
```
#### Reading and Writing Commands
Writing AT commands to the device is relatively straight forward - the underlying UArt.h / .cpp '.writeNext(...)' function is invoked followed by a 'readNext(...)' in order to obtain the echo.

```cpp
ssize_t UBlox::writeCommand(const char *command)
{
    // Write the command to the device.
    ssize_t rc = uArt.writeNext(command);
    if (rc == -1) {
        return -1;
    }

    // Read the raw echo response and check lengths to determine if echoed.
    rc = readRawResponse(RX_TIMEOUT_ECHO);
    if (rc == -1) {
        return -1;
    }
    return strlen(command) == rc;
}
```

Given that there is a single device, responses are read into a common buffer in order to preserve memory. This is achieved by one of the two following functions:

```cpp
ssize_t UBlox::readRawResponse(int timeoutMs)
{
    // Clear the buffer and read the response from the device.
    clearResponseBuff();
    return uArt.readNext(buffer, AT_CMD_BUFF_LEN, timeoutMs);
}
```

or

```cpp
const char* UBlox::readStatusResponse(bool crlf)
{
    // Occasionally there are preceding \r\n; read and discard.
    ssize_t rc = -1;
    if (crlf) {
        rc = readRawResponse(RX_TIMEOUT);
        if (rc != 2) {
            return nullptr;
        }
    }

    // Generically read the device response and attempt to resolve the status.
    rc = readRawResponse(RX_TIMEOUT_STATUS);
    if (rc == -1) {
        return nullptr;
    }
    return checkResponseBuffStatus();
}
```

The former merely clears (sets all elements to null terminators '\0') the buffer and reads the raw response, leaving the contents to be interpreted by the invoking function. The latter, however, implicitly invokes the former function with the addition of attempting to resolve the response ([OK, ERROR, or ABORTED](https://github.com/itsBelinda/ENG5220-2020-Team13/wiki/uBlox-and-CellLocate)), consequently retuning a pointer to the state or nullptr in the event the status could not be resolved.

### UArt.h / .cpp
Finally, at the bottom of the stack, the UArt.h / .cpp files are responsible for managing the serial connection with the device. Thus, it implements the means by which commands are written to and read from the device.

First and foremost, the serial interface is initialised i.e. the device path (/dev/ttyS0) is opened and shortly configured using termios. 
* Due to varying timeout durations associated with each command, VMIN and VTIME equal 0, thereby creating a non-blocking serial connection.

#### Reading
Instead, commands are read utilising a polling based on the works posited on [Serial C and The Raspberry PI](https://www.i-programmer.info/programming/cc/10027-serial-c-and-the-raspberry-pi.html). 
While the interface _does_ implement 'readExpected(...)' function for reading until blocks of known sizes, it is not utilised due to surrounding uncertainties of the environment (a premature ABORTED may be returned instead). 

Thus, exploiting the format according to which responses are returned (\r\n at the end of each response), the 'readNext(...)', the function permits variable sized blocks to be read.

```cpp
ssize_t UArt::readNext(char * const resultBuffer, const size_t resultBufferLen,
                       const int timeoutMs)
{

    // Check that the device is present.
    if (device == -1) {
        return -1;
    }

    // The number of bytes that have been peeked and read.
    size_t bytesPeeked = 0;
    ssize_t bytesRead = 0;

    // The next and last read indexes.
    size_t nextReadIndex = 0;
    size_t lastReadIndex = 0;

    // The last read character.
    char lastReadChar;

    // Timeout pause.
    struct timespec timeoutPause = {0};
    timeoutPause.tv_sec = timeoutMs / 1000;
    timeoutPause.tv_nsec = (timeoutMs % 1000) * 1000000L;

    // Keep reading the buffer until crlf.
    for (;;) {

        // If the buffer has been exceeded, return -1.
        lastReadIndex = nextReadIndex;
        if (lastReadIndex >= resultBufferLen) {
            return -1;
        }

        // If there are no characters within the buffer, sleep.
        ioctl(device, FIONREAD, &bytesPeeked);
        if (bytesPeeked <= 0 && nanosleep(&timeoutPause, nullptr)) {
            return -1;
        }

        // Read in a single character from the serial buffer.
        bytesRead = read(device, &lastReadChar, 1);
        if (bytesRead == -1) {
            return -1;
        } else if (bytesRead == 1) {

            // Write the character to the buffer, check if '\n'.
            resultBuffer[nextReadIndex++] = lastReadChar;
            if (lastReadChar == '\n') {
                break;
            }

            // Skip to the next character.
            continue;
        }

        // If no new bytes have been read and we have timed out, return.
        if (nextReadIndex == lastReadIndex) {
            return -1;
        }
    }

    // Return the number of characters that have been read.
    return nextReadIndex;
}
```
Functionally, the 'readNext(...)' utilises C's nanosleep for inter-byte timeouts to sleep the thread until it is awoken due to the device responding with bytes; this state is entered in the event all characters have been read from the underlying Linux / device buffer (any bytes within the buffer will be immediately processed). Thus, the algorithm is functionally analogous to polling with the said nanosleep function providing the means by which inter-character timeouts are achieved. 

#### Writing
**Assuming that the command conforms to the defined format i.e. ending in \r, the command can be written to the device by invoking the following function.**
```cpp
ssize_t UArt::writeNext(const char *command)
{
    if (device != -1 && tcflush(device, TCIFLUSH) == 0) {
        return write(device, command, strlen(command) + 1);
    }
    return -1;
}
```
Functionally, the function ensures that the device is present, flushes the data already written to the device and writes the command to the underlying device buffer.
## Running Program
![The program executing successfully.](https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/doc/media/Running_Program.png)