# vbit-py teletext inserter
To run vbit.py you need a Raspberry Pi with a vbit teletext inserter.

vbit-py is a driver for the vbit teletext inserter hardware.

These instructions use vbit2 to provide a teletext stream.

Suitable vbit hardware has been manufactured by Peter Kwan and Nat Dane
# Installing vbit.py
The Raspberry Pi should be running Raspbian, preferably with all the software updated. Go into Preferences->Raspberry Pi Configuration and enable SPI and I2C.
## Install vbit2
Follow the instructions for installing vbit2. The section about getting vbit2 to auto start can be ignored. Then you can install the vbit-py code.

https://github.com/peterkvt80/vbit2/wiki

## Install vbit.py
git clone https://github.com/peterkvt80/vbit-py.git
## Run vbit.py manually
cd ~/vbit-py

./vbit
## Set vbit.py to autostart.
~todo