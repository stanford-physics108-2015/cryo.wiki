## General Electronics
Most lab electronics will use a [GPIB](http://en.wikipedia.org/wiki/IEEE-488) interface for measuring analog signals. - Patrick

Another option is to use an [Arduino for analog-digital conversion](http://arduino.cc/en/Tutorial/ReadAnalogVoltage).


## Thermometer Electronics
For resistance measurement, we must account for the resistance of the wire itself at its various temperatures down into the cryostat. This will be less of a problem if the wire is attached to the thermometer during the entire experiment (i.e. if the wire is in thermal equilibrium with the thermometer itself during the experiment). 

If we measure with AC current, we can use a lockin as a function generator in series with a large resister (i.e. create a current source). This increases signal to noise for the measurement.

## Magnet Electronics
The maximum current and speed at which we turn on the magnet will be restricted to avoid the magnet "going normal." - Patrick  
From [wikipedia](http://en.wikipedia.org/wiki/Superconducting_magnet#Operation):
>Any change to the current through the magnet must be done very slowly, first because electrically the magnet is a large inductor and an abrupt current change will result in a large voltage spike across the windings, and more importantly because fast changes in current can cause eddy currents and mechanical stresses in the windings that can precipitate a quench (see below).

## GPIB Oscilloscope Interface

The interface operates with the oscilloscope in three stages:

        1.  Read the waveform on the oscilloscope

            - Use the `:DIGitize CHANnel{1|2|3|4}` command.

        2.  Write a measurement to the oscilloscope buffer.

            - Use the `:MEASure:` command

        3.  Obtain the measured value from the oscilloscope buffer.

            - Use the `pyvisa.ask()` method, with the query form of the MEASure command in step 2.

In order to make multiple measurements, it is necessary to re-digitize the waveform.  This reads the new waveform and allows new measurements to be made.

## GPIB Lockin Interface

link to manual: http://www.thinksrs.com/downloads/PDFs/Manuals/SR830m.pdf

There are two main commands to use with the GPIB: inst.write() and inst.ask().  The write command is used to set initial conditions in the lockin, and also to manipulate the buffer data storage.  The ask command can be used to read individual measurements from the device. Below is a list of the most useful commands:

* `inst.ask('OUTP ? 3')` -- reads the DC voltage. The number 3 sets the type of measurement to make.  Page 5-15
* `inst.ask('SEND ?')` -- queries what type of buffer storage is being used: loop or 1 shot.  Page 5-13
* `inst.ask('SRAT ?')` -- queries the data sample rate.  Page 5-13
* `inst.write('STRT')` -- starts data collection in the buffer.  Page 5-13
* `inst.write('PAUS')` -- pauses data collection in buffer. Preserves buffer. Page 5-14
* `inst.write('REST')` -- resets and clears the data buffer.  Page 5-14
* `inst.ask('TRCA ? #, #, #')` -- reads measurements stored in the buffer.  Page 5-16

## Magnet current source (Agilent 6031A) GPIB interface

* To operate in CV (constant voltage) mode:

    1. First set the current limit with `ISET x.xA` (not sure why not `IMAX`), where `x.x` is a number; the current limit can be queried with `IMAX?`;
    2. Set the output voltage with `VSET x.xV`; the output voltage can be queried with `VSET?`.

* To operate in CC (constant current) mode:

    1. First set the voltage limit with `VSET x.xV`; the voltage limit can be queried with `VMAX?`;
    2. Set the output current with `ISET x.xA`; the output current can be queried with `ISET?`.