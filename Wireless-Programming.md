# Wireless Programming

We'll describe here how to update a moteino wirelessly.

### Get the libraries

Start by downloading the library WirelessProgramming on that GitHub or on the [original GitHub](https://github.com/LowPowerLab/WirelessProgramming)

Do the same for the SPIFlash Library. ([Original GitHub](https://github.com/LowPowerLab/SPIFlash))

Import those libraries on the Arduino App. For WirelessProgramming, unzip the file, and only import the WirelessHEX69.zip, or just get that zip from this GitHub (if you are using another type of Moteino, you can take the other zip in the original WirelessProgramming zip from the original GitHub).

### Play with Python

You'll need to install Python 2.7. Using Python over 2.7 can create some problems.

Install also the [pyserial 2.7](https://pypi.python.org/pypi/pyserial)

Once done, get the WirelessProgramming.py that is located in this GitHub or in the WirelessProgramming zip.
Copy it and past it in the Python Folder that you install earlier (2.7).

### Update one moteino code

Add on a moteino the WirelessProgramming_node code and on another moteino the WirelessProgramming_gateway.
If you have different moteino/arduino, you may need to modify a little the code.

Go to the WirelessProgramming_node code and compile it. If necessary allow the software to display information about the compilation do get the .hex file that will be dumped by the arduino software.