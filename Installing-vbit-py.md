# vbit-py teletext inserter
To run vbit.py you need:
*  Raspberry Pi
*  vbit teletext inserter
*  PAL video source
*  Teletext capable TV

vbit-py is a driver for the vbit teletext inserter hardware.

These instructions use vbit2 to provide a teletext stream.

Suitable vbit hardware has been manufactured by Peter Kwan and Nat Dane
# Installing vbit.py
The Raspberry Pi should be running Raspbian, preferably with all the software updated. Go into Preferences->Raspberry Pi Configuration and enable SPI and I2C.
## Install vbit2
Follow the instructions for installing vbit2. The section about getting vbit2 to auto start can be ignored.

https://github.com/peterkvt80/vbit2/wiki

## Install vbit.py
Install by copying the files.
```
mkdir ~/vbit-py
cd ~/vbit-py
git clone https://github.com/peterkvt80/vbit-py.git
```
## Run vbit.py manually
```
cd ~/vbit-py
./vbit
```
## Set vbit.py to autostart.
~todo