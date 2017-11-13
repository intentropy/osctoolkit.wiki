<h1>OSC Shout</h1>
OSC Shout is a program, written in python, that allows for OSC messages to be sent via the command line.

<h2>Usage</h2>
OSC Shout requires that at least 2 arguments get sent into the program.  First, an argument specifying IP, Port, and OSC message path must be sent in.<br>
The syntax for the 1st argument is as follows:
<p>

<code>IP:Port/path/to/OSC/message</code>
<p>
The rest of the arguments sent into OSC Shout are the values being sent to the path.  There is a limit of eight values that can be sent to a path in any one message.
<p>
<h2>Examples</h2>
The following is an example of a message being sent to the local host, over port 9193, with the path /foo/bar.  The values being sent are one integer, one floating point, and one string.<p>

<code>$ ./oscshout.py 127.0.0.1:9193/foo/bar 1 3.1415 string</code>