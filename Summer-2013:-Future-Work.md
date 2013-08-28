*[Return to Summer 2013 home page](https://github.com/UCSD-E4E/radio_collar_tracker/wiki/Radio-Collar-Tracker:-Summer-2013)*

### Montreal Doppler

 - R55 (resistor #55) needs to be replaced with a 680kOhm resistor.
 - The LCD PCB mounting hardware should be replaced with #2-56 screws and standoffs.
 - The voltage to power the device needs to be verified (+/- 12V?).
 - The trim pot to control LCD brightness should be tuned.
 - The device needs to be tested and potentially debugged.
 - Performance needs to be evaluated with the current antenna array, using both the radio collar transmission and the GNURadio defined transmission.

### Everything Else

 - Functions should be written to perform statistical analysis on a large number of data sets, in order to quantify a correlation (or lack of) between the phase shift and the angle of approach.
 - Comparisons need to be made between the Montreal Doppler and the current combination hardware and software testing setup, in order to determine why a correlation between phase shift and angle of approach isn't visible.