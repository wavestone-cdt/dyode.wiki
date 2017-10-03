DYODE light is the newest version of the DYODE project, and relies on a serial connection and an optocoupler to transmit data unidirectionally.

# Hardware setup
![DYODE case](https://github.com/wavestone-cdt/dyode/blob/master/DYODE%20v2%20(light)/dyode_v2_final.JPG)


## Case
A case was created for DYODE using [Tinkercad](https://www.tinkercad.com).
You can find the `.STL` files in [Hardware](https://github.com/wavestone-cdt/dyode/blob/master/DYODE%20v2%20(light)/hardware)
 section. This case works well with the USB-Ethernet adapters I used, and will probably need to be updated if you use another model.
 Alternatively, you can also directly take a look at the project:
 * [Bottom of the case](https://www.tinkercad.com/things/6vvMWsDaUBd-dyode-pi0-case-bottomv1)
 * [Top of the case](https://www.tinkercad.com/things/a12Z8sAZZqu-dyode-pi0-case-topv1)

## PCB
In order to ease the DYODE process, a very simple PCB has been created using [EasyEDA](https://easyeda.com). You can find the gerber files and the netlist in the hardware section. Alternatively, you can also directly take a look at the project on [EasyEDA](https://easyeda.com/soullie.arnaud/DYODEv2-36d9568377564147ac46e0979614516c)
However, as the circuit is very simple, you can simply use a breadboard.

## List of components
The following components are needed:
* 2 Raspberry Pi Zero
* 2 mini SD cards
* 2 micro-USB to Ethernet adapters. I used an `Icy Box IB-AC510`
* 2 micro USB power supplies
* The PCB with the following components:
    * 1 Optocoupler: `Broadcom HCPL-7723-000E DIP-8`
    * 2 Capacitors 0.1µF: `Yageo S5050M0R10B1F-0405`
    * Some pin headers: `MP70S3`
* 6 Dupont cables (male->female) to connect the PCB to the Raspberry Pis

## Instructions
* Solder components on the PCB
* Solder connectors to the Raspberry Pis
* Use the Dupont cables to wire the Raspberry Pis to the PCB. take a look at the [Raspberry Pi pinout](http://pinout.xyz) if necessary.
![DYODE wiring](https://github.com/wavestone-cdt/dyode/blob/master/DYODE%20v2%20(light)/dyode_diagram.png)
    * For the input Raspi:
        * 3.3V -> 3
        * TX -> 2
        * GND -> 1
    * For the output Raspi:
        * 3.3V -> 1
        * RX -> 2
        * GND -> 3

* Put everything in the case and use some screws to secure the Rasperry Pis and PCB locations (take a look at the picture)

# Software setup

## Operating system
Use an OS you're confortable with. The PoC was created using Raspbian, and the following instructions will be based on this distro.

Use ``sudo raspi-config`` to activate SSH in *interfaces* (menu 5 then P2)
and then disable the serial shell and activate the hardware serial (P6).

### Dependencies
The following packets needs to be installed on both Raspberry Pis:
* ``sudo apt-get install python-yaml``
* ``sudo apt-get install python-pymodbus``

## Installation
Once all packets are installed, just clone the DYODE git repository and copy the `in` and `out` folders on the corresponding Raspberry Pis.

Then, ensure the `dyode_in.py` and `dyode_out.py` scripts are launched at startup. Note that in order to run on port 502, `dyode_out.py` needs to be launched with sudo / root privileges. To do this, add:
* ``cd /home/pi/[dyode folder] && python dyode_in.py`` to ``/etc/rc.local`` on the INPUT Raspberry
* ``cd /home/pi/[dyode folder] && sudo python dyode_out.py`` to ``/etc/rc.local`` on the OUTPUT Raspberry


Then, head to the [Configuration](configuration) page of the wiki to learn how to configure the DYODE.
