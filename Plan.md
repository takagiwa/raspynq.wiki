### JTAG
* (sch done) supports 1.8V or above.
* (sch done) support same cables as platform cable USB (32mm x 25mm space).
* (sch done) 2.54mm pitch pin header may also be supported.
* (sch done) Force 3.3V mode (do not use power from target board) needed? (it is better that is switched automatically by target power)

### GPIO
* same pin assign. same connector. except power output.

### Size
* HAT compatible.
* still not planning uHAT (wireless system is not interesting for me. there are another solution).

### Others
* UART port (Grove style maybe good / socat command also good for this function).
* SPI (if possible).
* I2C (maybe not support for external / buffer or level shifter maybe needed for external. 3.3V and 5V selectable?).
* character display (I2C / maybe not).
* More GPIO (if available).
* Status LEDs (Raspberry Pi power 3.3V & 5V, target power, etc.)
