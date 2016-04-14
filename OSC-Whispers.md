#OSC Whispers
OSC Whispers is an Open Sound Control message forwarding program.  OSC Whispers will redirect OSC messages as defined by a file passed in as an argument. 
<p>
`
$ ./oscwhispers.py [FILENAME]
`
<p>
##OSC Whispers file syntax
An OSC Whispers file is an ASCII text file.  The syntax for each line of an OSC Whispers file can be broken down into 3 sections, the Path Prefix, a Truncation Indicator, and the Forwarding Addresses.  
<p>
### Path Prefix
The Path Prefix is essentially the top level directory of an OSC messages path that has been sent to OSC Whispers.  
<p>
`
/PREFIX/foo/bar
`
<p>
In the example above, the /PREFIX is the Path Prefix.  The Path Prefix of a message sent to OSC Whispers is used to determine where the message is to be forwarded.
<p>
### Truncation Indicator
A Truncation Indicator is used to determine whether or not OSC Whispers will remove the Path Prefix of a message, before it is sent on to its Forwarding Addresses.  The Truncation Indicator is either a plus symbol (+), or a minus symbol (-).  
<p>
A plus symbol will not truncate the path prefix before forwarding the message onto the Forwarding Addresses.  
<br>
*Sending a message with the path* `/foo/bar` *to OSC Whispers while the loaded file contains the line:*
<br>
`/foo + 127.0.0.1:9000` 
<br>
*will forward* `/foo/bar` *as the OSC path to localhost on port 9000*
<p>
A minus symbol will truncate the path prefix before forwarding the message onto the Forwarding Addresses.
<p>
*Sending a message with the path* `/foo/bar` *to OSC Whispers while the loaded file contains the line:*
<br>
`/foo - 127.0.0.1:9000` 
<br>
*will forward* `/bar` *as the OSC path to localhost on port 9000*
<p>
### Forwarding Addresses
The Forwarding Addresses indicate the IP and Port of the devices that OSC Whispers will forward an OSC message to.   The IP and Port are separated by a semi-colon.
<p>
`127.0.0.1:9000` *will forward a message to localhost on port 9000*
<p>
## example.otw
There is an example OSC Whispers file included called [example.otw](https://github.com/ShaneHutter/python-osctools/blob/master/example.otw)