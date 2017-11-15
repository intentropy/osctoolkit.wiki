# OSC Listen
OSC Listen is a program used to monitor incoming messages over any number of ports.  The Listen Ports must be defined in the [[osctoolkit.conf configuration file|osctoolkit.conf]].
<p>

When any Open Sound Control message containing strings, integers, and/or floating point values, are sent to any port OSC Listen is configured to listen on, the port number, path, and message values will be displayed.
<p>

<h2> Exiting OSC Listen </h2>
If an Open Sound Control message with the path '/osclisten/exit' and a value of 1 is sent to any of the ports that OSC Listen is configured to listen on, then OSC Listen will exit.