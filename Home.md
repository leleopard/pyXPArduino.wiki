# Overview
pyXPArduino is an easy to use graphical interface written in python that allows you to easily connect diy cockpit panels using Arduino boards to control the XPlane flight simulator, with no Arduino programming required. It runs on Windows, Linux and OS X (tested on windows 7 and 10, Ubuntu 16.04 and Mac OS X). 

pyXPArduino communicates with XPlane via UDP and can run on the computer running XPlane or any other computer on your local network. 

You can control any number of Arduino boards connected to the computer running pyXPArduino via USB. Each Arduino board needs to be running the XPArduinoSerial sketch which can be downloaded from the [XPArduinoSerial git repository](https://github.com/leleopard/XPArduinoSerial)

At this point the software supports only the Arduino MEGA 2560. The Arduino MEGA is ideal for DIY cockpit building as it has 54 digital I/O pins for LEDs/switches etc... and 16 analog inputs for potentiometers for example. Clones can be found cheaply for less than £10.

For each Arduino input (switch, potentiometer, rotary encoder), you can configure the software to send commands to XPlane or write XPlane datarefs depending on the value of the input.
 
In the same way, you can control the outputs of the Arduino depending on the value of XPLane datarefs, for example set a servo angle depending on the flaps deployment, or control a LED depending on the gear status.


[[/images/overall_diagram.png|ALT TEXT]]

   
