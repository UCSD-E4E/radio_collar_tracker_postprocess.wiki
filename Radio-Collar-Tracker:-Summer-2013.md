*[Return to Radio Collar Tracker home page](https://github.com/UCSD-E4E/radio_collar_tracker/wiki)*

This work was completed as part of the Engineers for Exploration REU Summer Program. The primary contributor this summer was Lauren Nishizaki (Harvey Mudd College, '14), with assistance from Eric Lo (UCSD, '14).

### Table of Contents

 - [Data Collection and Analysis](https://github.com/UCSD-E4E/radio_collar_tracker/wiki/Summer-2013:-Data-Collection-and-Analysis)
 - [Assembly of Practice Quadcopter](https://github.com/UCSD-E4E/radio_collar_tracker/wiki/Summer-2013:-Assembly-of-Practice-Quadcopter)
 - [Assembly of Montreal Doppler 3V2](https://github.com/UCSD-E4E/radio_collar_tracker/wiki/Summer-2013:-Montreal-Doppler-3V2)
 - [Future Work](https://github.com/UCSD-E4E/radio_collar_tracker/wiki/Summer-2013:-Future-Work)
 - [Reference Material](https://github.com/UCSD-E4E/radio_collar_tracker/wiki/Summer-2013:-Reference-Material)

### Summary of Achievements

 - A 4-antenna array was designed, built, and tested.
 - A DE2i-150 (Altera FPGA and Intel processor) board was programmed to allow [antenna rotations](https://github.com/UCSD-E4E/radio_collar_tracker/wiki/Summer-2013:-Data-Collection-and-Analysis#antenna-driver) at user-specified frequencies, and to provide an 8-bit counter for driving the mux to control switched-capacitive filtering.
 - [Data](https://github.com/UCSD-E4E/radio_collar_tracker/wiki/Summer-2013:-Data-Collection-and-Analysis) was collected and analyzed for both spinning and non-spinning antenna situations.
 - An existing fiberglass [quadcopter](https://github.com/UCSD-E4E/radio_collar_tracker/wiki/Summer-2013:-Assembly-of-Practice-Quadcopter) frame design, TRIQ 450, was modified, manufactured, and assembled. The quadcopter will be used for flight practice; another quadcopter (to be built) will be mounted with the antenna array.
 - The [Montreal Doppler 3V2](https://github.com/UCSD-E4E/radio_collar_tracker/wiki/Summer-2013:-Montreal-Doppler-3V2), a product of the amateur radio community, was purchased and assembled.
 - The project was presented at the [2013 UCSD Summer Research Conference](http://srcucsd.wordpress.com/2012/05/03/2012-conference/) ([conference program](http://srcucsd.files.wordpress.com/2013/08/complete_program.pdf))
 - Areas for [future work](https://github.com/UCSD-E4E/radio_collar_tracker/wiki/Summer-2013:-Future-Work) were identified.

### Project Overview

The abstract used for the 2013 Summer Research Conference provides a high-level overview of the project and its motivation:

> **Squirrel Tracker: Design of an airborne wildlife radio collar tracker**

> Radio collar tracking is an invaluable tool for behavioral monitoring of wildlife. In the field, wildlife researchers use low power radio collars to tag and track small mammals such as squirrels and mice. These collars are outfitted with a transmitter that can be located using directional antennas or signal strength-based methods. The existing process involves trekking through impassable terrain on foot using a handheld receiver, which is incredibly time and labor intensive. In an improved system, the effect of terrain would be minimized and localization would be statistics-driven and automated. The proposed system will consist of an aerial quadcopter equipped with an antenna array and will use the pseudo-doppler method to determine the direction of the transmitting collar. This system will combine the bearing information from the antenna array with the location of the quadcopter to give the researcher a single search location. Moving the antennas to the air will minimize both multipath distortions in the transmitted signals and time the biologist must spend traversing terrain. This system would be much more efficient than existing methods.