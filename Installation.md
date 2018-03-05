# From binaries
The easiest way to install pyXPArduino is to download the binaries provided for your operating system. Download the zip archive corresponding to your OS from the [release page](https://github.com/leleopard/pyXPArduino/releases).
Unzip the archive, to launch the program, double click on the executable named 'pyXPArduino'

# From source
pyXPArduino is written in python 3, so you will first need to install python. Grab the latest python v3 from the [python download page](https://www.python.org/downloads/)

Download the latest source code from the [release page](https://github.com/leleopard/pyXPArduino/releases).
Unzip the archive. You can then either install manually or scripts are provided to automate the installation on windows and linux, see instructions below. 

## Windows
Run install.bat from a command window. 

## Linux
Run install.sh from a terminal window. 

## Manually
These steps assume you have python3 and pip3 installed. On windows, you may need to replace pip3 by pip. 
1. Create a new folder named 'config' and copy the contents of the 'initial_config' folder in it
2. install pyQt5: pip3 install PyQt5
3. install Serial: pip3 install pyserial
4. install pyxpudpserver: pip3 install pyxpudpserver
6. [For linux only] You need to enable your user to write to the USB ports. Do this by typing 'sudo adduser $USER dialout' in a terminal
