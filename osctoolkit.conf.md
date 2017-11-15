# osctoolkit.conf
The following is advice on how to configure OSC Toolkit by editing the osctoolkit.conf file.

## Property Prefixes
A prefix attached to a property name dictates which program in the OSC Toolkit suite the property pertains to.  All programs under OSC Toolkit utilize the same configuration file. <br>
A configuration property works as such: <br>
`prefix.property_name value`

## Verbosity
Property names beginning with "verbose" pertain to verbosity settings. A value assigned to these properties can either be a 1 or a 0.  Assigning a 1 to any of these properties will turn on verbose output for that property.

## OSC Listen
### Listen Port Registry
OSC Listen will allow you to register multiple Listen Ports.  A registered Listen Port will allow OSC Listen to output the Path and Values from any incoming messages to that port.

## OSC Presets
* Not yet implemented

## OSC Whispers
* Not yet implemented