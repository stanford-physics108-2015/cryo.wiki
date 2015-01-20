# General Electronics
Most lab electronics will use a [GPIB](http://en.wikipedia.org/wiki/IEEE-488) interface for measuring analog signals. - Patrick

Another option is to use an [Arduino for analog-digital conversion](http://arduino.cc/en/Tutorial/ReadAnalogVoltage).


# Thermometer Electronics
For resistance measurement, we must account for the resistance of the wire itself at its various temperatures down into the cryostat. This will be less of a problem if the wire is attached to the thermometer during the entire experiment (i.e. if the wire is in thermal equilibrium with the thermometer itself during the experiment). 


# Magnet Electronics
The maximum current and speed at which we turn on the magnet will be restricted to avoid the magnet "going normal." - Patrick
From [wikipedia](http://en.wikipedia.org/wiki/Superconducting_magnet#Operation):
>Any change to the current through the magnet must be done very slowly, first because electrically the magnet is a large inductor and an abrupt current change will result in a large voltage spike across the windings, and more importantly because fast changes in current can cause eddy currents and mechanical stresses in the windings that can precipitate a quench (see below).