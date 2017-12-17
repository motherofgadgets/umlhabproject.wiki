# Software 
* [Installation](#installation)
* [Python](#python)
* [HAB Software](#software-description)
* [Class Descriptions and Flowcharts](#software-class-descriptions-and-flowcharts)
* [Module Communication](#module-communication)
* [How to Add New Software Modules](#how-to-add-new-software-modules)
* [Arduino Code](#arduino-code)
* [Software Configuration](#software-configuration)

## Installation
The HAB software mainly consists of a collection of Python scripts, so it does not need to be installed the way a traditional software application would be. The scripts are saved to the Raspberry Pi Desktop with the following file structure:

* /home/pi/Desktop/habLauncher.sh
* /home/pi/Desktop/logs
* /home/pi/Desktop/hab
* /home/pi/Desktop/hab/position_logs
* /home/pi/Desktop/hab/sensor_logs
* /home/pi/Desktop/hab/aprs.py
* /home/pi/Desktop/hab/config.ini
* /home/pi/Desktop/hab/cutter.py
* /home/pi/Desktop/hab/hab.py
* /home/pi/Desktop/hab/position.py
* /home/pi/Desktop/hab/pos_logger.py
* /home/pi/Desktop/hab/sensors.py


In order to run at startup, the Pi’s crontab file was edited to add _“@reboot sh /home/pi/Desktop/habLauncher.sh >/home/pi/Desktop/logs/chronlog 2>&1”_

To edit the crontab file, open a terminal and enter **sudo crontab -e**. The line should be at the bottom. To save the file, press **ctrl O**. To exit, press **ctrl X**.
To stop the program from running at startup, you can comment this line out by putting a ‘#’ before the line. Please be sure that this program can run at startup before launching.

## Python
Python version 2.7.9 is the default version installed with Raspbian Jessie. The gpsd library runs on Python 2 only, so please do not install any other Python versions or try to upgrade. This has been attempted in the past and it has either failed, or required a lot of time and effort to fix.

Python is fairly easy to learn. If you are an absolute beginner to Python or to programming, there are many online resources from which you can learn.
https://www.codecademy.com/learn/learn-python
https://wiki.python.org/moin/BeginnersGuide/NonProgrammers

### External libraries
Most of the libraries used in the HAB software come standard with Python, except for the following:
GPSD Library: Obtains coordinates from the GPS HAT. http://catb.org/gpsd

## Software description
The HAB software consists of seven classes within six modules. Each class (except for hab.py) runs in its own thread, meaning that the Raspberry Pi CPU seems to process them simultaneously. This way, they can share the same information with each other, and it is easier to add a new software module.

[[images/Activity.png]]

## Software Class Descriptions and Flowcharts
**Position and PositionHelper:** These classes are located in the same script file in order to more easily share information. The Position class uses the GPSd library to poll the GPS Hat continuously, ensuring that it does not get backed up. The Position Helper class obtains a new position on a time interval specified by the user and then puts that data into Queues to be processed by the APRS, PosLogger, and Cutter classes.

[[images/position.png]]

**APRS:** The APRS class waits indefinitely for a position to be sent through its Queue. Once received, the APRS class formats the position data into an APRS string, converts the string into a .wav file, and plays the .wav file through the audio jack to the Baofeng, which broadcasts this sound. To terminate, a value of None is placed in the Queue, which signals to the APRS class to terminate.

[[images/aprs.png]]

**Cutter:** The Cutter class waits indefinitely for a position to be sent through its Queue. Once received, the Cutter class checks the position to see if it is out of user-specified boundaries. If so, a signal of ‘1’ is sent to the cutter circuit to activate it. To terminate, a value of None is placed in the Queue, which signals to the Cutter class to terminate.

[[images/cutter.png]]

**PosLogger:** The PosLogger class waits indefinitely for a position to be sent through its Queue. Once received, the PosLogger class creates a string with the position information and adds that string to an array called batch_data. Once the user-specified number of array elements has been reached, the batch_data strings are written out to the log file. To terminate, a value of None is placed in the Queue, which signals to the PosLogger class to terminate.

[[images/logger.png]]

## Module Communication
As you can see from the diagrams, the Cutter, PosLogger, and Aprs modules all need to know the current position coordinates. This could be simply passed as a variable, but when modules are multi-threaded, sometimes two modules could try to access the same data while another module is still writing to it, leading to modules not getting the same data or running into an error. 

This is fixed by using Queues. Queues are created in the main hab.py script and passed to the Position Helper. When the Position Helper gets a new position, it puts the new coordinates into a Queue for each of the three modules that need this data. The three modules wait indefinitely for a message to be sent through the Queue, and when done processing the message, they mark the message as done so they can take the next message in the Queue. 

Because the modules wait indefinitely for Queue messages, when the program shuts down, modules on the receiving end of a Queue will freeze. To prevent this, use a strategy called “Poison Pill.” When modules that send data shut down, they send a ‘None’ message through the Queue. When modules receive a ‘None’ Queue message, they can then stop waiting and shut down.

## How to add new software modules
If you’re adding new capabilities or new modules to the HAB software and you need to pass information from one module (Module1) to another (Module2) you need to do the following:
1. Create the Queue in hab.py
2. Pass the Queue to Module1 from hab.py
3. In Module 1, put necessary data in queue
4. In Module 2, call Queue.get()
5. If the result is None, mark the message as done and shut the module down
6. If the result is not None, process the data, and mark the message as done

If your module needs the current position, do the following:
1. Create a new Queue in hab.py
2. Pass your new Queue to PositionHelper in its constructor
3. Have PositionHelper put the position in your Queue
4. In your new module, call Queue.get()
5. If the result is None, mark the message as done and shut the module down
6. If the result is not None, process the data, and mark the message as done

## Arduino code
The Arduino Nano for the cutter circuit is currently loaded with the software it needs, but if you need to make any changes, here is what you need to know.

1. Install Arduino IDE: https://www.arduino.cc/en/Main/Software
2. Connect the Arduino Nano to your computer via Mini-USB to USB cable.
3. In the Arduino IDE, go to Tools > Port, and select the USB port with your Arduino.
4. Go to Tools > Board and select Arduino Nano.
5. Code for the Arduino is written in C++
6. To make sure the code is error-free, select Verify
7. Upload the code to the Arduino by selecting Upload


## Software Configuration
Several options for the HAB software are configurable, such as the frequency with which position data is gathered and logged, and the boundary coordinates for the cutter circuit. We put these in a config file, so you can change your settings in a central location without having to go hunting through all the scripts for variables.

[[images/config.png]]

**A note about the position data:** Originally, the software was set to obtain gps coordinates every five seconds, but it took the aprs module about 20 seconds to create the sound file to broadcast. In tests, this caused the software to stop broadcasting position data after a while.

**Cutter circuit boundaries**
A high-altitude balloon will burst some time after reaching 30km in altitude. The fragments of the burst balloon can sometimes become entangled in the parachute, causing the parachute to fail. Our solution for this is to sever the connection to the balloon before it bursts. In config.ini, we have a maximum altitude variable set to 30km, but can be changed based on launch calculations.
Another consideration is that it is possible for the balloon to change trajectory to a place where it is not retrievable, such as the ocean. For this reason, the config files have minimum and maximum acceptable latitudes and longitudes. Currently, these values are set to include the entire contiguous US, which may not be suitable on the day of launch depending on launch location and weather conditions.